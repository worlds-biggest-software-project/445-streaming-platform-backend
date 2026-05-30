# Data Model Suggestion 4: Polyglot Persistence with Graph + Time-Series Specialty Databases

> Project: Streaming Platform Backend · Candidate #445 · Generated: 2026-05-25

---

## Overview

This model assigns each major subsystem of the streaming platform to the database technology best suited to its access patterns. Rather than forcing all data into one paradigm, it uses a purpose-built engine for each domain:

- **Neo4j (Graph Database)** for content relationships, recommendation traversals, and rights/entitlement graphs
- **TimescaleDB (Time-Series Database)** for playback telemetry, QoE monitoring, and CDN performance metrics
- **PostgreSQL (Relational)** for transactional data: users, subscriptions, payments, and content licenses
- **Redis (In-Memory Key-Value)** for session state, entitlement caching, and real-time concurrent stream enforcement
- **Elasticsearch** for content catalog search, faceted browsing, and autocomplete
- **Apache Kafka** for event streaming and cross-system data synchronization

This polyglot approach is the most architecturally complex option but delivers the best performance for each workload category. It is most appropriate when the streaming platform operates at scale (1M+ active users) and the development team has the operational maturity to manage multiple database technologies.

---

## Architecture Overview

```
┌────────────────────────────────────────────────────────────────────┐
│                        API Gateway                                 │
│                   (REST / GraphQL / gRPC)                          │
└────┬──────────┬───────────┬──────────┬────────────┬───────────────┘
     │          │           │          │            │
     ▼          ▼           ▼          ▼            ▼
┌─────────┐ ┌────────┐ ┌─────────┐ ┌────────┐ ┌─────────────┐
│ User &  │ │Content │ │Analytics│ │Entitle-│ │  Search &   │
│ Billing │ │ Graph  │ │ & QoE   │ │ ment   │ │  Discovery  │
│ Service │ │Service │ │ Service │ │ Service│ │  Service    │
└────┬────┘ └───┬────┘ └────┬────┘ └───┬────┘ └──────┬──────┘
     │          │           │          │              │
     ▼          ▼           ▼          ▼              ▼
┌─────────┐ ┌────────┐ ┌─────────┐ ┌────────┐ ┌─────────────┐
│PostgreSQL│ │ Neo4j  │ │Timescale│ │ Redis  │ │Elasticsearch│
│  (OLTP)  │ │(Graph) │ │   DB    │ │(Cache) │ │  (Search)   │
└─────────┘ └────────┘ └─────────┘ └────────┘ └─────────────┘
     │          │           │          │              │
     └──────────┴───────────┴──────────┴──────────────┘
                            │
                     ┌──────┴──────┐
                     │ Apache Kafka│
                     │ (Event Bus) │
                     └─────────────┘
```

---

## Technology Stack

| Component | Technology | Version | Rationale |
|-----------|-----------|---------|-----------|
| Transactional DB | PostgreSQL | 17+ | ACID for users, subscriptions, payments |
| Graph DB | Neo4j | 5.x | Content relationships, recommendation traversals, rights graphs |
| Time-Series DB | TimescaleDB | 2.x (on dedicated PG) | Playback events, QoE metrics, CDN analytics |
| Cache / Session | Redis | 7+ Cluster | Sub-ms entitlement checks, session state, rate limiting |
| Search Engine | Elasticsearch | 8.x | Catalog search, faceted browsing, autocomplete |
| Event Bus | Apache Kafka | 3.x | Cross-system sync, event sourcing for analytics |
| Object Storage | S3 / GCS / MinIO | -- | Media files, model artifacts, archived events |
| Vector Search | Neo4j GDS / Weaviate | -- | Content & user embeddings for recommendations |

---

## 1. PostgreSQL Schema (Transactional Core)

PostgreSQL handles data that requires ACID transactions, financial integrity, and strict relational constraints: user accounts, authentication, subscriptions, payments, and content license agreements.

```sql
-- ============================================================
-- TENANTS
-- ============================================================
CREATE TABLE tenants (
    tenant_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    status          VARCHAR(20) NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'suspended', 'terminated')),
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- USERS
-- ============================================================
CREATE TABLE users (
    user_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    email           VARCHAR(320) NOT NULL,
    username        VARCHAR(100),
    password_hash   VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    country_code    CHAR(2),
    locale          VARCHAR(10) DEFAULT 'en-US',
    status          VARCHAR(20) NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'suspended', 'deleted', 'pending_verification')),
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    last_login_at   TIMESTAMPTZ,
    profile         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (tenant_id, email);

-- ============================================================
-- SUBSCRIPTION PLANS
-- ============================================================
CREATE TABLE subscription_plans (
    plan_id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(tenant_id),
    name                VARCHAR(100) NOT NULL,
    slug                VARCHAR(50) NOT NULL,
    tier                VARCHAR(20) NOT NULL
                        CHECK (tier IN ('free', 'basic', 'standard', 'premium', 'enterprise')),
    price_cents         INTEGER NOT NULL,
    currency            CHAR(3) NOT NULL DEFAULT 'USD',
    billing_interval    VARCHAR(10) NOT NULL DEFAULT 'month',
    trial_days          INTEGER NOT NULL DEFAULT 0,
    max_concurrent_streams INTEGER NOT NULL DEFAULT 1,
    max_devices         INTEGER NOT NULL DEFAULT 5,
    max_stream_quality  VARCHAR(10) NOT NULL DEFAULT 'hd',
    download_enabled    BOOLEAN NOT NULL DEFAULT FALSE,
    ad_supported        BOOLEAN NOT NULL DEFAULT FALSE,
    features            JSONB NOT NULL DEFAULT '{}',
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, slug)
);

-- ============================================================
-- USER SUBSCRIPTIONS
-- ============================================================
CREATE TABLE user_subscriptions (
    subscription_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                 UUID NOT NULL REFERENCES users(user_id),
    plan_id                 UUID NOT NULL REFERENCES subscription_plans(plan_id),
    status                  VARCHAR(20) NOT NULL DEFAULT 'active'
                            CHECK (status IN ('trialing', 'active', 'past_due',
                                   'cancelled', 'expired', 'paused')),
    payment_provider        VARCHAR(30),
    external_subscription_id VARCHAR(255),
    current_period_start    TIMESTAMPTZ NOT NULL,
    current_period_end      TIMESTAMPTZ NOT NULL,
    trial_end               TIMESTAMPTZ,
    cancelled_at            TIMESTAMPTZ,
    cancel_reason           TEXT,
    provider_metadata       JSONB NOT NULL DEFAULT '{}',
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_subs_user ON user_subscriptions (user_id, status);
CREATE INDEX idx_subs_expiry ON user_subscriptions (current_period_end)
    WHERE status IN ('active', 'trialing');

-- ============================================================
-- PAYMENTS
-- ============================================================
CREATE TABLE payments (
    payment_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(user_id),
    subscription_id     UUID REFERENCES user_subscriptions(subscription_id),
    amount_cents        INTEGER NOT NULL,
    currency            CHAR(3) NOT NULL DEFAULT 'USD',
    payment_provider    VARCHAR(30) NOT NULL,
    external_payment_id VARCHAR(255),
    status              VARCHAR(20) NOT NULL
                        CHECK (status IN ('pending', 'completed', 'failed', 'refunded', 'disputed')),
    paid_at             TIMESTAMPTZ,
    provider_response   JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_user ON payments (user_id);

-- ============================================================
-- CONTENT LICENSES (legal agreements)
-- ============================================================
CREATE TABLE content_licenses (
    license_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    content_id      UUID NOT NULL,         -- references Neo4j content node
    licensor_name   VARCHAR(255) NOT NULL,
    license_type    VARCHAR(30) NOT NULL,
    territories     CHAR(2)[] NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    license_fee_cents BIGINT,
    currency        CHAR(3) DEFAULT 'USD',
    terms           JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_licenses_content ON content_licenses (content_id);

-- ============================================================
-- PAY-PER-VIEW PURCHASES
-- ============================================================
CREATE TABLE ppv_purchases (
    purchase_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(user_id),
    content_id      UUID NOT NULL,
    price_cents     INTEGER NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    purchase_type   VARCHAR(10) NOT NULL CHECK (purchase_type IN ('buy', 'rent')),
    rental_hours    INTEGER,
    payment_id      UUID REFERENCES payments(payment_id),
    purchased_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ
);

CREATE INDEX idx_ppv_user ON ppv_purchases (user_id);

-- ============================================================
-- TRANSCODE JOBS (job queue)
-- ============================================================
CREATE TABLE transcode_jobs (
    job_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL,
    source_asset_url TEXT NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'queued'
                    CHECK (status IN ('queued', 'running', 'completed', 'failed', 'cancelled')),
    priority        INTEGER NOT NULL DEFAULT 5,
    progress_pct    NUMERIC(5,2) DEFAULT 0,
    encoding_params JSONB NOT NULL DEFAULT '{}',
    output_assets   JSONB,                 -- completed rendition URLs and metadata
    worker_info     JSONB,
    error_message   TEXT,
    actual_cost_cents INTEGER,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transcode_queue ON transcode_jobs (status, priority DESC)
    WHERE status IN ('queued', 'running');

-- ============================================================
-- AD CAMPAIGNS
-- ============================================================
CREATE TABLE ad_campaigns (
    campaign_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(255) NOT NULL,
    advertiser_name VARCHAR(255),
    start_date      TIMESTAMPTZ NOT NULL,
    end_date        TIMESTAMPTZ,
    budget_cents    BIGINT,
    spent_cents     BIGINT DEFAULT 0,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    targeting       JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ad_creatives (
    creative_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES ad_campaigns(campaign_id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    creative_type   VARCHAR(20) NOT NULL,
    media_url       TEXT NOT NULL,
    duration_seconds INTEGER,
    click_through_url TEXT,
    vast_tag_url    TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## 2. Neo4j Graph Model (Content Relationships & Recommendations)

Neo4j stores the content catalog, people/credits, genre taxonomy, content similarities, user viewing relationships, and territorial availability as a connected graph. This is where the polyglot approach provides the most dramatic advantage: recommendation queries that require multi-hop traversals ("users who watched this also watched that, and among those, what matches my genre preferences") execute in milliseconds on a graph database, compared to seconds or minutes with complex SQL self-joins.

### Node Definitions (Cypher)

```cypher
// ============================================================
// CONTENT NODES
// ============================================================

// Movie node
CREATE (m:Content:Movie {
    content_id: 'movie-inception-2010',
    tenant_id: 'org-acme',
    title: 'Inception',
    original_title: 'Inception',
    slug: 'inception-2010',
    release_date: date('2010-07-16'),
    year: 2010,
    duration_seconds: 8880,
    maturity_rating: 'PG-13',
    language: 'en',
    country_of_origin: 'US',
    status: 'published',
    average_rating: 4.7,
    rating_count: 125000,
    view_count: 3500000,
    popularity_score: 92.5,
    tagline: 'Your mind is the scene of the crime',
    synopsis_short: 'A thief who steals corporate secrets...',
    aspect_ratio: '2.39:1',
    hdr_formats: ['dolby_vision', 'hdr10'],
    imdb_id: 'tt1375666',
    poster_url: 'https://...',
    backdrop_url: 'https://...',
    created_at: datetime(),
    updated_at: datetime()
})

// Series node
CREATE (s:Content:Series {
    content_id: 'series-stranger-things',
    tenant_id: 'org-acme',
    title: 'Stranger Things',
    slug: 'stranger-things',
    release_date: date('2016-07-15'),
    maturity_rating: 'TV-14',
    language: 'en',
    status: 'published',
    total_seasons: 4,
    total_episodes: 34,
    average_rating: 4.5,
    status_production: 'ended'
})

// Season node
CREATE (season:Content:Season {
    content_id: 'season-stranger-things-s01',
    title: 'Stranger Things: Season 1',
    season_number: 1,
    episode_count: 8,
    release_date: date('2016-07-15')
})

// Episode node
CREATE (ep:Content:Episode {
    content_id: 'episode-stranger-things-s01e01',
    title: 'Chapter One: The Vanishing of Will Byers',
    season_number: 1,
    episode_number: 1,
    duration_seconds: 2880,
    release_date: date('2016-07-15')
})

// Live Event node
CREATE (le:Content:LiveEvent {
    content_id: 'live-nfl-week12-nyg-dal',
    tenant_id: 'org-acme',
    title: 'New York Giants vs Dallas Cowboys',
    scheduled_start: datetime('2026-11-23T13:00:00-05:00'),
    scheduled_end: datetime('2026-11-23T16:30:00-05:00'),
    sport: 'football',
    league: 'NFL',
    season: '2026-2027',
    venue: 'MetLife Stadium',
    status: 'scheduled',
    dvr_enabled: true
})

// ============================================================
// PEOPLE NODES
// ============================================================

CREATE (p:Person {
    person_id: 'person-nolan',
    name: 'Christopher Nolan',
    slug: 'christopher-nolan',
    birth_date: date('1970-07-30'),
    photo_url: 'https://...',
    imdb_id: 'nm0634240'
})

CREATE (a:Person {
    person_id: 'person-dicaprio',
    name: 'Leonardo DiCaprio',
    slug: 'leonardo-dicaprio',
    birth_date: date('1974-11-11'),
    imdb_id: 'nm0000138'
})

// ============================================================
// GENRE NODES
// ============================================================

CREATE (g:Genre {
    genre_id: 'genre-scifi',
    name: 'Science Fiction',
    slug: 'sci-fi'
})

CREATE (g2:Genre {
    genre_id: 'genre-action',
    name: 'Action',
    slug: 'action'
})

CREATE (g3:Genre {
    genre_id: 'genre-thriller',
    name: 'Thriller',
    slug: 'thriller'
})

// ============================================================
// TERRITORY NODES
// ============================================================

CREATE (t:Territory {
    code: 'US',
    name: 'United States'
})

CREATE (t2:Territory {
    code: 'GB',
    name: 'United Kingdom'
})

// ============================================================
// COLLECTION / SHELF NODES
// ============================================================

CREATE (c:Collection {
    collection_id: 'collection-trending-us',
    title: 'Trending Now',
    slug: 'trending-now',
    collection_type: 'algorithmic',
    tenant_id: 'org-acme'
})

// ============================================================
// MEDIA ASSET NODES
// ============================================================

CREATE (asset:MediaAsset {
    asset_id: 'asset-inception-h264-1080p',
    asset_type: 'rendition',
    codec: 'h264',
    width: 1920,
    height: 1080,
    bitrate_kbps: 5000,
    duration_seconds: 8880.234,
    storage_url: 's3://media/inception/h264/1080p.fmp4',
    file_size_bytes: 5540000000,
    status: 'ready',
    drm_key_id: 'key-abc123'
})
```

### Relationship Definitions

```cypher
// ============================================================
// CONTENT HIERARCHY
// ============================================================

// Series -> Season -> Episode
(series)-[:HAS_SEASON {season_number: 1}]->(season)
(season)-[:HAS_EPISODE {episode_number: 1}]->(episode)

// ============================================================
// CREDITS (people <-> content)
// ============================================================

(nolan)-[:DIRECTED]->(inception)
(dicaprio)-[:ACTED_IN {character: 'Cobb', billing_order: 1}]->(inception)
(hans_zimmer)-[:COMPOSED_MUSIC_FOR]->(inception)

// ============================================================
// GENRE RELATIONSHIPS
// ============================================================

(inception)-[:IN_GENRE {is_primary: true}]->(scifi)
(inception)-[:IN_GENRE]->(action)
(inception)-[:IN_GENRE]->(thriller)

// Genre taxonomy
(scifi)-[:SUBGENRE_OF]->(speculative_fiction)

// ============================================================
// TERRITORIAL AVAILABILITY
// ============================================================

(inception)-[:AVAILABLE_IN {
    available_from: datetime('2026-01-01T00:00:00Z'),
    available_until: datetime('2027-12-31T23:59:59Z'),
    monetization_model: 'svod',
    plan_tiers: ['standard', 'premium'],
    is_active: true
}]->(us)

(inception)-[:AVAILABLE_IN {
    available_from: datetime('2026-03-01T00:00:00Z'),
    available_until: datetime('2027-06-30T23:59:59Z'),
    monetization_model: 'svod',
    plan_tiers: ['premium'],
    is_active: true
}]->(gb)

// ============================================================
// BLACKOUT RULES
// ============================================================

(nfl_game)-[:BLACKED_OUT_IN {
    blackout_start: datetime('2026-11-23T13:00:00-05:00'),
    blackout_end: datetime('2026-11-23T19:00:00-05:00'),
    reason: 'local_broadcast_rights',
    affected_regions: ['NY', 'NJ']
}]->(us)

// ============================================================
// MEDIA ASSETS
// ============================================================

(inception)-[:HAS_ASSET]->(asset_h264_1080p)
(inception)-[:HAS_ASSET]->(asset_hevc_4k)
(inception)-[:HAS_MANIFEST {format: 'hls', url: 'https://...'}]->(inception)

// ============================================================
// USER INTERACTIONS (the recommendation gold mine)
// ============================================================

// User watched content
(user1)-[:WATCHED {
    session_id: 'session-abc123',
    watched_at: datetime(),
    duration_seconds: 8200,
    completion_pct: 92.3,
    completed: true,
    device_type: 'smart_tv',
    rating: 4.5
}]->(inception)

// User added to watchlist
(user1)-[:WATCHLISTED {added_at: datetime()}]->(tenet)

// User rated content
(user1)-[:RATED {rating: 4.5, rated_at: datetime()}]->(inception)

// ============================================================
// CONTENT SIMILARITY (precomputed by recommendation engine)
// ============================================================

(inception)-[:SIMILAR_TO {
    score: 0.92,
    algorithm: 'content_based_v3',
    computed_at: datetime(),
    common_features: ['genre:sci-fi', 'director:nolan', 'theme:dreams']
}]->(interstellar)

(inception)-[:SIMILAR_TO {
    score: 0.87,
    algorithm: 'collaborative_filtering_v2',
    computed_at: datetime(),
    reason: 'users_also_watched'
}]->(matrix)

// ============================================================
// TEAM / SPORTS RELATIONSHIPS (for live events)
// ============================================================

CREATE (team:Team {team_id: 'team-nyg', name: 'New York Giants', league: 'NFL'})

(nfl_game)-[:HOME_TEAM]->(team_nyg)
(nfl_game)-[:AWAY_TEAM]->(team_dal)
(nfl_game)-[:IN_LEAGUE {season: '2026-2027', week: 12}]->(nfl)

// ============================================================
// COLLECTION MEMBERSHIP
// ============================================================

(collection_trending)-[:CONTAINS {sort_order: 1, added_at: datetime()}]->(inception)
(collection_trending)-[:CONTAINS {sort_order: 2, added_at: datetime()}]->(stranger_things)
```

### Key Graph Queries (Cypher)

```cypher
// ============================================================
// RECOMMENDATION: "Users who watched X also watched..."
// ============================================================
MATCH (target:Content {content_id: $contentId})
MATCH (target)<-[:WATCHED]-(viewer)-[:WATCHED]->(other:Content)
WHERE other.content_id <> target.content_id
  AND other.status = 'published'
WITH other, count(viewer) AS co_watchers, avg(viewer.rating) AS avg_rating
ORDER BY co_watchers DESC, avg_rating DESC
LIMIT 20
RETURN other.content_id, other.title, other.poster_url,
       co_watchers, round(avg_rating, 1) AS avg_rating

// ============================================================
// PERSONALIZED RECOMMENDATIONS: multi-signal traversal
// ============================================================
MATCH (u:User {user_id: $userId})

// Signal 1: Content similar to what user watched and liked
OPTIONAL MATCH (u)-[w:WATCHED]->(watched:Content)-[sim:SIMILAR_TO]->(rec1:Content)
WHERE w.completion_pct > 70
  AND rec1.status = 'published'
  AND NOT (u)-[:WATCHED]->(rec1)
WITH u, rec1, max(sim.score * w.completion_pct / 100) AS signal1

// Signal 2: Same genre preferences
OPTIONAL MATCH (u)-[:WATCHED]->(g_content:Content)-[:IN_GENRE]->(genre:Genre)
WITH u, rec1, signal1, genre, count(g_content) AS genre_affinity
ORDER BY genre_affinity DESC
LIMIT 5
OPTIONAL MATCH (genre)<-[:IN_GENRE]-(rec2:Content)
WHERE rec2.status = 'published'
  AND NOT (u)-[:WATCHED]->(rec2)
WITH u, rec1, signal1,
     collect(DISTINCT {content: rec2, score: genre_affinity * 0.1}) AS genre_recs

// Signal 3: Popular with users who have similar taste
OPTIONAL MATCH (u)-[:WATCHED]->(shared:Content)<-[:WATCHED]-(similar_user)
WITH u, rec1, signal1, genre_recs, similar_user, count(shared) AS overlap
WHERE overlap > 3
ORDER BY overlap DESC
LIMIT 50
MATCH (similar_user)-[sw:WATCHED]->(rec3:Content)
WHERE NOT (u)-[:WATCHED]->(rec3)
  AND rec3.status = 'published'
  AND sw.completion_pct > 60
WITH rec3, count(similar_user) AS popularity, avg(sw.rating) AS avg_peer_rating
ORDER BY popularity DESC, avg_peer_rating DESC
LIMIT 30
RETURN rec3.content_id, rec3.title, rec3.poster_url,
       popularity, round(avg_peer_rating, 1) AS peer_rating

// ============================================================
// ENTITLEMENT CHECK: graph-based rights traversal
// ============================================================
MATCH (content:Content {content_id: $contentId})
MATCH (territory:Territory {code: $countryCode})

// Check availability
OPTIONAL MATCH (content)-[avail:AVAILABLE_IN]->(territory)
WHERE avail.is_active = true
  AND avail.available_from <= datetime()
  AND (avail.available_until IS NULL OR avail.available_until > datetime())
  AND $planTier IN avail.plan_tiers

// Check blackouts
OPTIONAL MATCH (content)-[blackout:BLACKED_OUT_IN]->(territory)
WHERE blackout.blackout_start <= datetime()
  AND blackout.blackout_end > datetime()

RETURN
    avail IS NOT NULL AS is_available,
    blackout IS NULL AS not_blacked_out,
    avail.monetization_model AS monetization,
    avail.plan_tiers AS required_tiers

// ============================================================
// CONTENT DISCOVERY: "Six degrees of separation" traversal
// Find content connected to a person through multiple roles
// ============================================================
MATCH (p:Person {slug: $personSlug})
MATCH (p)-[role]->(content:Content)
WHERE content.status = 'published'
  AND type(role) IN ['DIRECTED', 'ACTED_IN', 'PRODUCED', 'COMPOSED_MUSIC_FOR']
OPTIONAL MATCH (content)-[:IN_GENRE]->(genre:Genre)
RETURN content.content_id, content.title, content.release_date,
       type(role) AS role,
       CASE WHEN role.character IS NOT NULL THEN role.character ELSE null END AS character,
       collect(DISTINCT genre.name) AS genres
ORDER BY content.release_date DESC

// ============================================================
// CATALOG BROWSE: genre-based with territorial filtering
// ============================================================
MATCH (genre:Genre {slug: $genreSlug})<-[:IN_GENRE]-(content:Content)
MATCH (content)-[avail:AVAILABLE_IN]->(territory:Territory {code: $countryCode})
WHERE content.status = 'published'
  AND content.content_type IN ['movie', 'series']
  AND avail.is_active = true
  AND avail.available_from <= datetime()
  AND (avail.available_until IS NULL OR avail.available_until > datetime())
  AND $planTier IN avail.plan_tiers
OPTIONAL MATCH (content)<-[w:WATCHED]-()
WITH content, avail, count(w) AS watch_count
RETURN content.content_id, content.title, content.poster_url,
       content.average_rating, content.release_date,
       avail.monetization_model,
       watch_count
ORDER BY content.popularity_score DESC
SKIP $offset LIMIT $limit
```

### Neo4j Indexes and Constraints

```cypher
// Uniqueness constraints
CREATE CONSTRAINT content_unique_id FOR (c:Content) REQUIRE c.content_id IS UNIQUE;
CREATE CONSTRAINT person_unique_id FOR (p:Person) REQUIRE p.person_id IS UNIQUE;
CREATE CONSTRAINT genre_unique_slug FOR (g:Genre) REQUIRE g.slug IS UNIQUE;
CREATE CONSTRAINT territory_unique_code FOR (t:Territory) REQUIRE t.code IS UNIQUE;
CREATE CONSTRAINT user_unique_id FOR (u:User) REQUIRE u.user_id IS UNIQUE;
CREATE CONSTRAINT collection_unique_id FOR (c:Collection) REQUIRE c.collection_id IS UNIQUE;
CREATE CONSTRAINT team_unique_id FOR (t:Team) REQUIRE t.team_id IS UNIQUE;

// Performance indexes
CREATE INDEX content_tenant_status FOR (c:Content) ON (c.tenant_id, c.status);
CREATE INDEX content_type FOR (c:Content) ON (c.content_type);
CREATE INDEX content_release FOR (c:Content) ON (c.release_date);
CREATE INDEX content_popularity FOR (c:Content) ON (c.popularity_score);
CREATE INDEX person_slug FOR (p:Person) ON (p.slug);
CREATE INDEX user_tenant FOR (u:User) ON (u.tenant_id);

// Full-text search index
CREATE FULLTEXT INDEX content_search FOR (c:Content)
ON EACH [c.title, c.original_title, c.synopsis_short];
```

---

## 3. TimescaleDB Schema (Analytics & QoE Monitoring)

TimescaleDB (a PostgreSQL extension, running on a separate PostgreSQL instance from the transactional database) handles all time-series workloads: playback telemetry, QoE metrics, CDN performance, and ad impression tracking.

```sql
-- ============================================================
-- PLAYBACK EVENTS (core telemetry hypertable)
-- ============================================================
CREATE TABLE playback_events (
    time            TIMESTAMPTZ NOT NULL,
    session_id      UUID NOT NULL,
    user_id         UUID NOT NULL,
    content_id      UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    event_type      VARCHAR(30) NOT NULL,
    device_type     VARCHAR(30),
    country_code    CHAR(2),
    cdn_provider    VARCHAR(30),
    position_seconds NUMERIC(10,3),
    bitrate_kbps    INTEGER,
    resolution      VARCHAR(20),
    buffer_duration_ms INTEGER,
    buffer_health_seconds NUMERIC(6,2),
    dropped_frames  INTEGER,
    cdn_edge_location VARCHAR(10),
    error_code      VARCHAR(50),
    error_message   TEXT
);

SELECT create_hypertable('playback_events', 'time',
    chunk_time_interval => INTERVAL '6 hours');

-- Compression (compress after 24 hours)
ALTER TABLE playback_events SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'tenant_id, content_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('playback_events', INTERVAL '1 day');

-- Retention (keep 90 days hot, archive to S3 via Cagg + external tools)
SELECT add_retention_policy('playback_events', INTERVAL '90 days');

-- ============================================================
-- QoE SESSION SUMMARIES (completed session metrics)
-- ============================================================
CREATE TABLE qoe_sessions (
    time                TIMESTAMPTZ NOT NULL,   -- session start time
    session_id          UUID NOT NULL,
    user_id             UUID NOT NULL,
    content_id          UUID NOT NULL,
    tenant_id           UUID NOT NULL,
    device_type         VARCHAR(30),
    country_code        CHAR(2),
    cdn_provider        VARCHAR(30),
    startup_time_ms     INTEGER,
    total_play_seconds  INTEGER,
    total_buffer_seconds NUMERIC(8,3),
    buffer_count        INTEGER,
    avg_bitrate_kbps    INTEGER,
    max_bitrate_kbps    INTEGER,
    quality_changes     INTEGER,
    error_count         INTEGER,
    completion_pct      NUMERIC(5,2),
    mos_score           NUMERIC(3,2)     -- ITU-T P.1203 estimated MOS
);

SELECT create_hypertable('qoe_sessions', 'time',
    chunk_time_interval => INTERVAL '1 day');

ALTER TABLE qoe_sessions SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'tenant_id, content_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('qoe_sessions', INTERVAL '7 days');
SELECT add_retention_policy('qoe_sessions', INTERVAL '2 years');

-- ============================================================
-- CDN METRICS (provider performance monitoring)
-- ============================================================
CREATE TABLE cdn_metrics (
    time            TIMESTAMPTZ NOT NULL,
    cdn_provider    VARCHAR(30) NOT NULL,
    region          VARCHAR(50) NOT NULL,
    edge_location   VARCHAR(10),
    latency_p50_ms  INTEGER,
    latency_p95_ms  INTEGER,
    latency_p99_ms  INTEGER,
    throughput_mbps NUMERIC(10,2),
    error_rate_pct  NUMERIC(5,4),
    cache_hit_ratio NUMERIC(5,4),
    requests_count  BIGINT,
    bytes_transferred BIGINT
);

SELECT create_hypertable('cdn_metrics', 'time',
    chunk_time_interval => INTERVAL '1 day');

ALTER TABLE cdn_metrics SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'cdn_provider, region',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('cdn_metrics', INTERVAL '2 days');
SELECT add_retention_policy('cdn_metrics', INTERVAL '1 year');

-- ============================================================
-- AD IMPRESSIONS (ad performance tracking)
-- ============================================================
CREATE TABLE ad_impressions (
    time            TIMESTAMPTZ NOT NULL,
    impression_id   UUID NOT NULL,
    creative_id     UUID NOT NULL,
    campaign_id     UUID NOT NULL,
    user_id         UUID,
    content_id      UUID,
    session_id      UUID,
    event_type      VARCHAR(20) NOT NULL,
    device_type     VARCHAR(30),
    country_code    CHAR(2),
    duration_watched_seconds NUMERIC(6,2),
    was_skipped     BOOLEAN DEFAULT FALSE,
    was_clicked     BOOLEAN DEFAULT FALSE
);

SELECT create_hypertable('ad_impressions', 'time',
    chunk_time_interval => INTERVAL '1 day');

ALTER TABLE ad_impressions SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'campaign_id, creative_id',
    timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('ad_impressions', INTERVAL '3 days');
SELECT add_retention_policy('ad_impressions', INTERVAL '1 year');

-- ============================================================
-- CONTINUOUS AGGREGATES (real-time materialized views)
-- ============================================================

-- Hourly QoE summary by content and country
CREATE MATERIALIZED VIEW qoe_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS bucket,
    tenant_id,
    content_id,
    country_code,
    cdn_provider,
    device_type,
    count(*) AS sessions,
    avg(startup_time_ms) AS avg_startup_ms,
    percentile_agg(startup_time_ms) AS startup_percentiles,
    avg(total_buffer_seconds) AS avg_buffer_seconds,
    sum(buffer_count) AS total_rebuffers,
    avg(avg_bitrate_kbps) AS avg_bitrate,
    avg(completion_pct) AS avg_completion,
    avg(mos_score) AS avg_mos
FROM qoe_sessions
GROUP BY bucket, tenant_id, content_id, country_code, cdn_provider, device_type
WITH NO DATA;

SELECT add_continuous_aggregate_policy('qoe_hourly',
    start_offset => INTERVAL '4 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');

-- Daily content popularity
CREATE MATERIALIZED VIEW content_popularity_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS day,
    tenant_id,
    content_id,
    count(*) AS view_starts,
    count(*) FILTER (WHERE completion_pct >= 90) AS completions,
    avg(total_play_seconds) AS avg_watch_seconds,
    avg(completion_pct) AS avg_completion_pct,
    count(DISTINCT user_id) AS unique_viewers
FROM qoe_sessions
GROUP BY day, tenant_id, content_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('content_popularity_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day');

-- Hourly ad performance
CREATE MATERIALIZED VIEW ad_performance_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS bucket,
    campaign_id,
    creative_id,
    country_code,
    device_type,
    event_type,
    count(*) AS event_count,
    count(*) FILTER (WHERE was_clicked) AS clicks,
    count(*) FILTER (WHERE was_skipped) AS skips,
    avg(duration_watched_seconds) AS avg_watch_duration
FROM ad_impressions
GROUP BY bucket, campaign_id, creative_id, country_code, device_type, event_type
WITH NO DATA;

SELECT add_continuous_aggregate_policy('ad_performance_hourly',
    start_offset => INTERVAL '3 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');
```

---

## 4. Redis Data Structures (Real-Time State)

```
# ============================================================
# ENTITLEMENT CACHE (sub-millisecond access checks)
# ============================================================

# User subscription state
HSET user:sub:{user_id} \
    plan_tier "premium" \
    max_concurrent_streams 4 \
    max_devices 5 \
    max_quality "uhd" \
    ad_supported "false" \
    download_enabled "true" \
    period_end "2026-06-01T00:00:00Z"
EXPIREAT user:sub:{user_id} {period_end_unix}

# Active playback sessions (sorted set: score = last_heartbeat_ts)
ZADD user:sessions:{user_id} {heartbeat_ts} {session_id}
# Expire stale sessions (heartbeat older than 5 minutes)
ZRANGEBYSCORE user:sessions:{user_id} -inf {now - 300}

# Registered devices (set)
SADD user:devices:{user_id} {device_id_1} {device_id_2}

# ============================================================
# CONTENT AVAILABILITY CACHE
# ============================================================

# Available content by territory+tier (set, refreshed periodically)
SADD available:{territory}:{tier} {content_id_1} {content_id_2} ...

# Active blackouts (sorted set: score = blackout_end_ts)
ZADD blackout:{content_id}:{territory} {end_ts} "{start_ts}|{reason}"

# ============================================================
# RATE LIMITING
# ============================================================

# API rate limiting (sliding window)
INCR ratelimit:{user_id}:{window}
EXPIRE ratelimit:{user_id}:{window} 60

# DRM license request rate limiting
INCR drm:ratelimit:{user_id} 
EXPIRE drm:ratelimit:{user_id} 300

# ============================================================
# TRENDING / REAL-TIME POPULARITY
# ============================================================

# Real-time view counts (sorted set, score = view count in last hour)
ZINCRBY trending:{tenant_id}:hourly 1 {content_id}
# Reset hourly via scheduled job

# Real-time concurrent viewers per content
PFADD viewers:{content_id}:{minute_bucket} {user_id}
PFCOUNT viewers:{content_id}:{minute_bucket}

# ============================================================
# RESUME POSITION (fast access for "continue watching")
# ============================================================

HSET resume:{user_id} \
    {content_id_1} "{position_seconds}|{last_watched_ts}" \
    {content_id_2} "{position_seconds}|{last_watched_ts}"

# ============================================================
# FEATURE FLAGS / EXPERIMENT ASSIGNMENTS
# ============================================================

HSET experiments:{user_id} \
    "rec-algorithm-v3" "variant_b" \
    "new-player-ui" "control" \
    "ssai-optimization" "variant_a"
```

---

## 5. Elasticsearch Index Mappings (Catalog Search)

```json
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "content_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "asciifolding", "content_synonym", "content_stemmer"]
        },
        "autocomplete_analyzer": {
          "type": "custom",
          "tokenizer": "autocomplete_tokenizer",
          "filter": ["lowercase"]
        }
      },
      "tokenizer": {
        "autocomplete_tokenizer": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 20,
          "token_chars": ["letter", "digit"]
        }
      },
      "filter": {
        "content_synonym": {
          "type": "synonym",
          "synonyms": ["sci-fi, science fiction", "rom-com, romantic comedy"]
        },
        "content_stemmer": {
          "type": "stemmer",
          "language": "english"
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content_id":       { "type": "keyword" },
      "tenant_id":        { "type": "keyword" },
      "content_type":     { "type": "keyword" },
      "title": {
        "type": "text",
        "analyzer": "content_analyzer",
        "fields": {
          "autocomplete": {
            "type": "text",
            "analyzer": "autocomplete_analyzer",
            "search_analyzer": "standard"
          },
          "keyword": { "type": "keyword" },
          "exact": { "type": "keyword", "normalizer": "lowercase" }
        }
      },
      "original_title":   { "type": "text", "analyzer": "content_analyzer" },
      "synopsis":         { "type": "text", "analyzer": "content_analyzer" },
      "genres":           { "type": "keyword" },
      "tags":             { "type": "keyword" },
      "cast":             { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
      "directors":        { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
      "release_date":     { "type": "date" },
      "year":             { "type": "integer" },
      "duration_seconds": { "type": "integer" },
      "maturity_rating":  { "type": "keyword" },
      "language":         { "type": "keyword" },
      "country_of_origin": { "type": "keyword" },
      "status":           { "type": "keyword" },
      "average_rating":   { "type": "float" },
      "rating_count":     { "type": "integer" },
      "view_count":       { "type": "long" },
      "popularity_score": { "type": "float" },
      "available_territories": { "type": "keyword" },
      "monetization_models": { "type": "keyword" },
      "plan_tiers":       { "type": "keyword" },
      "hdr_formats":      { "type": "keyword" },
      "is_featured":      { "type": "boolean" },
      "poster_url":       { "type": "keyword", "index": false },
      "backdrop_url":     { "type": "keyword", "index": false },
      "suggest": {
        "type": "completion",
        "contexts": [
          { "name": "tenant", "type": "category", "path": "tenant_id" },
          { "name": "territory", "type": "category", "path": "available_territories" }
        ]
      },
      "updated_at":       { "type": "date" }
    }
  }
}
```

---

## 6. Kafka Topic Architecture (Cross-System Synchronization)

Kafka serves as the backbone connecting all databases. When a change occurs in one system, a domain event is published to Kafka and consumed by the other systems to update their respective stores.

```
# Topic structure
streaming.events.users                 # User lifecycle events -> Neo4j, Redis, ES
streaming.events.subscriptions         # Subscription changes -> Redis, Neo4j
streaming.events.content               # Content CRUD -> Neo4j, ES, Redis
streaming.events.availability          # Rights/availability changes -> Neo4j, Redis, ES
streaming.events.playback              # Viewing events -> TimescaleDB, Neo4j (WATCHED)
streaming.events.transcoding           # Job lifecycle -> Neo4j (assets)
streaming.events.drm                   # License events -> TimescaleDB (audit)
streaming.events.advertising           # Ad events -> TimescaleDB
streaming.events.recommendations       # Model updates -> Neo4j (SIMILAR_TO)

# Configuration per topic
# High-volume topics: 64 partitions, 3-day retention
# Low-volume topics: 12 partitions, 7-day retention
```

### Data Flow Examples

```
Content Published:
  1. Admin creates content in PostgreSQL (license agreement)
  2. Event: ContentPublished -> Kafka
  3. Neo4j consumer: creates Content node with relationships
  4. Elasticsearch consumer: indexes content document
  5. Redis consumer: updates available:{territory}:{tier} sets

User Watches Content:
  1. Player sends heartbeats to API
  2. Event: PlaybackHeartbeat -> Kafka
  3. TimescaleDB consumer: inserts into playback_events hypertable
  4. Redis consumer: updates user:sessions, resume position
  5. Neo4j consumer (batched): creates/updates WATCHED relationship

Subscription Changed:
  1. Stripe webhook -> PostgreSQL (subscription record)
  2. Event: SubscriptionUpgraded -> Kafka
  3. Redis consumer: updates user:sub hash
  4. Neo4j consumer: updates User node properties
```

---

## Pros and Cons

### Pros

1. **Best-in-class performance for each workload.** Graph traversals for recommendations execute in single-digit milliseconds in Neo4j versus multi-second JOIN chains in PostgreSQL. Time-series compression in TimescaleDB reduces storage by 90%+ versus raw PostgreSQL tables. Redis delivers sub-millisecond entitlement checks. Each system operates in its optimal zone.

2. **Natural data model for content relationships.** Content-person-genre-territory relationships form a natural graph. Expressing "find movies directed by Christopher Nolan in the sci-fi genre available in the UK on the premium tier that users with similar taste also watched" is a readable 10-line Cypher query versus a 50-line SQL monster with multiple self-joins and subqueries.

3. **Recommendation engine operates at graph speed.** Collaborative filtering ("users who watched X also watched Y"), content-based similarity, and multi-hop relationship traversals are first-class operations in Neo4j. The Neo4j Graph Data Science library provides built-in node similarity, community detection, PageRank, and graph embedding algorithms that can run directly on the data without ETL.

4. **Time-series superpowers for QoE monitoring.** TimescaleDB's continuous aggregates automatically maintain pre-computed hourly and daily rollups of QoE metrics, content popularity, and CDN performance. Compression reduces storage costs by 90%+. Retention policies automatically age out raw data while keeping aggregates indefinitely.

5. **Independent scaling per workload.** Add Neo4j read replicas for recommendation load. Scale TimescaleDB separately for analytics volume. Expand Redis cluster for more entitlement cache capacity. No single bottleneck constrains the entire platform.

6. **Rich search experience.** Elasticsearch provides autocomplete, fuzzy matching, synonym expansion, faceted browsing, and territory-scoped search that is far more sophisticated than PostgreSQL full-text search or Neo4j's built-in text indexes.

7. **Audit and compliance via Kafka.** Every cross-system state change flows through Kafka and can be logged, replayed, or audited. This provides a de facto event log without the complexity of full event sourcing.

### Cons

1. **Significant operational complexity.** Running PostgreSQL, Neo4j, TimescaleDB, Redis, Elasticsearch, and Kafka requires expertise in six distinct database technologies. Each has its own backup strategy, monitoring, upgrade process, security model, and failure modes. Hiring and on-call burden is substantially higher.

2. **Cross-system consistency is eventually consistent.** When content is published, there is a window (typically 100ms-5s) where PostgreSQL has the license data, but Neo4j does not yet have the content node and Elasticsearch has not yet indexed it. Users may see inconsistent results across different platform surfaces during this window.

3. **Complex failure handling.** If the Neo4j consumer falls behind Kafka, content relationships become stale. If Redis loses data, entitlement checks fall back to slower PostgreSQL queries. If Elasticsearch is down, catalog search degrades. Each failure mode requires its own fallback strategy and runbook.

4. **Data duplication across systems.** Content metadata exists in PostgreSQL (license table), Neo4j (Content node), and Elasticsearch (search document). Keeping these in sync requires careful CDC (Change Data Capture) and idempotent consumers. Drift between systems is a constant operational concern.

5. **Development complexity.** Engineers must understand Cypher (Neo4j), SQL (PostgreSQL, TimescaleDB), Redis data structures, Elasticsearch query DSL, and Kafka producer/consumer patterns. The cognitive load is much higher than a single-database approach.

6. **Testing is harder.** Integration tests require spinning up multiple database engines. Local development environments need Docker Compose configurations with 6+ services. CI/CD pipelines are slower and more resource-intensive.

7. **Cost.** Neo4j Enterprise Edition requires a commercial license for production clustering. Running separate database instances for each technology increases cloud infrastructure costs. Kafka cluster costs are non-trivial at scale.

8. **Transaction boundaries are limited.** An operation that needs to atomically update a PostgreSQL subscription record AND a Neo4j content relationship AND a Redis cache cannot use a distributed transaction. Saga patterns or eventual consistency are required, adding application-level complexity.

---

## Migration and Scaling Considerations

### Phase 1: Start Simpler (0-100K users)

Do not begin with the full polyglot architecture. Start with:
- PostgreSQL (with pgvector for basic recommendations and TimescaleDB for events)
- Redis (entitlement caching)
- Skip Neo4j and Elasticsearch initially

### Phase 2: Introduce Specialization (100K-500K users)

- Add Elasticsearch when PostgreSQL full-text search becomes a user experience bottleneck
- Add Kafka for event distribution between services
- Evaluate Neo4j when recommendation query latency exceeds acceptable thresholds (typically >500ms for collaborative filtering on PostgreSQL)

### Phase 3: Full Polyglot (500K-5M+ users)

- Deploy Neo4j cluster for content graph and recommendations
- Separate TimescaleDB onto dedicated instances for analytics isolation
- Redis Cluster with 6+ nodes for entitlement scale
- Elasticsearch cluster with 3+ nodes for catalog search
- Kafka cluster with 3+ brokers, schema registry, and dedicated topics

### Phase 4: Global Scale (5M+ users)

- Multi-region Neo4j with causal cluster (read replicas per region)
- Multi-region TimescaleDB with region-local ingestion
- Redis with edge deployment at CDN PoPs for entitlement checks
- Kafka with MirrorMaker 2 for cross-region replication
- Elasticsearch cross-cluster search for global catalog

### Data Synchronization Strategy

| Source of Truth | Consumers | Sync Mechanism | Lag SLA |
|----------------|-----------|----------------|---------|
| PostgreSQL (users, subscriptions) | Neo4j, Redis, ES | Kafka CDC (Debezium) | <2s |
| PostgreSQL (licenses) | Neo4j, ES | Kafka events | <5s |
| Neo4j (content graph) | ES, Redis | Kafka events | <5s |
| Client SDK (playback events) | TimescaleDB, Neo4j | Kafka direct | <10s (TS), <5min (Neo4j batched) |
| TimescaleDB (aggregates) | Neo4j (popularity) | Scheduled ETL | 1 hour |

### Backup and Recovery

| System | Backup Method | RPO | RTO |
|--------|--------------|-----|-----|
| PostgreSQL | WAL-G continuous | ~0 (streaming) | 15 min |
| Neo4j | neo4j-admin dump + incremental | 1 hour | 30 min |
| TimescaleDB | WAL-G continuous | ~0 (streaming) | 15 min |
| Redis | RDB snapshots + AOF | 1-5 min | 5 min |
| Elasticsearch | Snapshot to S3 | 1 hour | 30 min |
| Kafka | Topic replication (RF=3) | ~0 | Automatic |

---

## Technology Recommendations

| Need | Recommendation |
|------|---------------|
| Transactional core | PostgreSQL 17+ |
| Content graph & recommendations | Neo4j 5.x Enterprise (or Community for dev) |
| Time-series analytics | TimescaleDB 2.x on dedicated PostgreSQL |
| Entitlement cache / sessions | Redis 7+ Cluster |
| Catalog search | Elasticsearch 8.x |
| Event streaming | Apache Kafka 3.x + Confluent Schema Registry |
| CDC | Debezium (PostgreSQL -> Kafka) |
| Vector search | Neo4j GDS node embeddings or pgvector on PostgreSQL |
| Object storage | S3 / GCS / MinIO |
| Monitoring | Grafana + Prometheus + system-specific exporters |
| Infrastructure | Kubernetes with Helm charts per database |

This polyglot model delivers the highest theoretical performance and the most natural data representations for each streaming platform subsystem. However, it comes with the highest operational cost and should be adopted incrementally as the platform's scale and team maturity justify the complexity. The most important guideline is: start with PostgreSQL + Redis and add specialized databases only when you have measured evidence that they solve a real performance or modeling problem you cannot address with your existing stack.

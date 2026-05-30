# Data Model Suggestion 2: Event-Sourced / CQRS Model

> Project: Streaming Platform Backend · Candidate #445 · Generated: 2026-05-25

---

## Overview

This model applies Event Sourcing and Command Query Responsibility Segregation (CQRS) to the streaming platform backend. Every state change -- a user subscribing, content being published, a viewer pressing play, a DRM license being issued -- is captured as an immutable event in an append-only event store. Read-optimized projections (materialized views) are rebuilt from these events to serve different query needs: catalog browsing, entitlement checks, analytics dashboards, and recommendation inputs.

This architecture is a natural fit for a streaming platform where the event stream IS the core product data: viewing behavior, playback telemetry, subscription lifecycle, ad interactions, and content state transitions are all inherently event-shaped. Rather than losing this temporal information by overwriting rows, event sourcing preserves the complete history and enables any number of downstream consumers to derive their own views.

---

## Architecture Overview

```
                                    ┌──────────────────────┐
                                    │   Command Handlers   │
                                    │  (Validation + Rules)│
                                    └──────────┬───────────┘
                                               │
                                    ┌──────────▼───────────┐
                                    │     Event Store      │
                                    │  (Append-Only Log)   │
                                    │   PostgreSQL / Kafka │
                                    └──────────┬───────────┘
                                               │
                          ┌────────────────────┼────────────────────┐
                          │                    │                    │
               ┌──────────▼──────┐  ┌─────────▼───────┐  ┌────────▼────────┐
               │ Catalog         │  │ Entitlement      │  │ Analytics       │
               │ Projection      │  │ Projection       │  │ Projection      │
               │ (PostgreSQL)    │  │ (Redis + PG)     │  │ (ClickHouse)    │
               └─────────────────┘  └──────────────────┘  └─────────────────┘
```

---

## Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Event Store | PostgreSQL (events table) + Apache Kafka (event bus) | PostgreSQL for durable event storage with ACID; Kafka for fan-out to projections |
| Event Bus | Apache Kafka | High-throughput, partitioned, durable event distribution |
| Command Service | Application code (Go/Rust/Java) | Validates commands, enforces invariants, emits events |
| Catalog Read Model | PostgreSQL | Complex relational queries for content browsing |
| Entitlement Read Model | Redis + PostgreSQL | Sub-millisecond entitlement lookups at the edge |
| Analytics Read Model | ClickHouse | Columnar storage for aggregating billions of playback events |
| Recommendation Read Model | PostgreSQL + Redis | Feature store for ML model serving |
| Schema Registry | Confluent Schema Registry (Avro/Protobuf) | Event schema versioning and compatibility enforcement |
| Snapshotting | PostgreSQL | Periodic aggregate snapshots to bound rebuild time |

---

## Event Store Schema

### Core Event Store (PostgreSQL)

```sql
-- ============================================================
-- EVENT STORE: The single source of truth
-- ============================================================
CREATE TABLE event_store (
    event_id            UUID NOT NULL DEFAULT gen_random_uuid(),
    stream_id           VARCHAR(500) NOT NULL,       -- aggregate ID (e.g., 'user:abc123', 'content:xyz')
    stream_type         VARCHAR(100) NOT NULL,       -- aggregate type
    event_type          VARCHAR(200) NOT NULL,        -- e.g., 'UserSubscribed', 'ContentPublished'
    event_version       INTEGER NOT NULL,             -- per-stream sequence number
    global_position     BIGINT GENERATED ALWAYS AS IDENTITY,  -- global ordering
    payload             JSONB NOT NULL,               -- event data
    metadata            JSONB NOT NULL DEFAULT '{}',  -- correlation_id, causation_id, actor_id, ip, etc.
    schema_version      INTEGER NOT NULL DEFAULT 1,   -- payload schema version
    recorded_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, event_version)
) PARTITION BY RANGE (global_position);

-- Global ordering index for projections catching up
CREATE UNIQUE INDEX idx_event_global_position ON event_store (global_position);

-- Event type index for replaying specific event types
CREATE INDEX idx_event_type ON event_store (event_type, global_position);

-- Stream type index for rebuilding projections by aggregate type
CREATE INDEX idx_event_stream_type ON event_store (stream_type, global_position);

-- Partitions (each holds ~10M events)
CREATE TABLE event_store_p0 PARTITION OF event_store
    FOR VALUES FROM (1) TO (10000001);
CREATE TABLE event_store_p1 PARTITION OF event_store
    FOR VALUES FROM (10000001) TO (20000001);
-- ... dynamically managed

-- ============================================================
-- STREAM METADATA: optimistic concurrency control
-- ============================================================
CREATE TABLE stream_metadata (
    stream_id       VARCHAR(500) PRIMARY KEY,
    stream_type     VARCHAR(100) NOT NULL,
    current_version INTEGER NOT NULL DEFAULT 0,
    snapshot_version INTEGER,
    snapshot_data   JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- PROJECTION CHECKPOINTS: track consumer positions
-- ============================================================
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(200) PRIMARY KEY,
    last_position   BIGINT NOT NULL DEFAULT 0,
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT now(),
    status          VARCHAR(20) NOT NULL DEFAULT 'running'
                    CHECK (status IN ('running', 'paused', 'rebuilding', 'failed')),
    error_message   TEXT
);

-- ============================================================
-- DEAD LETTER QUEUE: failed event processing
-- ============================================================
CREATE TABLE dead_letter_events (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_id        UUID NOT NULL,
    projection_name VARCHAR(200) NOT NULL,
    event_type      VARCHAR(200) NOT NULL,
    payload         JSONB NOT NULL,
    error_message   TEXT NOT NULL,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    max_retries     INTEGER NOT NULL DEFAULT 5,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_retry_at   TIMESTAMPTZ
);
```

### Kafka Topic Structure

```
# Domain event topics (partitioned by stream_id for ordering guarantees)

streaming.events.user              # UserRegistered, UserSubscribed, UserCancelled, etc.
streaming.events.subscription      # SubscriptionCreated, PlanChanged, PaymentReceived, etc.
streaming.events.content           # ContentCreated, ContentPublished, MetadataUpdated, etc.
streaming.events.entitlement       # EntitlementGranted, EntitlementRevoked, etc.
streaming.events.playback          # PlaybackStarted, PlaybackPaused, PlaybackCompleted, etc.
streaming.events.drm               # LicenseRequested, LicenseGranted, LicenseDenied, etc.
streaming.events.transcoding       # JobQueued, JobStarted, JobCompleted, JobFailed, etc.
streaming.events.advertising       # AdRequested, AdImpression, AdCompleted, AdClicked, etc.
streaming.events.recommendation    # ModelTrained, RecommendationServed, FeedbackReceived, etc.

# Each topic: 24-64 partitions, 7-day retention, compacted where appropriate
```

---

## Event Type Catalog

### User Lifecycle Events

```json
// UserRegistered
{
    "event_type": "UserRegistered",
    "stream_type": "User",
    "stream_id": "user:550e8400-e29b-41d4-a716-446655440000",
    "payload": {
        "user_id": "550e8400-e29b-41d4-a716-446655440000",
        "tenant_id": "org:acme-streaming",
        "email": "viewer@example.com",
        "display_name": "Jane Viewer",
        "locale": "en-US",
        "country_code": "US",
        "registration_source": "web"
    },
    "metadata": {
        "correlation_id": "req-abc123",
        "ip_address": "203.0.113.42",
        "user_agent": "Mozilla/5.0..."
    }
}

// UserSubscribed
{
    "event_type": "UserSubscribed",
    "stream_type": "User",
    "payload": {
        "user_id": "550e8400...",
        "plan_id": "plan:premium-monthly",
        "plan_tier": "premium",
        "price_cents": 1999,
        "currency": "USD",
        "billing_interval": "month",
        "trial_days": 14,
        "payment_provider": "stripe",
        "external_subscription_id": "sub_abc123"
    }
}

// UserDeviceRegistered
{
    "event_type": "UserDeviceRegistered",
    "stream_type": "User",
    "payload": {
        "user_id": "550e8400...",
        "device_id": "dev:xyz789",
        "device_type": "smart_tv",
        "device_name": "Living Room Samsung",
        "device_token": "fcm:abc..."
    }
}
```

### Content Lifecycle Events

```json
// ContentCreated
{
    "event_type": "ContentCreated",
    "stream_type": "Content",
    "stream_id": "content:movie-inception-2010",
    "payload": {
        "content_id": "movie-inception-2010",
        "tenant_id": "org:acme-streaming",
        "content_type": "movie",
        "title": "Inception",
        "original_title": "Inception",
        "description": "A thief who steals corporate secrets...",
        "release_date": "2010-07-16",
        "duration_seconds": 8880,
        "maturity_rating": "PG-13",
        "language": "en",
        "genres": ["sci-fi", "action", "thriller"],
        "credits": [
            {"person_id": "person:nolan", "role": "director"},
            {"person_id": "person:dicaprio", "role": "actor", "character": "Cobb"}
        ]
    }
}

// ContentAvailabilitySet
{
    "event_type": "ContentAvailabilitySet",
    "stream_type": "Content",
    "payload": {
        "content_id": "movie-inception-2010",
        "territory": "US",
        "available_from": "2026-01-01T00:00:00Z",
        "available_until": "2027-12-31T23:59:59Z",
        "monetization_model": "svod",
        "plan_tiers": ["standard", "premium"]
    }
}

// ContentBlackoutApplied
{
    "event_type": "ContentBlackoutApplied",
    "stream_type": "Content",
    "payload": {
        "content_id": "live-event-nfl-week12",
        "territory": "US",
        "affected_regions": ["NY", "NJ"],
        "blackout_start": "2026-11-23T13:00:00-05:00",
        "blackout_end": "2026-11-23T19:00:00-05:00",
        "reason": "local_broadcast_rights"
    }
}

// TranscodingCompleted
{
    "event_type": "TranscodingCompleted",
    "stream_type": "Content",
    "payload": {
        "content_id": "movie-inception-2010",
        "job_id": "job:abc123",
        "source_asset_id": "asset:source-001",
        "output_asset_id": "asset:rendition-h264-1080p",
        "codec": "h264",
        "width": 1920,
        "height": 1080,
        "bitrate_kbps": 5000,
        "duration_seconds": 8880.234,
        "storage_key": "s3://media/inception/h264/1080p.fmp4",
        "processing_time_seconds": 342,
        "cost_cents": 1250
    }
}
```

### Playback & Viewing Events

```json
// PlaybackStarted
{
    "event_type": "PlaybackStarted",
    "stream_type": "Playback",
    "stream_id": "playback:session-abc123",
    "payload": {
        "session_id": "session-abc123",
        "user_id": "550e8400...",
        "content_id": "movie-inception-2010",
        "device_id": "dev:xyz789",
        "device_type": "smart_tv",
        "resume_position_seconds": 1234,
        "selected_audio_language": "en",
        "selected_subtitle_language": null,
        "quality_requested": "auto",
        "cdn_provider": "cloudfront",
        "ip_address": "203.0.113.42",
        "country_code": "US"
    }
}

// PlaybackHeartbeat (every 30 seconds)
{
    "event_type": "PlaybackHeartbeat",
    "stream_type": "Playback",
    "payload": {
        "session_id": "session-abc123",
        "position_seconds": 1264,
        "bitrate_kbps": 5200,
        "resolution": "1920x1080",
        "buffer_health_seconds": 12.5,
        "dropped_frames": 0,
        "cdn_provider": "cloudfront",
        "cdn_edge_location": "IAD"
    }
}

// PlaybackBufferingStarted
{
    "event_type": "PlaybackBufferingStarted",
    "stream_type": "Playback",
    "payload": {
        "session_id": "session-abc123",
        "position_seconds": 2100,
        "current_bitrate_kbps": 5200,
        "buffer_health_seconds": 0.0,
        "cdn_provider": "cloudfront"
    }
}

// PlaybackQualityChanged
{
    "event_type": "PlaybackQualityChanged",
    "stream_type": "Playback",
    "payload": {
        "session_id": "session-abc123",
        "previous_bitrate_kbps": 5200,
        "new_bitrate_kbps": 3000,
        "previous_resolution": "1920x1080",
        "new_resolution": "1280x720",
        "reason": "bandwidth_adaptation"
    }
}

// PlaybackCompleted
{
    "event_type": "PlaybackCompleted",
    "stream_type": "Playback",
    "payload": {
        "session_id": "session-abc123",
        "user_id": "550e8400...",
        "content_id": "movie-inception-2010",
        "total_watch_seconds": 8200,
        "completion_pct": 92.3,
        "total_buffer_seconds": 3.2,
        "buffer_count": 2,
        "quality_changes": 3,
        "startup_time_ms": 1200,
        "avg_bitrate_kbps": 4800
    }
}
```

### Subscription & Payment Events

```json
// SubscriptionPaymentReceived
{
    "event_type": "SubscriptionPaymentReceived",
    "stream_type": "Subscription",
    "stream_id": "subscription:sub-xyz789",
    "payload": {
        "subscription_id": "sub-xyz789",
        "user_id": "550e8400...",
        "plan_id": "plan:premium-monthly",
        "amount_cents": 1999,
        "currency": "USD",
        "payment_provider": "stripe",
        "external_payment_id": "pi_abc123",
        "period_start": "2026-05-01T00:00:00Z",
        "period_end": "2026-06-01T00:00:00Z"
    }
}

// SubscriptionCancelled
{
    "event_type": "SubscriptionCancelled",
    "stream_type": "Subscription",
    "payload": {
        "subscription_id": "sub-xyz789",
        "user_id": "550e8400...",
        "cancel_reason": "too_expensive",
        "effective_at": "2026-06-01T00:00:00Z",
        "refund_amount_cents": 0
    }
}
```

### DRM & Entitlement Events

```json
// EntitlementGranted
{
    "event_type": "EntitlementGranted",
    "stream_type": "Entitlement",
    "stream_id": "entitlement:user-550e-content-inception",
    "payload": {
        "user_id": "550e8400...",
        "content_id": "movie-inception-2010",
        "entitlement_type": "subscription",
        "source_subscription_id": "sub-xyz789",
        "granted_at": "2026-05-25T10:00:00Z",
        "expires_at": "2026-06-01T00:00:00Z",
        "max_quality": "uhd",
        "download_allowed": true
    }
}

// DrmLicenseIssued
{
    "event_type": "DrmLicenseIssued",
    "stream_type": "DRM",
    "payload": {
        "user_id": "550e8400...",
        "content_id": "movie-inception-2010",
        "drm_system": "widevine",
        "security_level": "L1",
        "device_id": "dev:xyz789",
        "license_duration_seconds": 86400,
        "max_resolution": "uhd",
        "offline_allowed": false,
        "ip_address": "203.0.113.42",
        "country_code": "US"
    }
}
```

### Advertising Events

```json
// AdPodRequested
{
    "event_type": "AdPodRequested",
    "stream_type": "Advertising",
    "stream_id": "ad-session:sess-abc123-break-2",
    "payload": {
        "session_id": "session-abc123",
        "user_id": "550e8400...",
        "content_id": "movie-inception-2010",
        "break_type": "midroll",
        "break_position_seconds": 1800,
        "max_duration_seconds": 90,
        "targeting_signals": {
            "age_range": "25-34",
            "gender": "unknown",
            "country": "US",
            "content_genre": "sci-fi",
            "device_type": "smart_tv",
            "subscription_tier": "basic"
        }
    }
}

// AdImpressionRecorded
{
    "event_type": "AdImpressionRecorded",
    "stream_type": "Advertising",
    "payload": {
        "session_id": "session-abc123",
        "creative_id": "creative:nike-air-001",
        "campaign_id": "campaign:nike-summer-2026",
        "impression_type": "start",
        "quartile": null,
        "duration_watched_seconds": 0,
        "skippable": true,
        "device_type": "smart_tv"
    }
}
```

---

## Read Model Projections

### 1. Catalog Projection (PostgreSQL)

```sql
-- Materialized from Content* events
-- Provides the browsable content catalog

CREATE TABLE catalog_projection (
    content_id      VARCHAR(200) PRIMARY KEY,
    tenant_id       VARCHAR(200) NOT NULL,
    content_type    VARCHAR(20) NOT NULL,
    parent_id       VARCHAR(200),
    title           VARCHAR(500) NOT NULL,
    slug            VARCHAR(500) NOT NULL,
    description     TEXT,
    release_date    DATE,
    duration_seconds INTEGER,
    maturity_rating VARCHAR(10),
    language        VARCHAR(10),
    genres          TEXT[],
    tags            TEXT[],
    credits         JSONB,                 -- denormalized cast/crew
    images          JSONB,                 -- denormalized poster/backdrop URLs
    average_rating  NUMERIC(3,2),
    rating_count    INTEGER DEFAULT 0,
    view_count      BIGINT DEFAULT 0,
    popularity_score NUMERIC(10,4) DEFAULT 0,
    status          VARCHAR(20) NOT NULL,
    available_territories CHAR(2)[],       -- derived from availability events
    monetization_models TEXT[],            -- derived from availability events
    streaming_urls  JSONB,                 -- derived from transcoding events
    drm_key_ids     JSONB,
    is_featured     BOOLEAN DEFAULT FALSE,
    published_at    TIMESTAMPTZ,
    last_event_position BIGINT NOT NULL,   -- checkpoint for idempotent updates
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_catalog_tenant ON catalog_projection (tenant_id, status);
CREATE INDEX idx_catalog_genres ON catalog_projection USING GIN (genres);
CREATE INDEX idx_catalog_territories ON catalog_projection USING GIN (available_territories);
CREATE INDEX idx_catalog_search ON catalog_projection
    USING GIN (to_tsvector('english', title || ' ' || COALESCE(description, '')));
CREATE INDEX idx_catalog_popularity ON catalog_projection (tenant_id, popularity_score DESC);
```

### 2. Entitlement Projection (Redis + PostgreSQL)

```sql
-- PostgreSQL backing store for entitlement decisions
-- Redis caches the hot-path lookup

CREATE TABLE entitlement_projection (
    user_id             VARCHAR(200) NOT NULL,
    content_id          VARCHAR(200) NOT NULL,
    entitlement_type    VARCHAR(20) NOT NULL,
    plan_tier           VARCHAR(20),
    max_quality         VARCHAR(10),
    download_allowed    BOOLEAN DEFAULT FALSE,
    granted_at          TIMESTAMPTZ NOT NULL,
    expires_at          TIMESTAMPTZ,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    last_event_position BIGINT NOT NULL,
    PRIMARY KEY (user_id, content_id)
);

CREATE INDEX idx_entitlement_expiry ON entitlement_projection (expires_at)
    WHERE is_active = TRUE;

-- User subscription state (derived from subscription events)
CREATE TABLE user_subscription_projection (
    user_id             VARCHAR(200) PRIMARY KEY,
    tenant_id           VARCHAR(200) NOT NULL,
    plan_id             VARCHAR(200),
    plan_tier           VARCHAR(20),
    status              VARCHAR(20) NOT NULL,
    max_concurrent_streams INTEGER DEFAULT 1,
    max_devices         INTEGER DEFAULT 5,
    max_quality         VARCHAR(10) DEFAULT 'hd',
    ad_supported        BOOLEAN DEFAULT FALSE,
    current_period_end  TIMESTAMPTZ,
    active_sessions     INTEGER DEFAULT 0,  -- incremented by session events
    registered_devices  INTEGER DEFAULT 0,
    last_event_position BIGINT NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```
# Redis data structures for sub-millisecond entitlement checks

# User subscription state (hash)
HSET user:entitlement:{user_id} \
    plan_tier "premium" \
    max_streams 4 \
    max_quality "uhd" \
    expires_at "2026-06-01T00:00:00Z" \
    active_sessions 2

# Active sessions set (sorted set by last heartbeat)
ZADD user:sessions:{user_id} {timestamp} {session_id}

# Content availability by territory (set)
SADD content:available:{territory}:{plan_tier} {content_id_1} {content_id_2}

# Blackout check (sorted set with time ranges)
ZADD blackout:{content_id}:{territory} {blackout_end_ts} {blackout_start_ts}

# Device registry (set)
SADD user:devices:{user_id} {device_id_1} {device_id_2}
```

### 3. Analytics Projection (ClickHouse)

```sql
-- ClickHouse tables for high-volume analytics
-- Rebuilt from PlaybackStarted, PlaybackHeartbeat, PlaybackCompleted events

CREATE TABLE playback_analytics (
    event_time          DateTime64(3),
    event_date          Date MATERIALIZED toDate(event_time),
    event_type          LowCardinality(String),
    session_id          String,
    user_id             String,
    content_id          String,
    content_type        LowCardinality(String),
    tenant_id           String,
    device_type         LowCardinality(String),
    country_code        LowCardinality(FixedString(2)),
    region              LowCardinality(String),
    cdn_provider        LowCardinality(String),
    position_seconds    Float64,
    bitrate_kbps        UInt32,
    resolution          LowCardinality(String),
    buffer_duration_ms  UInt32,
    startup_time_ms     UInt32,
    quality_changes     UInt16,
    is_completed        UInt8
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_time)
ORDER BY (tenant_id, content_id, event_time)
TTL event_date + INTERVAL 2 YEAR
SETTINGS index_granularity = 8192;

-- QoE aggregation (materialized view for real-time dashboards)
CREATE MATERIALIZED VIEW qoe_hourly_mv
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(hour)
ORDER BY (tenant_id, content_id, country_code, cdn_provider, device_type, hour)
AS SELECT
    toStartOfHour(event_time) AS hour,
    tenant_id,
    content_id,
    country_code,
    cdn_provider,
    device_type,
    count() AS session_count,
    sum(buffer_duration_ms) AS total_buffer_ms,
    avg(startup_time_ms) AS avg_startup_ms,
    avg(bitrate_kbps) AS avg_bitrate,
    sum(is_completed) AS completions,
    avg(quality_changes) AS avg_quality_changes
FROM playback_analytics
WHERE event_type = 'PlaybackCompleted'
GROUP BY hour, tenant_id, content_id, country_code, cdn_provider, device_type;

-- Content popularity (materialized view)
CREATE MATERIALIZED VIEW content_popularity_mv
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(day)
ORDER BY (tenant_id, content_id, day)
AS SELECT
    toDate(event_time) AS day,
    tenant_id,
    content_id,
    count() AS view_starts,
    countIf(is_completed = 1) AS completions,
    avg(position_seconds) AS avg_watch_seconds
FROM playback_analytics
WHERE event_type IN ('PlaybackStarted', 'PlaybackCompleted')
GROUP BY day, tenant_id, content_id;

-- Ad performance analytics
CREATE TABLE ad_analytics (
    event_time          DateTime64(3),
    event_date          Date MATERIALIZED toDate(event_time),
    event_type          LowCardinality(String),
    session_id          String,
    user_id             String,
    content_id          String,
    creative_id         String,
    campaign_id         String,
    break_type          LowCardinality(String),
    device_type         LowCardinality(String),
    country_code        LowCardinality(FixedString(2)),
    duration_watched_seconds Float32,
    was_skipped         UInt8,
    was_clicked         UInt8
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_time)
ORDER BY (campaign_id, creative_id, event_time)
TTL event_date + INTERVAL 1 YEAR;
```

### 4. Recommendation Feature Store Projection

```sql
-- PostgreSQL tables feeding the recommendation engine
-- Rebuilt from PlaybackCompleted, UserRated, WatchlistAdded events

CREATE TABLE user_content_interactions (
    user_id         VARCHAR(200) NOT NULL,
    content_id      VARCHAR(200) NOT NULL,
    watch_count     INTEGER DEFAULT 0,
    total_watch_seconds INTEGER DEFAULT 0,
    max_completion_pct NUMERIC(5,2) DEFAULT 0,
    completed       BOOLEAN DEFAULT FALSE,
    rating          NUMERIC(2,1),
    in_watchlist    BOOLEAN DEFAULT FALSE,
    last_watched_at TIMESTAMPTZ,
    last_event_position BIGINT NOT NULL,
    PRIMARY KEY (user_id, content_id)
);

CREATE INDEX idx_interactions_user ON user_content_interactions (user_id, last_watched_at DESC);

-- User preference vector (derived from viewing patterns)
CREATE TABLE user_preference_vectors (
    user_id         VARCHAR(200) PRIMARY KEY,
    genre_weights   JSONB NOT NULL DEFAULT '{}',   -- {"sci-fi": 0.8, "comedy": 0.3, ...}
    avg_watch_duration_seconds INTEGER,
    preferred_languages TEXT[],
    preferred_device_types TEXT[],
    active_hours    JSONB,                          -- {"weekday_peak": "20:00-23:00", ...}
    churn_risk_score NUMERIC(5,4),
    segment_labels  TEXT[],                         -- clustering-derived segments
    vector_embedding FLOAT4[],                      -- user embedding for ANN search
    last_computed   TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Content feature vectors (derived from content metadata + aggregated viewing signals)
CREATE TABLE content_feature_vectors (
    content_id      VARCHAR(200) PRIMARY KEY,
    genres          TEXT[],
    avg_completion_pct NUMERIC(5,2),
    popularity_score NUMERIC(10,4),
    trending_score  NUMERIC(10,4),
    avg_rating      NUMERIC(3,2),
    rating_count    INTEGER DEFAULT 0,
    similar_content_ids VARCHAR(200)[],            -- pre-computed neighbors
    vector_embedding FLOAT4[],                     -- content embedding for ANN search
    last_computed   TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 5. Transcoding & Asset Projection

```sql
-- Derived from TranscodingQueued, TranscodingStarted, TranscodingCompleted, TranscodingFailed events

CREATE TABLE asset_projection (
    asset_id        VARCHAR(200) PRIMARY KEY,
    content_id      VARCHAR(200) NOT NULL,
    asset_type      VARCHAR(20) NOT NULL,
    codec           VARCHAR(20),
    width           INTEGER,
    height          INTEGER,
    bitrate_kbps    INTEGER,
    duration_seconds NUMERIC(10,3),
    storage_url     TEXT,
    file_size_bytes BIGINT,
    status          VARCHAR(20) NOT NULL,
    last_event_position BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_asset_content ON asset_projection (content_id, asset_type);

CREATE TABLE transcode_job_projection (
    job_id          VARCHAR(200) PRIMARY KEY,
    content_id      VARCHAR(200) NOT NULL,
    source_asset_id VARCHAR(200),
    output_asset_id VARCHAR(200),
    profile         VARCHAR(50),
    status          VARCHAR(20) NOT NULL,
    progress_pct    NUMERIC(5,2) DEFAULT 0,
    cost_cents      INTEGER,
    error_message   TEXT,
    queued_at       TIMESTAMPTZ,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    last_event_position BIGINT NOT NULL
);

CREATE INDEX idx_job_status ON transcode_job_projection (status)
    WHERE status IN ('queued', 'running');
```

---

## Command Handlers (Domain Logic)

### Entitlement Check Command (Pseudocode)

```
function CheckEntitlement(userId, contentId, deviceId, ipAddress):
    // 1. Resolve user's country from IP
    country = geolocate(ipAddress)

    // 2. Check subscription state from read model (Redis)
    sub = redis.HGETALL("user:entitlement:{userId}")
    if sub is empty or sub.expires_at < now():
        return DENIED("no_active_subscription")

    // 3. Check concurrent stream limit
    activeSessions = redis.ZCOUNT("user:sessions:{userId}", now() - 5min, "+inf")
    if activeSessions >= sub.max_streams:
        return DENIED("concurrent_stream_limit")

    // 4. Check content availability in territory
    available = redis.SISMEMBER("content:available:{country}:{sub.plan_tier}", contentId)
    if not available:
        return DENIED("not_available_in_territory")

    // 5. Check blackout
    blackouts = redis.ZRANGEBYSCORE("blackout:{contentId}:{country}", now(), "+inf")
    for blackout in blackouts:
        if blackout.start <= now() <= blackout.end:
            return DENIED("blackout_active")

    // 6. Check device limit
    deviceCount = redis.SCARD("user:devices:{userId}")
    if deviceId not in registered_devices and deviceCount >= sub.max_devices:
        return DENIED("device_limit_exceeded")

    // 7. Issue entitlement token (emit event)
    emit EntitlementGranted(userId, contentId, sub.plan_tier, sub.max_quality)
    return GRANTED(playbackToken, maxQuality)
```

---

## Pros and Cons

### Pros

1. **Complete audit trail for compliance.** Every subscription change, payment, entitlement decision, and DRM license issuance is permanently recorded. This is invaluable for financial auditing, rights dispute resolution, and regulatory compliance. You can answer "why was this user denied access at 3:47 PM on Tuesday?" by replaying the event stream.

2. **Natural fit for viewing telemetry.** Playback events (play, pause, seek, buffer, heartbeat) are inherently append-only temporal data. Event sourcing does not force these into an unnatural CRUD model -- it captures them as-is.

3. **Multiple specialized read models from one truth.** The same event stream feeds the catalog browser (PostgreSQL), entitlement checker (Redis), analytics dashboard (ClickHouse), and recommendation engine (feature store). Each read model is optimized for its access pattern without compromising the others.

4. **Temporal queries and time travel.** Need to know what a user's subscription state was last Thursday? Replay events up to that point. Need to rebuild analytics after fixing a bug in the aggregation logic? Replay from the event store. This is impossible with overwrite-based models.

5. **Independent scaling of reads and writes.** Event ingestion (writes) scales by adding Kafka partitions. Each read model scales independently: add ClickHouse nodes for analytics, add Redis cluster nodes for entitlement checks.

6. **Resilient to projection failures.** If the analytics projection crashes, no data is lost -- it rebuilds from the event store when it comes back. Dead letter queues handle individual event processing failures without blocking the pipeline.

7. **A/B testing and experimentation friendly.** New recommendation algorithms can consume the same event stream and build competing projections. Compare results without touching production read models.

### Cons

1. **Eventual consistency requires careful UX design.** A user upgrades their subscription but the entitlement projection has not caught up yet -- they see "access denied" for a few seconds. This requires optimistic UI updates, correlation ID tracking, and clear feedback when operations are still processing.

2. **Significantly higher operational complexity.** Running Kafka (or equivalent), multiple projection databases (PostgreSQL, Redis, ClickHouse), schema registry, and dead letter queue monitoring adds substantial operational burden compared to a single PostgreSQL instance.

3. **Event schema evolution is hard.** Changing event payloads (adding fields, renaming fields, changing types) requires versioning strategies (upcasting, weak schema), schema registry enforcement, and backward-compatible consumers. Getting this wrong corrupts projections.

4. **Projection rebuild time.** As the event store grows to billions of events, rebuilding a projection from scratch takes hours or days. Snapshotting mitigates this but adds complexity. A corrupted projection during peak traffic is a serious incident.

5. **Debugging is non-trivial.** When a user reports incorrect data, you must trace through the event stream, identify which events contributed to the current state, check each projection's checkpoint, and verify the projection logic. This is harder than querying a single database table.

6. **Over-engineering risk for smaller deployments.** A streaming platform with 10K users does not need Kafka, ClickHouse, and five separate projections. The infrastructure cost and cognitive load are disproportionate to the scale.

7. **Idempotency must be enforced everywhere.** Every event handler in every projection must be idempotent (safe to process the same event twice). Missing this causes duplicate records, double-counted views, or incorrect entitlement states.

---

## Migration and Scaling Considerations

### Phase 1: Simplified Event Sourcing (0-100K users)

- PostgreSQL as both event store and read model store
- Skip Kafka initially; use PostgreSQL LISTEN/NOTIFY for event fanout
- In-process projection updaters (same application reads events and updates projections)
- Redis for entitlement caching only
- Single ClickHouse node for analytics (or TimescaleDB on the same PostgreSQL)

### Phase 2: Distributed Event Bus (100K-1M users)

- Introduce Kafka for event distribution
- Split projections into independent services
- Add Confluent Schema Registry for event contract management
- ClickHouse cluster for analytics (3+ nodes)
- Redis Cluster for entitlement projection (6+ nodes)
- Implement snapshotting for aggregates with >10K events

### Phase 3: Global Scale (1M-10M+ users)

- Multi-region Kafka clusters with MirrorMaker 2
- Event store partitioned across multiple PostgreSQL instances by stream_type
- Edge-deployed entitlement caches (Redis at CDN PoPs)
- Tiered event retention: hot (Kafka, 7 days) -> warm (PostgreSQL, 1 year) -> cold (S3 Parquet, indefinite)
- Separate Kafka clusters for high-volume playback events vs. lower-volume domain events
- CDC (Change Data Capture) from projections to Elasticsearch for catalog search

### Event Store Sizing Estimates

| Event Type | Volume (1M users) | Avg Size | Daily Storage |
|-----------|-------------------|----------|---------------|
| PlaybackHeartbeat | ~500M/day | 500 bytes | ~250 GB |
| PlaybackStarted/Completed | ~10M/day | 1 KB | ~10 GB |
| AdImpression | ~50M/day | 400 bytes | ~20 GB |
| Subscription events | ~50K/day | 800 bytes | ~40 MB |
| Content events | ~5K/day | 2 KB | ~10 MB |
| DRM license events | ~20M/day | 600 bytes | ~12 GB |
| **Total** | **~580M/day** | | **~292 GB/day** |

At this volume, the event store grows by ~8.7 TB/month. Tiered storage and compaction are essential. Playback heartbeats should flow directly to Kafka/ClickHouse and skip the PostgreSQL event store entirely -- they are analytical events, not domain events that need replay.

### Key Architectural Decisions

1. **Separate analytical events from domain events.** Playback heartbeats are high-volume telemetry. Subscription changes are low-volume domain events. Route them through different pipelines with different retention policies.

2. **Use event-carried state transfer for projections.** Events should carry enough data that projections do not need to look up external state. Include denormalized fields (content_type, plan_tier) in events even though they duplicate source data.

3. **Snapshot aggressively.** User aggregates with years of subscription history accumulate thousands of events. Snapshot every 100 events to bound replay time.

4. **Dead letter with alerting.** Every projection must have a dead letter queue with automated alerts. A silently failing projection is worse than a loudly crashing one.

---

## Technology Recommendations

| Need | Recommendation |
|------|---------------|
| Event store (durable) | PostgreSQL 17+ with partitioned event_store table |
| Event bus (distribution) | Apache Kafka 3.x with Confluent Schema Registry |
| Catalog read model | PostgreSQL 17+ |
| Entitlement read model | Redis 7+ Cluster |
| Analytics read model | ClickHouse 24+ |
| Recommendation features | PostgreSQL + pgvector for embeddings |
| Search | Elasticsearch 8.x / OpenSearch |
| Event serialization | Avro (schema evolution) or Protobuf (performance) |
| Monitoring | Kafka lag monitoring (Burrow), projection checkpoint dashboards |
| Backup | WAL-G for PostgreSQL; Kafka topic mirroring for DR |

This event-sourced model is the most architecturally ambitious option. It excels when the streaming platform needs rich analytics, complete audit trails, and the ability to derive multiple specialized views from a single event stream. However, it carries significant operational complexity and should be adopted incrementally -- starting with simplified event sourcing on PostgreSQL and evolving toward the full distributed architecture as scale demands it.

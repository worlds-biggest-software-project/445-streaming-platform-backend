# Data Model Suggestion 3: Hybrid Relational + Document (PostgreSQL with JSONB)

> Project: Streaming Platform Backend · Candidate #445 · Generated: 2026-05-25

---

## Overview

This model uses PostgreSQL as a unified database but strategically mixes fully normalized relational columns for stable, frequently queried, and integrity-critical data with JSONB columns for flexible, variable, and rapidly evolving data. The goal is to capture the best of both worlds: relational rigor for subscriptions, payments, entitlements, and rights management; document flexibility for content metadata, device capabilities, encoding profiles, ad targeting rules, and analytics payloads.

This hybrid pattern is particularly well-suited to streaming platforms because content metadata is inherently heterogeneous. A movie, a live sports event, a podcast episode, and an interactive educational video each carry radically different metadata fields. Forcing all of them into a single normalized table hierarchy creates sparse columns, excessive joins, and constant schema migrations. JSONB columns absorb this variability while still supporting indexed queries, containment operators, and partial updates.

---

## Design Philosophy

**Relational columns for:**
- Identity and authentication (users, tenants)
- Financial data (subscriptions, payments, invoices)
- Entitlement enforcement (access rights, device limits, concurrent streams)
- Content rights and licensing (territorial availability, blackout rules, license agreements)
- Foreign key relationships and referential integrity
- Fields used in WHERE clauses, JOINs, GROUP BY, and ORDER BY

**JSONB columns for:**
- Content metadata that varies by content type (movie extras, series episode guides, live event schedules)
- Device capabilities and user agent properties
- Encoding parameters and transcoding job configuration
- Ad targeting rules and audience segment definitions
- QoE telemetry payloads (varying by player SDK version)
- Feature flags, tenant configuration, and experimental settings
- A/B test variant configuration
- Webhook payloads and external system responses

---

## Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Primary Database | PostgreSQL 17+ | Native JSONB with GIN indexing, full SQL + document query in one engine |
| Connection Pooling | PgBouncer | Transaction-mode pooling for microservice connections |
| Caching | Redis 7+ | Entitlement hot-path, session state, catalog cache |
| Search | PostgreSQL full-text + Elasticsearch | pg_trgm for simple searches; Elasticsearch for faceted catalog |
| Time-series extension | TimescaleDB | Hypertables for playback events on the same PostgreSQL instance |
| Vector extension | pgvector | Recommendation embeddings without a separate database |
| Migrations | Flyway / golang-migrate | Schema versioning; JSONB columns reduce migration frequency |

---

## Complete Schema Definition

### 1. Multi-Tenancy & Users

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

    -- JSONB: tenant-specific configuration that varies widely
    config          JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  config example:
    {
        "branding": {
            "logo_url": "https://...",
            "primary_color": "#1a73e8",
            "player_skin": "dark"
        },
        "features": {
            "recommendations_enabled": true,
            "ssai_enabled": false,
            "downloads_enabled": true,
            "max_upload_size_gb": 50
        },
        "integrations": {
            "stripe_account_id": "acct_xxx",
            "cdn_providers": ["cloudfront", "fastly"],
            "drm_provider": "pallycon",
            "analytics_webhook": "https://..."
        },
        "default_encoding_profiles": ["h264-ladder-v2", "hevc-ladder-v1"]
    }
    */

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
    status          VARCHAR(20) NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'suspended', 'deleted', 'pending_verification')),
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    last_login_at   TIMESTAMPTZ,

    -- JSONB: user preferences and profile data that varies by tenant
    profile         JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  profile example:
    {
        "avatar_url": "https://...",
        "date_of_birth": "1990-05-15",
        "country_code": "US",
        "locale": "en-US",
        "timezone": "America/New_York",
        "parental_controls": {
            "enabled": true,
            "max_rating": "PG-13",
            "pin_hash": "..."
        },
        "playback_preferences": {
            "autoplay_next": true,
            "default_audio_language": "en",
            "default_subtitle_language": null,
            "preferred_quality": "auto",
            "data_saver_mode": false
        },
        "notification_preferences": {
            "email_new_releases": true,
            "push_recommendations": true,
            "push_watchlist_available": true
        },
        "accessibility": {
            "audio_description": false,
            "sdh_subtitles": false,
            "high_contrast": false
        }
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (tenant_id, email);
CREATE INDEX idx_users_status ON users (tenant_id, status);
-- JSONB index for locale-based queries
CREATE INDEX idx_users_country ON users ((profile->>'country_code'));

-- ============================================================
-- USER DEVICES
-- ============================================================
CREATE TABLE user_devices (
    device_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    device_type     VARCHAR(30) NOT NULL
                    CHECK (device_type IN ('web', 'ios', 'android', 'smart_tv',
                           'roku', 'fire_tv', 'chromecast', 'console', 'other')),
    device_name     VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    last_active_at  TIMESTAMPTZ,

    -- JSONB: device-specific capabilities and metadata
    device_info     JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  device_info example:
    {
        "manufacturer": "Samsung",
        "model": "QN65Q80B",
        "os": "Tizen 7.0",
        "app_version": "3.2.1",
        "screen_resolution": "3840x2160",
        "hdr_support": ["hdr10", "hdr10+", "dolby_vision"],
        "audio_support": ["stereo", "5.1", "dolby_atmos"],
        "drm_capabilities": {
            "widevine_level": "L1",
            "playready_level": "SL3000",
            "fairplay": false
        },
        "max_decode_resolution": "2160p",
        "hevc_support": true,
        "av1_support": false,
        "push_token": "fcm:abc...",
        "user_agent": "Mozilla/5.0..."
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_devices_user ON user_devices (user_id);
-- GIN index for querying device capabilities
CREATE INDEX idx_devices_info ON user_devices USING GIN (device_info jsonb_path_ops);
```

### 2. Subscription & Payment Management

```sql
-- ============================================================
-- SUBSCRIPTION PLANS (relational: financial data requires strict typing)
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
    billing_interval    VARCHAR(10) NOT NULL DEFAULT 'month'
                        CHECK (billing_interval IN ('day', 'week', 'month', 'year')),
    trial_days          INTEGER NOT NULL DEFAULT 0,
    max_concurrent_streams INTEGER NOT NULL DEFAULT 1,
    max_devices         INTEGER NOT NULL DEFAULT 5,
    max_stream_quality  VARCHAR(10) NOT NULL DEFAULT 'hd'
                        CHECK (max_stream_quality IN ('sd', 'hd', 'fhd', 'uhd')),
    download_enabled    BOOLEAN NOT NULL DEFAULT FALSE,
    ad_supported        BOOLEAN NOT NULL DEFAULT FALSE,
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,

    -- JSONB: plan-specific features that differ between tenants and evolve frequently
    features            JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  features example:
    {
        "offline_download_limit": 25,
        "skip_intro_enabled": true,
        "early_access_days": 7,
        "exclusive_content_access": true,
        "4k_dolby_vision": true,
        "dolby_atmos_audio": true,
        "ad_free": true,
        "family_sharing_slots": 5,
        "custom_profiles": 6,
        "simultaneous_downloads": 4
    }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, slug)
);

-- ============================================================
-- USER SUBSCRIPTIONS (relational: financial state machine)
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

    -- JSONB: provider-specific metadata that varies per payment processor
    provider_metadata       JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  provider_metadata example (Stripe):
    {
        "stripe_customer_id": "cus_xxx",
        "stripe_subscription_id": "sub_xxx",
        "default_payment_method": "pm_xxx",
        "latest_invoice_id": "in_xxx",
        "discount": {
            "coupon_id": "SUMMER2026",
            "percent_off": 20,
            "valid_until": "2026-09-01"
        }
    }
    */

    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_subscriptions_user ON user_subscriptions (user_id, status);
CREATE INDEX idx_subscriptions_expiry ON user_subscriptions (current_period_end)
    WHERE status IN ('active', 'trialing');

-- ============================================================
-- PAYMENTS (relational: financial records, fully normalized)
-- ============================================================
CREATE TABLE payments (
    payment_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL REFERENCES users(user_id),
    subscription_id     UUID REFERENCES user_subscriptions(subscription_id),
    amount_cents        INTEGER NOT NULL,
    currency            CHAR(3) NOT NULL DEFAULT 'USD',
    payment_method      VARCHAR(30),
    payment_provider    VARCHAR(30) NOT NULL,
    external_payment_id VARCHAR(255),
    status              VARCHAR(20) NOT NULL
                        CHECK (status IN ('pending', 'completed', 'failed', 'refunded', 'disputed')),
    paid_at             TIMESTAMPTZ,

    -- JSONB: provider-specific response data
    provider_response   JSONB,
    /*  provider_response example:
    {
        "stripe_charge_id": "ch_xxx",
        "receipt_url": "https://...",
        "card_last_four": "4242",
        "card_brand": "visa",
        "risk_score": 12,
        "failure_code": null
    }
    */

    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_user ON payments (user_id);
CREATE INDEX idx_payments_subscription ON payments (subscription_id);
```

### 3. Content Catalog (Where JSONB Shines)

```sql
-- ============================================================
-- GENRES
-- ============================================================
CREATE TABLE genres (
    genre_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(tenant_id),
    name        VARCHAR(100) NOT NULL,
    slug        VARCHAR(100) NOT NULL,
    parent_id   UUID REFERENCES genres(genre_id),
    sort_order  INTEGER DEFAULT 0,
    UNIQUE (tenant_id, slug)
);

-- ============================================================
-- CONTENT ITEMS
-- Core relational columns for querying + JSONB for type-specific metadata
-- ============================================================
CREATE TABLE content_items (
    content_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    content_type    VARCHAR(20) NOT NULL
                    CHECK (content_type IN ('movie', 'series', 'season', 'episode',
                           'live_event', 'short', 'documentary', 'podcast',
                           'music_video', 'interactive', 'special')),
    parent_id       UUID REFERENCES content_items(content_id),
    title           VARCHAR(500) NOT NULL,
    slug            VARCHAR(500) NOT NULL,
    release_date    DATE,
    duration_seconds INTEGER,
    maturity_rating VARCHAR(10),
    language        VARCHAR(10),
    status          VARCHAR(20) NOT NULL DEFAULT 'draft'
                    CHECK (status IN ('draft', 'published', 'archived', 'scheduled')),
    publish_at      TIMESTAMPTZ,
    average_rating  NUMERIC(3,2),
    rating_count    INTEGER DEFAULT 0,
    view_count      BIGINT DEFAULT 0,
    is_featured     BOOLEAN DEFAULT FALSE,
    search_vector   TSVECTOR,              -- precomputed full-text search vector

    -- JSONB: the heart of the hybrid model
    -- Content-type-specific metadata that varies radically by type
    metadata        JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
    MOVIE metadata example:
    {
        "original_title": "Inception",
        "tagline": "Your mind is the scene of the crime",
        "synopsis": {
            "short": "A thief who steals corporate secrets...",
            "long": "Dom Cobb is a skilled thief..."
        },
        "production": {
            "studio": "Warner Bros.",
            "budget_usd": 160000000,
            "box_office_usd": 836800000,
            "country_of_origin": "US"
        },
        "technical": {
            "aspect_ratio": "2.39:1",
            "color": "color",
            "sound_mix": ["Dolby Digital", "SDDS", "Dolby Atmos"],
            "hdr_formats": ["dolby_vision", "hdr10"],
            "filming_locations": ["Paris", "Tokyo", "Los Angeles"]
        },
        "certifications": {
            "US": "PG-13",
            "UK": "12A",
            "DE": "12",
            "AU": "M"
        },
        "external_ids": {
            "imdb_id": "tt1375666",
            "tmdb_id": 27205,
            "eidr": "10.5240/7F3A-FE19-7F3A"
        },
        "awards": [
            {"name": "Academy Award", "category": "Best Cinematography", "year": 2011, "won": true}
        ]
    }

    LIVE_EVENT metadata example:
    {
        "event_type": "sports",
        "sport": "football",
        "league": "NFL",
        "season": "2026-2027",
        "week": 12,
        "home_team": {"id": "team:nyg", "name": "New York Giants"},
        "away_team": {"id": "team:dal", "name": "Dallas Cowboys"},
        "venue": {
            "name": "MetLife Stadium",
            "city": "East Rutherford",
            "state": "NJ",
            "capacity": 82500
        },
        "scheduled_start": "2026-11-23T13:00:00-05:00",
        "scheduled_end": "2026-11-23T16:30:00-05:00",
        "broadcast_info": {
            "network": "FOX",
            "commentators": ["Joe Buck", "Troy Aikman"]
        },
        "live_stats_feed": "https://api.nfl.com/...",
        "dvr_enabled": true,
        "catch_up_available": true
    }

    PODCAST metadata example:
    {
        "podcast_name": "Tech Today",
        "episode_number": 142,
        "season_number": 5,
        "explicit": false,
        "rss_feed_url": "https://...",
        "show_notes": "In this episode...",
        "chapters": [
            {"title": "Introduction", "start_seconds": 0},
            {"title": "Main Topic", "start_seconds": 120},
            {"title": "Q&A", "start_seconds": 2400}
        ],
        "transcript_url": "https://...",
        "guests": [
            {"name": "Dr. Smith", "title": "AI Researcher", "url": "https://..."}
        ]
    }

    INTERACTIVE metadata example:
    {
        "interactive_type": "branching_narrative",
        "decision_points": [
            {
                "timestamp_seconds": 300,
                "prompt": "What does Stefan do?",
                "choices": [
                    {"label": "Accept the offer", "target_segment": "seg-accept"},
                    {"label": "Refuse", "target_segment": "seg-refuse"}
                ],
                "timeout_seconds": 10,
                "default_choice": 0
            }
        ],
        "segments": {
            "seg-accept": {"asset_id": "...", "duration": 180, "next": ["dp-2"]},
            "seg-refuse": {"asset_id": "...", "duration": 240, "next": ["dp-3"]}
        },
        "total_paths": 5,
        "avg_duration_minutes": 90,
        "max_duration_minutes": 150
    }
    */

    -- JSONB: images, localized data
    images          JSONB NOT NULL DEFAULT '[]'::jsonb,
    /*  images example:
    [
        {"type": "poster", "url": "https://...", "width": 680, "height": 1000, "locale": "en"},
        {"type": "backdrop", "url": "https://...", "width": 1920, "height": 1080, "locale": "en"},
        {"type": "logo", "url": "https://...", "width": 400, "height": 150, "locale": "en"},
        {"type": "poster", "url": "https://...", "width": 680, "height": 1000, "locale": "ja"}
    ]
    */

    -- JSONB: credits (denormalized for fast display; canonical data in people/credits tables)
    credits         JSONB NOT NULL DEFAULT '[]'::jsonb,
    /*  credits example:
    [
        {"person_id": "...", "name": "Christopher Nolan", "role": "director", "photo_url": "..."},
        {"person_id": "...", "name": "Leonardo DiCaprio", "role": "actor", "character": "Cobb", "billing": 1}
    ]
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, slug)
);

-- Standard relational indexes
CREATE INDEX idx_content_tenant_type ON content_items (tenant_id, content_type, status);
CREATE INDEX idx_content_parent ON content_items (parent_id);
CREATE INDEX idx_content_release ON content_items (release_date DESC NULLS LAST);
CREATE INDEX idx_content_featured ON content_items (tenant_id, is_featured)
    WHERE is_featured = TRUE;

-- JSONB-specific indexes
CREATE INDEX idx_content_metadata ON content_items USING GIN (metadata jsonb_path_ops);
CREATE INDEX idx_content_imdb ON content_items ((metadata->'external_ids'->>'imdb_id'))
    WHERE metadata->'external_ids'->>'imdb_id' IS NOT NULL;
CREATE INDEX idx_content_certifications ON content_items USING GIN ((metadata->'certifications'));

-- Full-text search
CREATE INDEX idx_content_search ON content_items USING GIN (search_vector);

-- Trigger to maintain search vector
CREATE OR REPLACE FUNCTION update_content_search_vector() RETURNS trigger AS $$
BEGIN
    NEW.search_vector := to_tsvector('english',
        COALESCE(NEW.title, '') || ' ' ||
        COALESCE(NEW.metadata->>'original_title', '') || ' ' ||
        COALESCE(NEW.metadata->'synopsis'->>'short', '') || ' ' ||
        COALESCE(NEW.metadata->'synopsis'->>'long', '')
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_content_search_vector
    BEFORE INSERT OR UPDATE OF title, metadata ON content_items
    FOR EACH ROW EXECUTE FUNCTION update_content_search_vector();

-- ============================================================
-- CONTENT-GENRE JUNCTION (relational for fast filtering)
-- ============================================================
CREATE TABLE content_genres (
    content_id  UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    genre_id    UUID NOT NULL REFERENCES genres(genre_id) ON DELETE CASCADE,
    is_primary  BOOLEAN DEFAULT FALSE,
    PRIMARY KEY (content_id, genre_id)
);

-- ============================================================
-- PEOPLE (relational: canonical source for cast/crew)
-- ============================================================
CREATE TABLE people (
    person_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(255) NOT NULL,
    slug        VARCHAR(255) NOT NULL UNIQUE,
    bio         TEXT,
    photo_url   TEXT,
    birth_date  DATE,

    -- JSONB: external IDs, social links, additional bio
    metadata    JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  metadata example:
    {
        "imdb_id": "nm0634240",
        "tmdb_id": 525,
        "birth_place": "London, England",
        "known_for": ["Inception", "The Dark Knight", "Interstellar"],
        "social": {
            "twitter": "@nolan",
            "instagram": null
        }
    }
    */

    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- CONTENT CREDITS (relational: the join table)
-- ============================================================
CREATE TABLE content_credits (
    content_id  UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    person_id   UUID NOT NULL REFERENCES people(person_id) ON DELETE CASCADE,
    role        VARCHAR(30) NOT NULL,
    character_name VARCHAR(255),
    billing_order  INTEGER DEFAULT 0,
    PRIMARY KEY (content_id, person_id, role)
);

CREATE INDEX idx_credits_person ON content_credits (person_id);
```

### 4. Media Assets & Transcoding

```sql
-- ============================================================
-- MEDIA ASSETS
-- ============================================================
CREATE TABLE media_assets (
    asset_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    asset_type      VARCHAR(20) NOT NULL
                    CHECK (asset_type IN ('source', 'rendition', 'preview', 'trailer', 'thumbnail')),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'processing', 'ready', 'error', 'deleted')),
    storage_url     TEXT NOT NULL,
    file_size_bytes BIGINT,
    duration_seconds NUMERIC(10,3),

    -- JSONB: codec-specific technical metadata
    technical_info  JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  technical_info example:
    {
        "video": {
            "codec": "hevc",
            "profile": "main10",
            "level": "5.1",
            "width": 3840,
            "height": 2160,
            "bitrate_kbps": 15000,
            "max_bitrate_kbps": 20000,
            "framerate": 23.976,
            "color_space": "bt2020",
            "hdr_format": "dolby_vision",
            "hdr_metadata": {
                "max_cll": 1000,
                "max_fall": 400
            }
        },
        "audio": [
            {"codec": "eac3", "channels": 6, "bitrate_kbps": 640, "language": "en", "label": "English 5.1"},
            {"codec": "aac", "channels": 2, "bitrate_kbps": 128, "language": "en", "label": "English Stereo"},
            {"codec": "eac3", "channels": 8, "bitrate_kbps": 768, "language": "en", "label": "Atmos"}
        ],
        "container": "fmp4",
        "segment_duration_seconds": 6.0,
        "encryption": {
            "scheme": "cenc",
            "key_id": "abc123...",
            "iv": "..."
        },
        "checksum_sha256": "e3b0c44298fc..."
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assets_content ON media_assets (content_id, asset_type, status);

-- ============================================================
-- TRANSCODE JOBS
-- ============================================================
CREATE TABLE transcode_jobs (
    job_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    source_asset_id UUID NOT NULL REFERENCES media_assets(asset_id),
    output_asset_id UUID REFERENCES media_assets(asset_id),
    status          VARCHAR(20) NOT NULL DEFAULT 'queued'
                    CHECK (status IN ('queued', 'running', 'completed', 'failed', 'cancelled')),
    priority        INTEGER NOT NULL DEFAULT 5,
    progress_pct    NUMERIC(5,2) DEFAULT 0,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    error_message   TEXT,
    actual_cost_cents INTEGER,

    -- JSONB: encoding parameters (vary by profile, per-title optimization)
    encoding_params JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  encoding_params example:
    {
        "profile_name": "h264-1080p-high",
        "target_codec": "h264",
        "target_width": 1920,
        "target_height": 1080,
        "target_bitrate_kbps": 5000,
        "max_bitrate_kbps": 7000,
        "min_bitrate_kbps": 3000,
        "framerate": "source",
        "gop_seconds": 2.0,
        "b_frames": 3,
        "ref_frames": 4,
        "preset": "slow",
        "tune": "film",
        "per_title_optimization": {
            "enabled": true,
            "complexity_score": 0.72,
            "optimized_bitrate_kbps": 4200,
            "savings_pct": 16.0
        },
        "audio_passthrough": true,
        "subtitle_burn_in": false,
        "hardware_acceleration": "nvidia_nvenc"
    }
    */

    -- JSONB: worker metadata and processing details
    worker_info     JSONB,
    /*  worker_info example:
    {
        "worker_id": "gpu-worker-us-east-1a-03",
        "instance_type": "g5.xlarge",
        "gpu_model": "NVIDIA A10G",
        "region": "us-east-1",
        "processing_fps": 142.5,
        "peak_gpu_utilization_pct": 94,
        "peak_memory_mb": 12800
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transcode_status ON transcode_jobs (status, priority DESC)
    WHERE status IN ('queued', 'running');

-- ============================================================
-- STREAMING MANIFESTS
-- ============================================================
CREATE TABLE streaming_manifests (
    manifest_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    format          VARCHAR(10) NOT NULL CHECK (format IN ('hls', 'dash', 'cmaf')),
    url             TEXT NOT NULL,
    is_drm_protected BOOLEAN NOT NULL DEFAULT FALSE,

    -- JSONB: manifest-specific configuration
    config          JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  config example:
    {
        "drm": {
            "widevine_pssh": "...",
            "fairplay_key_uri": "skd://...",
            "playready_header": "...",
            "key_id": "abc123"
        },
        "renditions": [
            {"width": 3840, "height": 2160, "bitrate_kbps": 15000, "codec": "hevc"},
            {"width": 1920, "height": 1080, "bitrate_kbps": 5000, "codec": "h264"},
            {"width": 1280, "height": 720, "bitrate_kbps": 3000, "codec": "h264"},
            {"width": 854, "height": 480, "bitrate_kbps": 1500, "codec": "h264"}
        ],
        "subtitles": [
            {"language": "en", "url": "https://...", "format": "webvtt", "sdh": false},
            {"language": "es", "url": "https://...", "format": "webvtt", "sdh": false}
        ],
        "low_latency": false,
        "segment_duration": 6
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_manifests_content ON streaming_manifests (content_id, format);
```

### 5. Entitlements & Rights Management

```sql
-- ============================================================
-- ENTITLEMENTS (relational: critical access control path)
-- ============================================================
CREATE TABLE entitlements (
    entitlement_id  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(user_id),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    entitlement_type VARCHAR(20) NOT NULL
                    CHECK (entitlement_type IN ('subscription', 'purchase', 'rental',
                           'free', 'promotional', 'gift')),
    source_id       UUID,
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ,
    max_views       INTEGER,
    views_used      INTEGER DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_entitlements_lookup ON entitlements (user_id, content_id, is_active);
CREATE INDEX idx_entitlements_expiry ON entitlements (expires_at) WHERE is_active = TRUE;

-- ============================================================
-- CONTENT AVAILABILITY (relational: territorial rights queries)
-- ============================================================
CREATE TABLE content_availability (
    availability_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    territory       CHAR(2) NOT NULL,
    plan_tier       VARCHAR(20),
    available_from  TIMESTAMPTZ NOT NULL,
    available_until TIMESTAMPTZ,
    monetization_model VARCHAR(10)
                    CHECK (monetization_model IN ('svod', 'avod', 'tvod', 'free')),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_availability_lookup ON content_availability
    (content_id, territory, is_active, available_from, available_until);

-- ============================================================
-- BLACKOUT RULES (relational + JSONB for variable geographic detail)
-- ============================================================
CREATE TABLE blackout_rules (
    blackout_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    territory       CHAR(2) NOT NULL,
    blackout_start  TIMESTAMPTZ NOT NULL,
    blackout_end    TIMESTAMPTZ NOT NULL,
    reason          VARCHAR(100),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,

    -- JSONB: granular geographic restrictions that vary by use case
    geographic_detail JSONB,
    /*  geographic_detail example:
    {
        "type": "zip_code_list",
        "zip_codes": ["07073", "07074", "10001", "10002"],
        "dma_codes": [501],
        "radius": null
    }
    -- or
    {
        "type": "radius",
        "center_lat": 40.8128,
        "center_lon": -74.0742,
        "radius_miles": 75,
        "zip_codes": null
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_blackout_active ON blackout_rules
    (content_id, territory, blackout_start, blackout_end) WHERE is_active = TRUE;

-- ============================================================
-- CONTENT LICENSES (relational core + JSONB for contract terms)
-- ============================================================
CREATE TABLE content_licenses (
    license_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    licensor_name   VARCHAR(255) NOT NULL,
    license_type    VARCHAR(30) NOT NULL,
    territories     CHAR(2)[] NOT NULL,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    license_fee_cents BIGINT,
    currency        CHAR(3) DEFAULT 'USD',

    -- JSONB: detailed contract terms that vary per deal
    terms           JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  terms example:
    {
        "rights_granted": ["svod", "avod", "download"],
        "exclusivity": "exclusive",
        "holdback_windows": [
            {"type": "theatrical", "days_after_release": 90},
            {"type": "physical_media", "days_after_release": 120}
        ],
        "minimum_guarantee": true,
        "revenue_share_pct": 25,
        "marketing_commitments": {
            "home_page_placement_days": 7,
            "social_media_posts": 3
        },
        "auto_renew": true,
        "renewal_terms": {
            "notice_days": 60,
            "fee_increase_cap_pct": 5
        },
        "contract_ref": "LIC-2026-0042",
        "amendments": [
            {"date": "2026-03-15", "description": "Added TVOD rights", "ref": "AMD-001"}
        ]
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_licenses_content ON content_licenses (content_id);
CREATE INDEX idx_licenses_dates ON content_licenses (start_date, end_date);
```

### 6. Advertising

```sql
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
    status          VARCHAR(20) NOT NULL DEFAULT 'draft'
                    CHECK (status IN ('draft', 'active', 'paused', 'completed', 'cancelled')),

    -- JSONB: targeting rules are inherently flexible and evolving
    targeting       JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  targeting example:
    {
        "audience": {
            "age_ranges": ["18-24", "25-34"],
            "genders": ["all"],
            "territories": ["US", "CA", "GB"],
            "languages": ["en"],
            "subscription_tiers": ["basic", "free"],
            "exclude_premium": true
        },
        "content": {
            "genres": ["action", "sci-fi"],
            "maturity_ratings": ["PG", "PG-13"],
            "exclude_content_ids": [],
            "live_events_only": false
        },
        "device": {
            "types": ["smart_tv", "web"],
            "min_screen_width": 1280
        },
        "scheduling": {
            "dayparts": ["primetime"],
            "days_of_week": ["fri", "sat", "sun"],
            "timezone": "America/New_York"
        },
        "frequency_cap": {
            "max_impressions_per_user": 3,
            "per_period": "day"
        },
        "brand_safety": {
            "blocked_categories": ["violence", "adult"],
            "verified_only": true
        }
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_campaigns_status ON ad_campaigns (tenant_id, status);
CREATE INDEX idx_campaigns_targeting ON ad_campaigns USING GIN (targeting jsonb_path_ops);

-- ============================================================
-- AD CREATIVES
-- ============================================================
CREATE TABLE ad_creatives (
    creative_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id     UUID NOT NULL REFERENCES ad_campaigns(campaign_id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    creative_type   VARCHAR(20) NOT NULL
                    CHECK (creative_type IN ('preroll', 'midroll', 'postroll',
                           'overlay', 'companion')),
    media_url       TEXT NOT NULL,
    duration_seconds INTEGER,
    click_through_url TEXT,
    vast_tag_url    TEXT,

    -- JSONB: creative-specific metadata (companion dimensions, interactive features, etc.)
    creative_metadata JSONB NOT NULL DEFAULT '{}'::jsonb,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- AD BREAK POINTS
-- ============================================================
CREATE TABLE ad_break_points (
    break_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    position_seconds NUMERIC(10,3) NOT NULL,
    break_type      VARCHAR(20) NOT NULL
                    CHECK (break_type IN ('preroll', 'midroll', 'postroll')),
    max_duration_seconds INTEGER DEFAULT 30,
    max_ads         INTEGER DEFAULT 3,
    scte35_cue      TEXT,

    -- JSONB: SCTE-35 parsed payload and ad break configuration
    break_config    JSONB,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ad_breaks_content ON ad_break_points (content_id);
```

### 7. Analytics & Viewing Data

```sql
-- ============================================================
-- PLAYBACK EVENTS (TimescaleDB hypertable for time-series optimization)
-- ============================================================
CREATE TABLE playback_events (
    event_id        UUID NOT NULL DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL,
    content_id      UUID NOT NULL,
    session_id      UUID,
    device_type     VARCHAR(30),
    event_type      VARCHAR(30) NOT NULL
                    CHECK (event_type IN ('play', 'pause', 'resume', 'seek',
                           'buffer_start', 'buffer_end', 'quality_change',
                           'error', 'complete', 'heartbeat')),
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- JSONB: event-specific payload varies by event_type
    payload         JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
    heartbeat payload:
    {
        "position_seconds": 1234,
        "bitrate_kbps": 5200,
        "resolution": "1920x1080",
        "buffer_health_seconds": 12.5,
        "cdn_provider": "cloudfront",
        "cdn_edge": "IAD",
        "dropped_frames": 0
    }

    buffer_start payload:
    {
        "position_seconds": 2100,
        "current_bitrate_kbps": 5200,
        "buffer_health_seconds": 0.0,
        "last_segment_latency_ms": 450
    }

    quality_change payload:
    {
        "previous_bitrate_kbps": 5200,
        "new_bitrate_kbps": 3000,
        "previous_resolution": "1920x1080",
        "new_resolution": "1280x720",
        "reason": "bandwidth_drop",
        "estimated_bandwidth_kbps": 3500
    }

    error payload:
    {
        "error_code": "MEDIA_ERR_DECODE",
        "error_message": "Failed to decode segment 142",
        "segment_url": "https://...",
        "player_state": "playing",
        "retry_count": 2
    }
    */

    PRIMARY KEY (event_id, recorded_at)
);

-- Convert to TimescaleDB hypertable
SELECT create_hypertable('playback_events', 'recorded_at',
    chunk_time_interval => INTERVAL '1 day');

-- Compression policy (compress chunks older than 7 days)
ALTER TABLE playback_events SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'content_id, user_id',
    timescaledb.compress_orderby = 'recorded_at DESC'
);

SELECT add_compression_policy('playback_events', INTERVAL '7 days');

-- Retention policy (drop chunks older than 2 years)
SELECT add_retention_policy('playback_events', INTERVAL '2 years');

-- Continuous aggregate for hourly QoE
CREATE MATERIALIZED VIEW qoe_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', recorded_at) AS hour,
    content_id,
    device_type,
    event_type,
    count(*) AS event_count,
    avg((payload->>'bitrate_kbps')::int) FILTER (WHERE event_type = 'heartbeat') AS avg_bitrate,
    avg((payload->>'buffer_health_seconds')::float) FILTER (WHERE event_type = 'heartbeat') AS avg_buffer_health
FROM playback_events
GROUP BY hour, content_id, device_type, event_type
WITH NO DATA;

SELECT add_continuous_aggregate_policy('qoe_hourly',
    start_offset => INTERVAL '3 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');

-- ============================================================
-- WATCH HISTORY (relational: query-heavy for recommendations)
-- ============================================================
CREATE TABLE watch_history (
    user_id         UUID NOT NULL,
    content_id      UUID NOT NULL,
    last_watched_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    total_watch_seconds INTEGER DEFAULT 0,
    max_progress_pct NUMERIC(5,2) DEFAULT 0,
    completed       BOOLEAN DEFAULT FALSE,
    resume_position_seconds INTEGER DEFAULT 0,
    watch_count     INTEGER DEFAULT 1,
    PRIMARY KEY (user_id, content_id)
);

CREATE INDEX idx_watch_recent ON watch_history (user_id, last_watched_at DESC);

-- ============================================================
-- AD IMPRESSIONS
-- ============================================================
CREATE TABLE ad_impressions (
    impression_id   UUID NOT NULL DEFAULT gen_random_uuid(),
    creative_id     UUID NOT NULL,
    campaign_id     UUID NOT NULL,
    user_id         UUID,
    content_id      UUID,
    session_id      UUID,
    event_type      VARCHAR(20) NOT NULL,
    device_type     VARCHAR(30),
    country_code    CHAR(2),
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- JSONB: impression-specific data
    impression_data JSONB,

    PRIMARY KEY (impression_id, recorded_at)
);

-- Also a TimescaleDB hypertable
SELECT create_hypertable('ad_impressions', 'recorded_at',
    chunk_time_interval => INTERVAL '1 day');

SELECT add_compression_policy('ad_impressions', INTERVAL '7 days');
SELECT add_retention_policy('ad_impressions', INTERVAL '1 year');
```

### 8. Recommendation & Discovery

```sql
-- ============================================================
-- USER RATINGS
-- ============================================================
CREATE TABLE user_ratings (
    user_id     UUID NOT NULL REFERENCES users(user_id),
    content_id  UUID NOT NULL REFERENCES content_items(content_id),
    rating      NUMERIC(2,1) NOT NULL CHECK (rating >= 0.5 AND rating <= 5.0),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, content_id)
);

-- ============================================================
-- USER WATCHLIST
-- ============================================================
CREATE TABLE user_watchlist (
    user_id     UUID NOT NULL REFERENCES users(user_id),
    content_id  UUID NOT NULL REFERENCES content_items(content_id),
    added_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, content_id)
);

-- ============================================================
-- RECOMMENDATION MODELS
-- ============================================================
CREATE TABLE recommendation_models (
    model_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(100) NOT NULL,
    model_type      VARCHAR(30) NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    artifact_url    TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'training',
    trained_at      TIMESTAMPTZ,

    -- JSONB: model hyperparameters and accuracy metrics
    config          JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
    {
        "hyperparameters": {
            "embedding_dim": 128,
            "learning_rate": 0.001,
            "epochs": 50,
            "regularization": 0.01
        },
        "metrics": {
            "auc": 0.89,
            "ndcg_at_10": 0.72,
            "map": 0.68,
            "coverage": 0.85,
            "training_samples": 15000000,
            "training_time_minutes": 42
        },
        "feature_importance": {
            "watch_completion": 0.35,
            "genre_match": 0.22,
            "recency": 0.18,
            "popularity": 0.15,
            "rating": 0.10
        }
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- CONTENT EMBEDDINGS (using pgvector)
-- ============================================================
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE content_embeddings (
    content_id      UUID PRIMARY KEY REFERENCES content_items(content_id),
    model_id        UUID REFERENCES recommendation_models(model_id),
    embedding       vector(256),           -- 256-dimensional content embedding
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_content_embedding ON content_embeddings
    USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);

-- ============================================================
-- CURATED COLLECTIONS
-- ============================================================
CREATE TABLE collections (
    collection_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    title           VARCHAR(255) NOT NULL,
    slug            VARCHAR(255) NOT NULL,
    collection_type VARCHAR(20) NOT NULL,
    is_active       BOOLEAN DEFAULT TRUE,
    sort_order      INTEGER DEFAULT 0,

    -- JSONB: collection-specific rules and configuration
    config          JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*
    {
        "algorithm": "collaborative_filtering",
        "model_id": "...",
        "refresh_interval_minutes": 60,
        "max_items": 40,
        "filters": {
            "min_rating": 3.5,
            "exclude_watched": true,
            "content_types": ["movie", "series"]
        },
        "personalization": {
            "enabled": true,
            "fallback": "trending"
        }
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, slug)
);

CREATE TABLE collection_items (
    collection_id   UUID NOT NULL REFERENCES collections(collection_id) ON DELETE CASCADE,
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    sort_order      INTEGER DEFAULT 0,
    added_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (collection_id, content_id)
);
```

### 9. A/B Testing & Experiments

```sql
-- ============================================================
-- EXPERIMENTS (relational core + JSONB config)
-- ============================================================
CREATE TABLE experiments (
    experiment_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(255) NOT NULL,
    experiment_type VARCHAR(30) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    traffic_pct     NUMERIC(5,2) NOT NULL DEFAULT 100.0,
    start_date      TIMESTAMPTZ,
    end_date        TIMESTAMPTZ,

    -- JSONB: experiment setup and results
    config          JSONB NOT NULL DEFAULT '{}'::jsonb,
    results         JSONB,
    /*  results example (populated after experiment completes):
    {
        "variants": {
            "control": {
                "users": 50000,
                "engagement_rate": 0.72,
                "avg_watch_minutes": 42.5,
                "conversion_rate": 0.03
            },
            "variant_a": {
                "users": 50000,
                "engagement_rate": 0.78,
                "avg_watch_minutes": 47.2,
                "conversion_rate": 0.04
            }
        },
        "statistical_significance": 0.97,
        "winner": "variant_a",
        "lift_pct": 8.3,
        "recommendation": "Roll out variant_a to all users"
    }
    */

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE experiment_variants (
    variant_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(experiment_id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    is_control      BOOLEAN DEFAULT FALSE,
    traffic_weight  NUMERIC(5,2) NOT NULL DEFAULT 50.0,
    config          JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE experiment_assignments (
    user_id         UUID NOT NULL REFERENCES users(user_id),
    experiment_id   UUID NOT NULL REFERENCES experiments(experiment_id),
    variant_id      UUID NOT NULL REFERENCES experiment_variants(variant_id),
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, experiment_id)
);
```

---

## Query Examples Demonstrating the Hybrid Approach

### 1. Content Catalog Query with Metadata Filtering

```sql
-- Find all HDR Dolby Vision movies in the action genre available in Germany
SELECT
    c.content_id,
    c.title,
    c.release_date,
    c.duration_seconds,
    c.average_rating,
    c.metadata->'technical'->>'aspect_ratio' AS aspect_ratio,
    c.metadata->'certifications'->>'DE' AS german_rating,
    c.images
FROM content_items c
JOIN content_genres cg ON c.content_id = cg.content_id
JOIN genres g ON cg.genre_id = g.genre_id
JOIN content_availability ca ON c.content_id = ca.content_id
WHERE c.tenant_id = $1
  AND c.content_type = 'movie'
  AND c.status = 'published'
  AND g.slug = 'action'
  AND ca.territory = 'DE'
  AND ca.is_active = TRUE
  AND ca.available_from <= now()
  AND (ca.available_until IS NULL OR ca.available_until > now())
  AND EXISTS (
      SELECT 1 FROM media_assets ma
      WHERE ma.content_id = c.content_id
        AND ma.status = 'ready'
        AND ma.technical_info @> '{"video": {"hdr_format": "dolby_vision"}}'
  )
ORDER BY c.average_rating DESC NULLS LAST
LIMIT 50;
```

### 2. Device-Capability Aware Entitlement Check

```sql
-- Determine max playback quality based on device DRM level and subscription tier
SELECT
    us.max_stream_quality AS plan_max_quality,
    sp.features->>'4k_dolby_vision' AS dolby_vision_allowed,
    ud.device_info->'drm_capabilities'->>'widevine_level' AS widevine_level,
    ud.device_info->>'max_decode_resolution' AS device_max_resolution,
    CASE
        WHEN ud.device_info->'drm_capabilities'->>'widevine_level' = 'L1'
             AND sp.max_stream_quality = 'uhd' THEN 'uhd'
        WHEN ud.device_info->'drm_capabilities'->>'widevine_level' = 'L1' THEN 'fhd'
        ELSE 'sd'
    END AS effective_quality
FROM user_subscriptions us
JOIN subscription_plans sp ON us.plan_id = sp.plan_id
JOIN user_devices ud ON ud.user_id = us.user_id AND ud.device_id = $2
WHERE us.user_id = $1
  AND us.status = 'active'
  AND us.current_period_end > now();
```

---

## Pros and Cons

### Pros

1. **Single database engine.** PostgreSQL handles relational integrity, document storage, full-text search (tsvector), time-series data (TimescaleDB), and vector similarity (pgvector) in one deployable unit. This dramatically reduces operational complexity compared to running PostgreSQL + MongoDB + Elasticsearch + InfluxDB + a vector database.

2. **Schema evolution without migrations for flexible data.** Adding a new content metadata field (e.g., spatial audio format) requires no ALTER TABLE. Just start writing it into the JSONB column. This is invaluable in a fast-moving media technology landscape where new HDR formats, audio codecs, and interactive features emerge regularly.

3. **JSONB indexing is production-grade.** GIN indexes with jsonb_path_ops support fast containment queries (`@>`) and path-based lookups. The content catalog can be filtered by deeply nested metadata fields (HDR format, certification by country, external IDs) without sacrificing query performance.

4. **Referential integrity where it matters.** Subscriptions, payments, entitlements, and content licenses remain fully relational with foreign keys. The JSONB columns are used for "leaf" data that does not participate in joins or foreign key relationships.

5. **Natural representation of heterogeneous content.** A movie, a live sports event, a podcast, and an interactive branching narrative all share core relational columns (title, slug, release_date, status) but carry completely different metadata. JSONB absorbs this without sparse columns or unwieldy type-specific join tables.

6. **TimescaleDB integration.** Playback events get time-series superpowers (automatic chunking, compression, continuous aggregates, retention policies) while remaining queryable with standard SQL and joinable with relational tables.

7. **Gradual adoption.** Teams can start with more relational columns and migrate fields into JSONB as they discover which attributes are truly variable. No big-bang migration required.

### Cons

1. **JSONB lacks schema enforcement.** Nothing prevents invalid data from being written to JSONB columns. A typo in a key name ("bitrateKbps" vs "bitrate_kbps") silently creates a new field. This requires application-level validation (JSON Schema, Zod, Pydantic) that is not enforced by the database.

2. **Partial updates are verbose.** Updating a single nested JSONB field requires `jsonb_set()` or `||` operator syntax, which is less intuitive than `UPDATE table SET column = value`. Deep nesting makes this worse.

3. **Query complexity for JSONB fields.** Filtering and aggregating JSONB data requires casting (`->>'field'::int`) and path operators that are less readable than standard column references. Complex JSONB queries are harder to optimize and debug.

4. **GIN index bloat.** JSONB GIN indexes on large, deeply nested documents can grow substantially. Index maintenance (REINDEX) becomes a periodic concern, especially on content_items where metadata documents can be large.

5. **No cross-document foreign keys.** A person_id referenced inside a JSONB credits array cannot be enforced by a foreign key constraint. Data consistency between the relational `content_credits` table and the denormalized `credits` JSONB on `content_items` requires application-level sync.

6. **Reporting on JSONB is slower.** Analytical queries that aggregate across JSONB fields (e.g., "average budget of all movies by studio") are slower than the same query on properly typed relational columns because the database must parse JSONB at query time.

7. **Team discipline required.** The flexibility of JSONB can lead to an undocumented data swamp if teams do not maintain JSONB field inventories, validation schemas, and naming conventions. Documentation debt accumulates faster with schemaless columns.

---

## Migration and Scaling Considerations

### Initial Deployment (0-100K users)

- Single PostgreSQL 17+ instance with TimescaleDB and pgvector extensions
- PgBouncer for connection pooling
- Redis for entitlement caching and session state
- PostgreSQL full-text search (no separate Elasticsearch yet)
- JSONB validation in the application layer (JSON Schema or equivalent)

### Growth Phase (100K-1M users)

- Add 2-3 read replicas for catalog and analytics queries
- Introduce Elasticsearch for advanced catalog search (facets, fuzzy, autocomplete)
- TimescaleDB continuous aggregates for QoE dashboards
- Enable TimescaleDB compression on playback_events chunks older than 7 days
- Consider CHECK constraints with jsonb_typeof() for critical JSONB fields
- Introduce pg_cron for materialized view refresh and partition maintenance

### Scale Phase (1M-10M+ users)

- Shard by tenant_id using Citus (distributed PostgreSQL)
- Move high-volume analytics to dedicated ClickHouse or TimescaleDB cluster
- Edge-deploy Redis for entitlement caching at CDN PoPs
- Consider promoting frequently queried JSONB fields to proper columns (the "graduate" pattern)
- Kafka as a write buffer for playback events before database ingestion
- Archive old JSONB-heavy content metadata to S3 for rarely accessed content

### The "Graduate" Pattern

As JSONB fields stabilize and become heavily queried, promote them to proper columns:

```sql
-- Step 1: Add the column
ALTER TABLE content_items ADD COLUMN imdb_id VARCHAR(20);

-- Step 2: Backfill from JSONB
UPDATE content_items SET imdb_id = metadata->'external_ids'->>'imdb_id'
WHERE metadata->'external_ids'->>'imdb_id' IS NOT NULL;

-- Step 3: Add index
CREATE INDEX idx_content_imdb_col ON content_items (imdb_id) WHERE imdb_id IS NOT NULL;

-- Step 4: Update application to write to both column and JSONB
-- Step 5: Migrate reads to column
-- Step 6: Eventually remove from JSONB (optional)
```

This pattern lets the schema organically evolve from flexible to structured as the data model matures.

### JSONB Documentation Strategy

Maintain a living document (or JSON Schema definitions) for every JSONB column:

| Table | Column | Schema Definition | Validation |
|-------|--------|-------------------|------------|
| tenants | config | `schemas/tenant-config.json` | Application + DB trigger |
| users | profile | `schemas/user-profile.json` | Application |
| content_items | metadata | `schemas/content-metadata-{type}.json` | Application (per content_type) |
| media_assets | technical_info | `schemas/asset-technical.json` | Application |
| ad_campaigns | targeting | `schemas/ad-targeting.json` | Application |
| subscription_plans | features | `schemas/plan-features.json` | Application |

---

## Technology Recommendations

| Need | Recommendation |
|------|---------------|
| Primary database | PostgreSQL 17+ with JSONB, TimescaleDB, pgvector extensions |
| Connection pooling | PgBouncer (transaction mode) |
| JSONB validation | JSON Schema (ajv, jsonschema) in application layer |
| Time-series | TimescaleDB extension (same PostgreSQL instance) |
| Vector similarity | pgvector extension (same PostgreSQL instance) |
| Caching | Redis 7+ |
| Search (growth phase) | Elasticsearch 8.x / OpenSearch |
| Migrations | Flyway / golang-migrate (for relational columns only) |
| Monitoring | pg_stat_statements + Grafana |
| Backup | WAL-G with PITR |

This hybrid model is the pragmatic choice for a streaming platform backend. It avoids the operational complexity of multiple database technologies during early development while providing escape hatches (TimescaleDB, pgvector, the "graduate" pattern) for scaling specific subsystems. The JSONB columns absorb the inherent metadata heterogeneity of a media catalog without sacrificing relational integrity for financial and access-control data.

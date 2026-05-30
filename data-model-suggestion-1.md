# Data Model Suggestion 1: Normalized Relational Database (PostgreSQL)

> Project: Streaming Platform Backend · Candidate #445 · Generated: 2026-05-25

---

## Overview

This model uses a fully normalized relational schema in PostgreSQL. Every entity has its own table, relationships are expressed through foreign keys and junction tables, and the schema adheres to Third Normal Form (3NF). This approach prioritizes data integrity, referential consistency, and the ability to enforce complex business rules at the database level -- critical for a platform handling subscriptions, entitlements, DRM licensing, territorial rights, and financial transactions.

---

## Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Primary Database | PostgreSQL 17+ | ACID compliance, JSONB escape hatch, mature ecosystem, strong indexing |
| Connection Pooling | PgBouncer | Handle high-concurrency from microservices |
| Caching | Redis | Hot-path caching for entitlement checks, catalog browsing |
| Search | Elasticsearch / OpenSearch | Full-text content catalog search, faceted browsing |
| Migrations | Flyway or golang-migrate | Versioned, repeatable schema migrations |
| Read Replicas | PostgreSQL streaming replication | Offload analytics and catalog queries from write primary |

---

## Complete Schema Definition

### 1. Identity & Access Management

```sql
-- ============================================================
-- TENANTS (multi-tenant support)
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

CREATE INDEX idx_tenants_slug ON tenants (slug);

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
    avatar_url      TEXT,
    locale          VARCHAR(10) DEFAULT 'en-US',
    timezone        VARCHAR(50) DEFAULT 'UTC',
    status          VARCHAR(20) NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'suspended', 'deleted', 'pending_verification')),
    email_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users (tenant_id);
CREATE INDEX idx_users_email ON users (tenant_id, email);
CREATE INDEX idx_users_status ON users (tenant_id, status);

-- ============================================================
-- USER PROFILES (extended attributes)
-- ============================================================
CREATE TABLE user_profiles (
    user_id             UUID PRIMARY KEY REFERENCES users(user_id) ON DELETE CASCADE,
    date_of_birth       DATE,
    country_code        CHAR(2),           -- ISO 3166-1 alpha-2
    preferred_language  VARCHAR(10),       -- BCP 47
    parental_rating     VARCHAR(10),       -- e.g., 'PG-13', 'R', 'TV-MA'
    max_stream_quality  VARCHAR(10) DEFAULT 'auto'
                        CHECK (max_stream_quality IN ('sd', 'hd', 'fhd', 'uhd', 'auto')),
    autoplay_enabled    BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    device_token    VARCHAR(500),          -- push notification token
    user_agent      TEXT,
    last_active_at  TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_user_devices_user ON user_devices (user_id);

-- ============================================================
-- USER SESSIONS (active playback sessions for concurrent limit enforcement)
-- ============================================================
CREATE TABLE user_sessions (
    session_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    device_id       UUID REFERENCES user_devices(device_id),
    ip_address      INET,
    country_code    CHAR(2),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_heartbeat  TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at        TIMESTAMPTZ,
    status          VARCHAR(20) NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'expired', 'terminated'))
);

CREATE INDEX idx_user_sessions_active ON user_sessions (user_id, status)
    WHERE status = 'active';
```

### 2. Subscription & Entitlement Management

```sql
-- ============================================================
-- SUBSCRIPTION PLANS
-- ============================================================
CREATE TABLE subscription_plans (
    plan_id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(tenant_id),
    name                VARCHAR(100) NOT NULL,
    slug                VARCHAR(50) NOT NULL,
    description         TEXT,
    tier                VARCHAR(20) NOT NULL
                        CHECK (tier IN ('free', 'basic', 'standard', 'premium', 'enterprise')),
    price_cents         INTEGER NOT NULL,
    currency            CHAR(3) NOT NULL DEFAULT 'USD',   -- ISO 4217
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
    payment_provider        VARCHAR(30),      -- 'stripe', 'paypal', 'apple_iap', 'google_play'
    external_subscription_id VARCHAR(255),    -- provider's subscription ID
    current_period_start    TIMESTAMPTZ NOT NULL,
    current_period_end      TIMESTAMPTZ NOT NULL,
    trial_end               TIMESTAMPTZ,
    cancelled_at            TIMESTAMPTZ,
    cancel_reason           TEXT,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_user_subscriptions_user ON user_subscriptions (user_id, status);
CREATE INDEX idx_user_subscriptions_expires ON user_subscriptions (current_period_end)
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
    payment_method      VARCHAR(30),
    payment_provider    VARCHAR(30) NOT NULL,
    external_payment_id VARCHAR(255),
    status              VARCHAR(20) NOT NULL
                        CHECK (status IN ('pending', 'completed', 'failed', 'refunded', 'disputed')),
    description         TEXT,
    paid_at             TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_user ON payments (user_id);
CREATE INDEX idx_payments_subscription ON payments (subscription_id);

-- ============================================================
-- ENTITLEMENTS (resolved access rights per user)
-- ============================================================
CREATE TABLE entitlements (
    entitlement_id  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(user_id),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    entitlement_type VARCHAR(20) NOT NULL
                    CHECK (entitlement_type IN ('subscription', 'purchase', 'rental',
                           'free', 'promotional', 'gift')),
    source_id       UUID,                  -- subscription_id or purchase_id
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ,
    max_views       INTEGER,               -- for rental limits
    views_used      INTEGER DEFAULT 0,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_entitlements_user_content ON entitlements (user_id, content_id, is_active);
CREATE INDEX idx_entitlements_expiry ON entitlements (expires_at) WHERE is_active = TRUE;

-- ============================================================
-- PAY-PER-VIEW PURCHASES
-- ============================================================
CREATE TABLE ppv_purchases (
    purchase_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(user_id),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    price_cents     INTEGER NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    purchase_type   VARCHAR(10) NOT NULL CHECK (purchase_type IN ('buy', 'rent')),
    rental_hours    INTEGER,               -- NULL for purchases
    payment_id      UUID REFERENCES payments(payment_id),
    purchased_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ            -- rental expiry
);

CREATE INDEX idx_ppv_user ON ppv_purchases (user_id);
```

### 3. Content Catalog & Metadata

```sql
-- ============================================================
-- GENRES
-- ============================================================
CREATE TABLE genres (
    genre_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(tenant_id),
    name        VARCHAR(100) NOT NULL,
    slug        VARCHAR(100) NOT NULL,
    parent_id   UUID REFERENCES genres(genre_id),  -- hierarchical genres
    sort_order  INTEGER DEFAULT 0,
    UNIQUE (tenant_id, slug)
);

-- ============================================================
-- CONTENT ITEMS (movies, series, episodes, specials)
-- ============================================================
CREATE TABLE content_items (
    content_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    content_type    VARCHAR(20) NOT NULL
                    CHECK (content_type IN ('movie', 'series', 'season', 'episode',
                           'live_event', 'short', 'documentary', 'special')),
    parent_id       UUID REFERENCES content_items(content_id),  -- series->season->episode
    title           VARCHAR(500) NOT NULL,
    original_title  VARCHAR(500),
    slug            VARCHAR(500) NOT NULL,
    description     TEXT,
    short_synopsis  VARCHAR(500),
    long_synopsis   TEXT,
    release_date    DATE,
    year            INTEGER,
    duration_seconds INTEGER,
    season_number   INTEGER,
    episode_number  INTEGER,
    maturity_rating VARCHAR(10),           -- 'G', 'PG', 'PG-13', 'R', 'NC-17', 'TV-MA'
    language        VARCHAR(10),           -- BCP 47 primary language
    country_of_origin CHAR(2),            -- ISO 3166-1 alpha-2
    status          VARCHAR(20) NOT NULL DEFAULT 'draft'
                    CHECK (status IN ('draft', 'published', 'archived', 'scheduled')),
    publish_at      TIMESTAMPTZ,
    unpublish_at    TIMESTAMPTZ,
    is_featured     BOOLEAN DEFAULT FALSE,
    is_original     BOOLEAN DEFAULT FALSE, -- platform original content
    average_rating  NUMERIC(3,2),
    rating_count    INTEGER DEFAULT 0,
    view_count      BIGINT DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, slug)
);

CREATE INDEX idx_content_tenant_type ON content_items (tenant_id, content_type);
CREATE INDEX idx_content_parent ON content_items (parent_id);
CREATE INDEX idx_content_status ON content_items (tenant_id, status, publish_at);
CREATE INDEX idx_content_release ON content_items (release_date DESC);
CREATE INDEX idx_content_featured ON content_items (tenant_id, is_featured)
    WHERE is_featured = TRUE;

-- ============================================================
-- CONTENT-GENRE JUNCTION
-- ============================================================
CREATE TABLE content_genres (
    content_id  UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    genre_id    UUID NOT NULL REFERENCES genres(genre_id) ON DELETE CASCADE,
    is_primary  BOOLEAN DEFAULT FALSE,
    PRIMARY KEY (content_id, genre_id)
);

-- ============================================================
-- PEOPLE (actors, directors, producers, writers)
-- ============================================================
CREATE TABLE people (
    person_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(255) NOT NULL,
    slug        VARCHAR(255) NOT NULL UNIQUE,
    bio         TEXT,
    photo_url   TEXT,
    birth_date  DATE,
    imdb_id     VARCHAR(20),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- CONTENT CREDITS (content <-> people)
-- ============================================================
CREATE TABLE content_credits (
    content_id  UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    person_id   UUID NOT NULL REFERENCES people(person_id) ON DELETE CASCADE,
    role        VARCHAR(30) NOT NULL
                CHECK (role IN ('actor', 'director', 'producer', 'writer',
                       'composer', 'cinematographer', 'editor', 'host', 'narrator')),
    character_name VARCHAR(255),          -- for actors
    billing_order  INTEGER DEFAULT 0,
    PRIMARY KEY (content_id, person_id, role)
);

CREATE INDEX idx_credits_person ON content_credits (person_id);

-- ============================================================
-- TAGS / KEYWORDS
-- ============================================================
CREATE TABLE tags (
    tag_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(tenant_id),
    name        VARCHAR(100) NOT NULL,
    slug        VARCHAR(100) NOT NULL,
    UNIQUE (tenant_id, slug)
);

CREATE TABLE content_tags (
    content_id  UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    tag_id      UUID NOT NULL REFERENCES tags(tag_id) ON DELETE CASCADE,
    PRIMARY KEY (content_id, tag_id)
);

-- ============================================================
-- CONTENT IMAGES (posters, backdrops, thumbnails)
-- ============================================================
CREATE TABLE content_images (
    image_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id  UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    image_type  VARCHAR(20) NOT NULL
                CHECK (image_type IN ('poster', 'backdrop', 'thumbnail', 'logo',
                       'banner', 'still', 'hero')),
    url         TEXT NOT NULL,
    width       INTEGER,
    height      INTEGER,
    locale      VARCHAR(10),
    sort_order  INTEGER DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_content_images ON content_images (content_id, image_type);

-- ============================================================
-- SUBTITLES / CAPTIONS
-- ============================================================
CREATE TABLE subtitle_tracks (
    track_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id    UUID NOT NULL REFERENCES media_assets(asset_id) ON DELETE CASCADE,
    language    VARCHAR(10) NOT NULL,      -- BCP 47
    format      VARCHAR(10) NOT NULL CHECK (format IN ('webvtt', 'srt', 'ttml')),
    label       VARCHAR(100),
    is_default  BOOLEAN DEFAULT FALSE,
    is_forced   BOOLEAN DEFAULT FALSE,     -- forced subtitles for foreign dialogue
    is_sdh      BOOLEAN DEFAULT FALSE,     -- subtitles for the deaf/hard of hearing
    url         TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_subtitles_asset ON subtitle_tracks (asset_id);

-- ============================================================
-- AUDIO TRACKS
-- ============================================================
CREATE TABLE audio_tracks (
    track_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id    UUID NOT NULL REFERENCES media_assets(asset_id) ON DELETE CASCADE,
    language    VARCHAR(10) NOT NULL,
    codec       VARCHAR(20) NOT NULL,      -- 'aac', 'ac3', 'eac3', 'opus'
    channels    INTEGER NOT NULL DEFAULT 2,-- 2=stereo, 6=5.1, 8=7.1
    bitrate_kbps INTEGER,
    label       VARCHAR(100),
    is_default  BOOLEAN DEFAULT FALSE,
    is_descriptive BOOLEAN DEFAULT FALSE,  -- audio description track
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audio_asset ON audio_tracks (asset_id);
```

### 4. Media Assets & Transcoding

```sql
-- ============================================================
-- MEDIA ASSETS (source files and encoded renditions)
-- ============================================================
CREATE TABLE media_assets (
    asset_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    asset_type      VARCHAR(20) NOT NULL
                    CHECK (asset_type IN ('source', 'rendition', 'preview', 'trailer')),
    storage_provider VARCHAR(20) NOT NULL DEFAULT 's3'
                    CHECK (storage_provider IN ('s3', 'gcs', 'azure_blob', 'local')),
    storage_bucket  VARCHAR(255),
    storage_key     TEXT NOT NULL,         -- object key / path
    file_size_bytes BIGINT,
    mime_type       VARCHAR(100),
    codec_video     VARCHAR(20),           -- 'h264', 'hevc', 'vp9', 'av1'
    codec_audio     VARCHAR(20),           -- 'aac', 'opus', 'ac3'
    container       VARCHAR(20),           -- 'mp4', 'fmp4', 'webm', 'ts'
    width           INTEGER,
    height          INTEGER,
    bitrate_kbps    INTEGER,
    framerate       NUMERIC(5,2),
    duration_seconds NUMERIC(10,3),
    checksum_sha256 VARCHAR(64),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending', 'processing', 'ready', 'error', 'deleted')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assets_content ON media_assets (content_id, asset_type);
CREATE INDEX idx_assets_status ON media_assets (status) WHERE status != 'ready';

-- ============================================================
-- TRANSCODE JOBS
-- ============================================================
CREATE TABLE transcode_jobs (
    job_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_asset_id UUID NOT NULL REFERENCES media_assets(asset_id),
    output_asset_id UUID REFERENCES media_assets(asset_id),
    job_type        VARCHAR(20) NOT NULL
                    CHECK (job_type IN ('vod', 'live', 'preview', 'thumbnail')),
    profile         VARCHAR(50) NOT NULL,  -- encoding profile name
    target_codec    VARCHAR(20) NOT NULL,
    target_width    INTEGER,
    target_height   INTEGER,
    target_bitrate_kbps INTEGER,
    status          VARCHAR(20) NOT NULL DEFAULT 'queued'
                    CHECK (status IN ('queued', 'running', 'completed', 'failed', 'cancelled')),
    priority        INTEGER NOT NULL DEFAULT 5,
    progress_pct    NUMERIC(5,2) DEFAULT 0,
    worker_id       VARCHAR(100),
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    error_message   TEXT,
    cost_estimate_cents INTEGER,
    actual_cost_cents   INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transcode_status ON transcode_jobs (status, priority)
    WHERE status IN ('queued', 'running');
CREATE INDEX idx_transcode_source ON transcode_jobs (source_asset_id);

-- ============================================================
-- ENCODING PROFILES (bitrate ladder definitions)
-- ============================================================
CREATE TABLE encoding_profiles (
    profile_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(100) NOT NULL,
    codec           VARCHAR(20) NOT NULL,
    container       VARCHAR(20) NOT NULL DEFAULT 'fmp4',
    width           INTEGER NOT NULL,
    height          INTEGER NOT NULL,
    bitrate_kbps    INTEGER NOT NULL,
    max_bitrate_kbps INTEGER,
    framerate       NUMERIC(5,2),
    gop_seconds     NUMERIC(4,2) DEFAULT 2.0,
    profile_level   VARCHAR(20),           -- 'high', 'main', 'baseline'
    per_title_enabled BOOLEAN DEFAULT FALSE,
    is_active       BOOLEAN DEFAULT TRUE,
    sort_order      INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- STREAMING MANIFESTS (HLS/DASH endpoints)
-- ============================================================
CREATE TABLE streaming_manifests (
    manifest_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    format          VARCHAR(10) NOT NULL CHECK (format IN ('hls', 'dash', 'cmaf')),
    url             TEXT NOT NULL,
    is_drm_protected BOOLEAN NOT NULL DEFAULT FALSE,
    drm_key_id      VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_manifests_content ON streaming_manifests (content_id, format);
```

### 5. DRM & Content Protection

```sql
-- ============================================================
-- DRM POLICIES
-- ============================================================
CREATE TABLE drm_policies (
    policy_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(100) NOT NULL,
    drm_system      VARCHAR(20) NOT NULL
                    CHECK (drm_system IN ('widevine', 'fairplay', 'playready', 'clearkey')),
    security_level  VARCHAR(20),           -- L1, L2, L3 for Widevine
    license_duration_seconds INTEGER,
    playback_duration_seconds INTEGER,
    rental_duration_seconds INTEGER,
    allow_offline   BOOLEAN DEFAULT FALSE,
    hdcp_required   BOOLEAN DEFAULT FALSE,
    max_resolution  VARCHAR(10),           -- 'sd', 'hd', 'fhd', 'uhd'
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- DRM KEYS
-- ============================================================
CREATE TABLE drm_keys (
    key_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    drm_system      VARCHAR(20) NOT NULL,
    key_value_encrypted BYTEA NOT NULL,    -- encrypted with KMS
    kms_key_arn     VARCHAR(255),          -- AWS KMS / GCP KMS key ARN
    iv              BYTEA,
    pssh_box        BYTEA,                 -- Protection System Specific Header
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    rotated_at      TIMESTAMPTZ
);

CREATE INDEX idx_drm_keys_content ON drm_keys (content_id, drm_system);

-- ============================================================
-- DRM LICENSE REQUESTS (audit trail)
-- ============================================================
CREATE TABLE drm_license_requests (
    request_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(user_id),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    drm_system      VARCHAR(20) NOT NULL,
    device_id       UUID REFERENCES user_devices(device_id),
    ip_address      INET,
    country_code    CHAR(2),
    status          VARCHAR(20) NOT NULL
                    CHECK (status IN ('granted', 'denied', 'error')),
    denial_reason   VARCHAR(100),
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_drm_requests_user ON drm_license_requests (user_id, requested_at DESC);

-- Partition by month for high-volume audit data
-- CREATE TABLE drm_license_requests (...) PARTITION BY RANGE (requested_at);
```

### 6. Territorial Rights & Content Windowing

```sql
-- ============================================================
-- CONTENT AVAILABILITY WINDOWS
-- ============================================================
CREATE TABLE content_availability (
    availability_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    territory       CHAR(2) NOT NULL,      -- ISO 3166-1 alpha-2, 'XX' = worldwide
    plan_tier       VARCHAR(20),           -- NULL = all tiers
    available_from  TIMESTAMPTZ NOT NULL,
    available_until TIMESTAMPTZ,           -- NULL = indefinite
    monetization_model VARCHAR(10)
                    CHECK (monetization_model IN ('svod', 'avod', 'tvod', 'free')),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_availability_content ON content_availability (content_id, territory);
CREATE INDEX idx_availability_window ON content_availability (territory, available_from, available_until)
    WHERE is_active = TRUE;

-- ============================================================
-- BLACKOUT RULES (e.g., sports blackouts)
-- ============================================================
CREATE TABLE blackout_rules (
    blackout_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    territory       CHAR(2) NOT NULL,
    blackout_start  TIMESTAMPTZ NOT NULL,
    blackout_end    TIMESTAMPTZ NOT NULL,
    reason          VARCHAR(100),          -- 'local_broadcast', 'rights_holdback', etc.
    affected_zip_codes TEXT[],             -- granular geographic restriction
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_blackout_content ON blackout_rules (content_id, territory);
CREATE INDEX idx_blackout_active ON blackout_rules (territory, blackout_start, blackout_end)
    WHERE is_active = TRUE;

-- ============================================================
-- CONTENT LICENSES (rights agreements from content owners)
-- ============================================================
CREATE TABLE content_licenses (
    license_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    licensor_name   VARCHAR(255) NOT NULL,
    license_type    VARCHAR(30) NOT NULL
                    CHECK (license_type IN ('exclusive', 'non_exclusive', 'co_exclusive')),
    territories     CHAR(2)[] NOT NULL,    -- array of ISO country codes
    rights_granted  VARCHAR(20)[] NOT NULL,-- {'svod', 'avod', 'tvod', 'est', 'download'}
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    auto_renew      BOOLEAN DEFAULT FALSE,
    license_fee_cents BIGINT,
    currency        CHAR(3) DEFAULT 'USD',
    contract_ref    VARCHAR(255),          -- external contract ID
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_licenses_content ON content_licenses (content_id);
CREATE INDEX idx_licenses_dates ON content_licenses (start_date, end_date);
```

### 7. Recommendation & Discovery

```sql
-- ============================================================
-- WATCH HISTORY
-- ============================================================
CREATE TABLE watch_history (
    history_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(user_id),
    content_id      UUID NOT NULL REFERENCES content_items(content_id),
    asset_id        UUID REFERENCES media_assets(asset_id),
    device_id       UUID REFERENCES user_devices(device_id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at        TIMESTAMPTZ,
    duration_watched_seconds INTEGER DEFAULT 0,
    progress_pct    NUMERIC(5,2) DEFAULT 0,
    completed       BOOLEAN DEFAULT FALSE,
    resume_position_seconds INTEGER DEFAULT 0
);

CREATE INDEX idx_watch_user ON watch_history (user_id, started_at DESC);
CREATE INDEX idx_watch_content ON watch_history (content_id);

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
-- USER WATCHLIST (my list / queue)
-- ============================================================
CREATE TABLE user_watchlist (
    user_id     UUID NOT NULL REFERENCES users(user_id),
    content_id  UUID NOT NULL REFERENCES content_items(content_id),
    added_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    sort_order  INTEGER DEFAULT 0,
    PRIMARY KEY (user_id, content_id)
);

-- ============================================================
-- RECOMMENDATION MODELS
-- ============================================================
CREATE TABLE recommendation_models (
    model_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(100) NOT NULL,
    model_type      VARCHAR(30) NOT NULL
                    CHECK (model_type IN ('collaborative_filtering', 'content_based',
                           'hybrid', 'trending', 'editorial')),
    version         INTEGER NOT NULL DEFAULT 1,
    artifact_url    TEXT,                  -- S3 path to trained model
    status          VARCHAR(20) NOT NULL DEFAULT 'training'
                    CHECK (status IN ('training', 'active', 'retired', 'failed')),
    accuracy_metrics JSONB,                -- AUC, NDCG, etc.
    trained_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- CURATED COLLECTIONS / ROWS (editorial curation)
-- ============================================================
CREATE TABLE collections (
    collection_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    title           VARCHAR(255) NOT NULL,
    slug            VARCHAR(255) NOT NULL,
    description     TEXT,
    collection_type VARCHAR(20) NOT NULL
                    CHECK (collection_type IN ('editorial', 'algorithmic', 'genre',
                           'trending', 'continue_watching', 'new_releases')),
    model_id        UUID REFERENCES recommendation_models(model_id),
    is_personalized BOOLEAN DEFAULT FALSE,
    is_active       BOOLEAN DEFAULT TRUE,
    sort_order      INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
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

### 8. Advertising & Monetization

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
    targeting_rules JSONB,                 -- audience targeting criteria
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    vast_tag_url    TEXT,                  -- external VAST endpoint
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- AD BREAK DEFINITIONS (where ads can be inserted)
-- ============================================================
CREATE TABLE ad_break_points (
    break_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id      UUID NOT NULL REFERENCES content_items(content_id) ON DELETE CASCADE,
    position_seconds NUMERIC(10,3) NOT NULL,  -- cue point in content timeline
    break_type      VARCHAR(20) NOT NULL
                    CHECK (break_type IN ('preroll', 'midroll', 'postroll')),
    max_duration_seconds INTEGER DEFAULT 30,
    max_ads         INTEGER DEFAULT 3,
    scte35_cue      TEXT,                  -- SCTE-35 marker data
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ad_breaks_content ON ad_break_points (content_id);

-- ============================================================
-- AD IMPRESSIONS (tracking)
-- ============================================================
CREATE TABLE ad_impressions (
    impression_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    creative_id     UUID NOT NULL REFERENCES ad_creatives(creative_id),
    user_id         UUID REFERENCES users(user_id),
    session_id      UUID REFERENCES user_sessions(session_id),
    content_id      UUID REFERENCES content_items(content_id),
    event_type      VARCHAR(20) NOT NULL
                    CHECK (event_type IN ('impression', 'start', 'firstQuartile',
                           'midpoint', 'thirdQuartile', 'complete', 'click',
                           'skip', 'error')),
    device_type     VARCHAR(30),
    country_code    CHAR(2),
    ip_address      INET,
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partition by month for high-volume ad tracking
-- CREATE TABLE ad_impressions (...) PARTITION BY RANGE (recorded_at);

CREATE INDEX idx_ad_impressions_creative ON ad_impressions (creative_id, recorded_at);
CREATE INDEX idx_ad_impressions_time ON ad_impressions (recorded_at);
```

### 9. Analytics & Events

```sql
-- ============================================================
-- PLAYBACK EVENTS (core analytics)
-- ============================================================
CREATE TABLE playback_events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL,
    content_id      UUID NOT NULL,
    session_id      UUID,
    device_id       UUID,
    event_type      VARCHAR(30) NOT NULL
                    CHECK (event_type IN ('play', 'pause', 'resume', 'seek',
                           'buffer_start', 'buffer_end', 'quality_change',
                           'error', 'complete', 'heartbeat')),
    position_seconds NUMERIC(10,3),
    bitrate_kbps    INTEGER,
    resolution      VARCHAR(20),           -- '1920x1080'
    buffering_duration_ms INTEGER,
    cdn_provider    VARCHAR(30),
    ip_address      INET,
    country_code    CHAR(2),
    user_agent      TEXT,
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (recorded_at);

-- Monthly partitions
CREATE TABLE playback_events_2026_01 PARTITION OF playback_events
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE playback_events_2026_02 PARTITION OF playback_events
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... continue for each month

CREATE INDEX idx_playback_user ON playback_events (user_id, recorded_at DESC);
CREATE INDEX idx_playback_content ON playback_events (content_id, recorded_at DESC);
CREATE INDEX idx_playback_type ON playback_events (event_type, recorded_at);

-- ============================================================
-- QOE METRICS (aggregated per session)
-- ============================================================
CREATE TABLE qoe_session_metrics (
    session_id          UUID PRIMARY KEY,
    user_id             UUID NOT NULL,
    content_id          UUID NOT NULL,
    device_type         VARCHAR(30),
    country_code        CHAR(2),
    cdn_provider        VARCHAR(30),
    start_time          TIMESTAMPTZ NOT NULL,
    end_time            TIMESTAMPTZ,
    total_play_seconds  INTEGER DEFAULT 0,
    total_buffer_seconds NUMERIC(10,3) DEFAULT 0,
    buffer_count        INTEGER DEFAULT 0,
    startup_time_ms     INTEGER,           -- time to first frame
    avg_bitrate_kbps    INTEGER,
    max_bitrate_kbps    INTEGER,
    quality_changes     INTEGER DEFAULT 0,
    error_count         INTEGER DEFAULT 0,
    completion_pct      NUMERIC(5,2),
    mos_score           NUMERIC(3,2),      -- ITU-T P.1203 estimated MOS
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_qoe_user ON qoe_session_metrics (user_id, start_time DESC);
CREATE INDEX idx_qoe_content ON qoe_session_metrics (content_id);

-- ============================================================
-- CDN PERFORMANCE METRICS
-- ============================================================
CREATE TABLE cdn_metrics (
    metric_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cdn_provider    VARCHAR(30) NOT NULL,
    region          VARCHAR(50) NOT NULL,
    measured_at     TIMESTAMPTZ NOT NULL,
    latency_p50_ms  INTEGER,
    latency_p95_ms  INTEGER,
    latency_p99_ms  INTEGER,
    throughput_mbps  NUMERIC(10,2),
    error_rate_pct   NUMERIC(5,4),
    cache_hit_ratio  NUMERIC(5,4),
    requests_count   BIGINT,
    bytes_transferred BIGINT
) PARTITION BY RANGE (measured_at);

CREATE INDEX idx_cdn_provider ON cdn_metrics (cdn_provider, measured_at);
```

### 10. A/B Testing

```sql
-- ============================================================
-- EXPERIMENTS
-- ============================================================
CREATE TABLE experiments (
    experiment_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(tenant_id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    experiment_type VARCHAR(30) NOT NULL
                    CHECK (experiment_type IN ('recommendation', 'ui', 'encoding',
                           'ad_placement', 'pricing')),
    status          VARCHAR(20) NOT NULL DEFAULT 'draft'
                    CHECK (status IN ('draft', 'running', 'paused', 'completed', 'cancelled')),
    traffic_pct     NUMERIC(5,2) NOT NULL DEFAULT 100.0,
    start_date      TIMESTAMPTZ,
    end_date        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- EXPERIMENT VARIANTS
-- ============================================================
CREATE TABLE experiment_variants (
    variant_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(experiment_id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    is_control      BOOLEAN DEFAULT FALSE,
    traffic_weight  NUMERIC(5,2) NOT NULL DEFAULT 50.0,
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- EXPERIMENT ASSIGNMENTS
-- ============================================================
CREATE TABLE experiment_assignments (
    user_id         UUID NOT NULL REFERENCES users(user_id),
    experiment_id   UUID NOT NULL REFERENCES experiments(experiment_id),
    variant_id      UUID NOT NULL REFERENCES experiment_variants(variant_id),
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, experiment_id)
);
```

---

## Pros and Cons

### Pros

1. **Referential integrity everywhere.** Foreign keys enforce that every entitlement references a real user and real content, every payment references a real subscription. This is critical for financial and rights-management data where orphaned records cause billing errors or unauthorized access.

2. **Complex query power.** PostgreSQL excels at multi-table joins needed for entitlement resolution: "Does this user, on this subscription tier, in this country, have access to this content at this time, considering blackout rules?" A single SQL query can resolve this.

3. **Mature tooling and ecosystem.** ORMs (SQLAlchemy, Prisma, GORM), migration tools (Flyway, Alembic), monitoring (pg_stat_statements, PgHero), and backup/recovery (pg_basebackup, WAL-G) are battle-tested.

4. **ACID transactions for financial operations.** Subscription upgrades, payment processing, and entitlement grants can be wrapped in transactions to prevent partial state.

5. **Partitioning for high-volume tables.** PostgreSQL native partitioning handles billions of playback events and ad impressions via monthly range partitions, keeping query performance bounded.

6. **Read replicas for scale separation.** Analytics queries hit replicas, leaving the primary free for transactional writes (entitlement checks, session management).

7. **Single technology stack.** One database technology for the entire platform reduces operational complexity, hiring requirements, and cross-system consistency issues.

### Cons

1. **Write throughput ceiling for events.** At scale (millions of concurrent viewers generating heartbeat events every 30 seconds), a single PostgreSQL primary will hit write throughput limits. Partitioning and connection pooling help but have hard ceilings compared to purpose-built event stores.

2. **Schema rigidity.** Adding new content metadata fields (e.g., HDR format details, spatial audio properties) requires ALTER TABLE migrations. In a fast-moving domain where content types and metadata evolve frequently, schema changes create deployment friction.

3. **Cold-start recommendation queries are expensive.** Collaborative filtering requires scanning large portions of the watch_history and user_ratings tables. These analytical workloads compete with transactional reads unless carefully routed to replicas.

4. **Replication lag affects entitlement checks.** If entitlement validation queries hit a read replica, a user who just upgraded their subscription may briefly be denied access. This requires either reading from the primary for entitlement checks or implementing causal consistency tokens.

5. **Graph-shaped queries are awkward.** "Find content similar to what this user watched, that people with similar taste also watched" requires multiple self-joins and recursive CTEs. Graph databases express these traversals more naturally.

6. **High cardinality analytics.** Aggregating QoE metrics across dimensions (content x device x country x CDN x time) creates slow queries without materialized views or pre-aggregation, adding maintenance burden.

7. **No native time-series optimization.** Unlike TimescaleDB (which extends PostgreSQL) or purpose-built TSDBs, vanilla PostgreSQL does not offer automatic chunk management, continuous aggregates, or time-bucketed compression for event data.

---

## Migration and Scaling Considerations

### Initial Deployment (0-100K users)

- Single PostgreSQL 16+ instance with PgBouncer
- Monthly partitions on playback_events and ad_impressions
- Redis for session caching and entitlement hot-path
- Elasticsearch for catalog search

### Growth Phase (100K-1M users)

- Add 2-3 read replicas; route analytics and catalog queries to replicas
- Enable pg_partman for automatic partition creation
- Consider TimescaleDB extension for playback_events if event volume exceeds 50K/second
- Implement materialized views for QoE dashboards with pg_cron refresh
- Introduce connection pooling tiers (transactional vs. session mode)

### Scale Phase (1M-10M+ users)

- Shard user data by tenant_id using Citus or application-level sharding
- Move playback_events to a dedicated analytics cluster (ClickHouse or TimescaleDB)
- Extract recommendation feature store to a dedicated service (Redis + vector DB)
- Consider event streaming (Kafka) as a write buffer in front of PostgreSQL for high-volume event ingestion
- Archive historical data to object storage (Parquet on S3) with foreign data wrappers for occasional access

### Data Retention Policies

| Table | Hot Retention | Warm Retention | Archive |
|-------|--------------|----------------|---------|
| playback_events | 90 days | 1 year | S3 Parquet |
| ad_impressions | 90 days | 1 year | S3 Parquet |
| drm_license_requests | 30 days | 1 year | S3 Parquet |
| watch_history | Indefinite | -- | -- |
| qoe_session_metrics | 1 year | 3 years | S3 Parquet |
| cdn_metrics | 30 days | 1 year | S3 Parquet |

### Key Indexes and Performance Notes

- Partial indexes (WHERE clauses) reduce index bloat on status-filtered queries
- BRIN indexes on timestamp columns in partitioned tables for range scans
- GIN indexes on array columns (territories, rights_granted) for containment queries
- Expression indexes on LOWER(email) for case-insensitive lookups
- Regular VACUUM and ANALYZE scheduling via pg_cron
- Monitor pg_stat_user_tables for sequential scan detection on large tables

---

## Technology Recommendations

| Need | Recommendation |
|------|---------------|
| Primary datastore | PostgreSQL 17+ |
| Connection pooling | PgBouncer (transaction mode) |
| Partition management | pg_partman extension |
| Full-text search | Elasticsearch 8.x or OpenSearch |
| Caching layer | Redis 7+ (entitlements, sessions, catalog hot paths) |
| Migrations | Flyway or golang-migrate |
| Monitoring | pg_stat_statements + Grafana + PgHero |
| Backup | WAL-G to S3 with point-in-time recovery |
| Analytics offload | Read replicas initially; ClickHouse or TimescaleDB at scale |

This fully normalized relational model is the safest starting point for a streaming platform backend. It enforces data integrity where it matters most (subscriptions, payments, entitlements, rights), provides clear upgrade paths to specialized databases as specific subsystems outgrow PostgreSQL, and keeps the operational surface area minimal during early development phases.

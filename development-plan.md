# Streaming Platform Backend — Phased Development Plan

> Project: 445-streaming-platform-backend · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` files. The data model is based primarily on **Data Model Suggestion 3 (Hybrid Relational + JSONB on PostgreSQL)**: relational columns for integrity-critical data (users, subscriptions, payments, entitlements, rights), JSONB columns for variable metadata (content details, device capabilities, encoding configs, QoE payloads). This avoids the operational burden of the polyglot model (Suggestion 4) and the complexity of full CQRS (Suggestion 2) for the MVP and v1.1 scope, while preserving a clear scaling path to both (TimescaleDB for events, ClickHouse for analytics, vector store for recommendations).

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | Python 3.12 | The differentiating value (recommendation engine, per-title encoding heuristics, churn prediction, QoE/MOS modelling) is ML/data-heavy. Python has the strongest ecosystem here (scikit-learn, implicit, NumPy, pandas) and first-class FFmpeg, boto3, and DRM SDK bindings. |
| API framework | FastAPI | Async-native (critical for high-concurrency entitlement/playback-token endpoints), auto-generates an OpenAPI 3.1 spec (mandated by `standards.md`), Pydantic v2 validation aligns with the hybrid JSONB model. |
| ASGI server | Uvicorn behind Gunicorn | Production-standard ASGI deployment; Gunicorn manages worker processes, Uvicorn handles the async loop. |
| Primary database | PostgreSQL 17 | Hybrid relational + JSONB model (Suggestion 3). ACID transactions for payments/entitlements; JSONB for heterogeneous content metadata; native partitioning for high-volume event tables; GIN indexes for array/JSONB containment (territories, rights). |
| ORM / query layer | SQLAlchemy 2.0 (async) + Alembic | Async ORM matches FastAPI; Alembic provides versioned migrations. Raw SQL used for hot-path entitlement resolution. |
| Connection pooling | PgBouncer (transaction mode) | Handles high microservice concurrency against a single primary (per Suggestion 3 scaling guidance). |
| Cache / hot path | Redis 7 | Sub-50ms entitlement validation, concurrent-stream counters (atomic INCR/DECR), playback-token nonce store, catalog hot paths. |
| Task queue | Celery + Redis broker | Transcoding jobs, recommendation retraining, analytics rollups, webhook dispatch are long-running and async. Celery is the mature Python choice; Redis doubles as broker and cache for the MVP. |
| Search | OpenSearch 2.x | Full-text catalog search, faceted browse, autocomplete (per Suggestion 3). Apache 2.0 licence avoids Elasticsearch SSPL concerns. |
| Transcoding engine | FFmpeg (CLI, invoked by workers) | Industry-standard; supports H.264/HEVC/VP9/AV1 and CMAF/HLS/DASH packaging. Note LGPL/GPL and codec patent caveats from `README.md` / `features.md`. |
| Object storage | S3-compatible (boto3; MinIO for local dev) | Source files, renditions, CMAF segments, manifests, subtitles. Provider-abstracted via a storage interface (s3/gcs/azure_blob/local per the data model). |
| DRM / encryption | CENC (ISO/IEC 23001-7) + external KMS | Encode once into CMAF, encrypt once with Common Encryption, serve Widevine/PlayReady/FairPlay. Keys wrapped by KMS (AWS KMS / GCP KMS abstraction) per NIST SP 800-57. |
| Auth | OAuth 2.0 (RFC 6749) + OIDC + JWT (RFC 7519) | API access via OAuth bearer tokens; short-lived signed JWT playback tokens validated at edge. Aligns with OWASP A01 (Broken Access Control). |
| Ad standard | VAST 4.2 / VMAP + SCTE-35 | Server-side ad insertion; SCTE-35 cue markers for ad breaks and blackouts. |
| Recommendation | scikit-learn + `implicit` (ALS) | Content-based (TF-IDF over metadata) + collaborative filtering (implicit-feedback ALS). No external ML platform required — fulfils the "plug-and-play recommendation" differentiator. |
| Containerisation | Docker + docker-compose (dev) / Helm (prod) | Cloud-native, Kubernetes-targeted per `README.md`. |
| Testing | pytest + pytest-asyncio + testcontainers | Unit + integration; testcontainers spins up real Postgres/Redis/OpenSearch for integration tests. |
| Code quality | ruff (lint + format) + mypy (strict) | Single fast linter/formatter; strict typing for a large API surface. |
| Package manager | uv | Fast, reproducible Python dependency management with lockfile. |
| Schema validation | Pydantic v2 | Request/response models, JSONB payload validation, config loading. |
| API event docs | AsyncAPI 3.0 | Documents the analytics event pipeline and notification streams (per `standards.md`). |

### Project Structure

```
streaming-platform-backend/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml                # postgres, redis, opensearch, minio, api, worker
├── alembic.ini
├── README.md
├── openapi.json                      # generated, committed for diffing
├── asyncapi.yaml                     # analytics/notification event schemas
├── migrations/                       # Alembic versions
│   └── versions/
├── src/
│   └── streaming/
│       ├── __init__.py
│       ├── main.py                   # FastAPI app factory, router mounting
│       ├── config.py                 # Pydantic Settings (env-driven)
│       ├── db/
│       │   ├── session.py            # async engine, session factory
│       │   ├── base.py               # declarative base
│       │   └── models/               # SQLAlchemy models (one file per domain)
│       │       ├── tenant.py
│       │       ├── user.py
│       │       ├── catalog.py
│       │       ├── media.py
│       │       ├── entitlement.py
│       │       ├── rights.py
│       │       ├── recommendation.py
│       │       ├── advertising.py
│       │       └── analytics.py
│       ├── schemas/                  # Pydantic request/response models
│       ├── api/
│       │   ├── deps.py               # auth, db, tenant dependencies
│       │   └── v1/
│       │       ├── auth.py
│       │       ├── catalog.py
│       │       ├── ingest.py
│       │       ├── playback.py
│       │       ├── entitlements.py
│       │       ├── subscriptions.py
│       │       ├── recommendations.py
│       │       ├── ads.py
│       │       └── analytics.py
│       ├── services/                 # business logic (no FastAPI imports)
│       │   ├── auth_service.py
│       │   ├── entitlement_service.py
│       │   ├── playback_token_service.py
│       │   ├── transcode_service.py
│       │   ├── packaging_service.py
│       │   ├── drm_service.py
│       │   ├── rights_service.py
│       │   ├── recommendation_service.py
│       │   ├── ad_service.py
│       │   └── analytics_service.py
│       ├── workers/                  # Celery tasks
│       │   ├── celery_app.py
│       │   ├── transcode_tasks.py
│       │   ├── analytics_tasks.py
│       │   └── recommendation_tasks.py
│       ├── integrations/             # external system adapters
│       │   ├── storage/              # s3 / gcs / azure / local
│       │   ├── kms/                  # aws_kms / gcp_kms / local
│       │   ├── cdn/                  # cloudfront / fastly / akamai / cloudflare
│       │   ├── payments/             # stripe / apple_iap / google_play
│       │   └── ffmpeg/               # ffmpeg/ffprobe wrappers
│       ├── packaging/                # CMAF/HLS/DASH manifest generators
│       └── common/
│           ├── jwt_utils.py
│           ├── errors.py             # typed exceptions -> HTTP problem+json
│           └── pagination.py
├── sdk/                              # client SDKs (later phases)
│   ├── web/
│   ├── ios/
│   └── android/
└── tests/
    ├── conftest.py                   # fixtures: db, redis, app client, sample media
    ├── fixtures/                     # sample mp4, VAST XML, MPD/M3U8 golden files
    ├── unit/
    ├── integration/
    └── e2e/
```

The structure is grouped by concern (models, schemas, api, services, workers, integrations), so every later phase adds files rather than restructuring.

---

## Phase 1: Foundation & Core Data Layer

### Purpose
Establish the project skeleton, configuration, database connectivity, the hybrid relational+JSONB schema, multi-tenancy, and the test harness. After this phase the application boots, connects to Postgres/Redis, runs migrations, and exposes a health endpoint. Nothing user-facing ships yet, but every later phase depends on the schema and tenancy primitives created here.

### Tasks

#### 1.1 — Project scaffold, config, and app factory

**What**: Create the FastAPI application factory, environment-driven configuration, and a health endpoint.

**Design**:
```python
# config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    environment: str = "development"
    database_url: str            # postgresql+asyncpg://...
    redis_url: str = "redis://localhost:6379/0"
    opensearch_url: str = "http://localhost:9200"
    jwt_signing_key: str         # for API + playback tokens (HS256 dev, RS256 prod)
    jwt_algorithm: str = "RS256"
    playback_token_ttl_seconds: int = 1800       # 15-60 min per RFC 7519 baseline
    s3_endpoint_url: str | None = None           # MinIO for dev
    s3_bucket: str = "streaming-media"
    cors_origins: list[str] = []
    class Config:
        env_file = ".env"

# main.py
def create_app() -> FastAPI:
    app = FastAPI(title="Streaming Platform Backend", version="0.1.0",
                  openapi_url="/openapi.json")
    app.include_router(health_router)
    register_exception_handlers(app)   # typed errors -> RFC 9457 problem+json
    return app
```
- Health endpoint `GET /healthz` returns `{"status": "ok", "db": <bool>, "redis": <bool>}` by pinging both.
- Error handling: a `common/errors.py` defines `AppError` subclasses (`NotFoundError`, `EntitlementDeniedError`, `ValidationError`) mapped to RFC 9457 `application/problem+json` responses.

**Testing**:
- `Unit: Settings loads from env vars → correct typed values, defaults applied for unset fields`
- `Unit: missing required DATABASE_URL → ValidationError naming the field`
- `Integration: GET /healthz with db+redis up → 200, {"status":"ok","db":true,"redis":true}`
- `Integration (testcontainers): GET /healthz with redis stopped → 200, {"redis":false}` (degraded, not 500)

#### 1.2 — Database session layer and Alembic

**What**: Async SQLAlchemy engine/session factory and Alembic migration setup.

**Design**:
```python
# db/session.py
engine = create_async_engine(settings.database_url, pool_pre_ping=True)
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_session() -> AsyncIterator[AsyncSession]:
    async with AsyncSessionLocal() as session:
        yield session
```
- `db/base.py` exposes `Base = declarative_base()` and a `TimestampMixin` (`created_at`, `updated_at TIMESTAMPTZ DEFAULT now()`).
- Alembic configured for async; `env.py` imports all model modules so autogenerate sees them.

**Testing**:
- `Integration (testcontainers): alembic upgrade head → all tables exist; alembic downgrade base → clean`
- `Unit: get_session yields a session and closes it on context exit`

#### 1.3 — Tenancy, identity, and catalog schema (hybrid relational + JSONB)

**What**: Implement the core tables: `tenants`, `users`, `user_profiles`, `user_devices`, `user_sessions`, `content_items`, `genres`, `content_genres`, and supporting catalog tables, using JSONB for variable fields per Suggestion 3.

**Design** (key model definitions; full DDL follows the relational columns from Suggestion 1/3, with JSONB additions):
```python
# db/models/catalog.py  (hybrid: relational spine + JSONB metadata)
class ContentItem(Base, TimestampMixin):
    __tablename__ = "content_items"
    content_id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    tenant_id: Mapped[UUID] = mapped_column(ForeignKey("tenants.tenant_id"), index=True)
    content_type: Mapped[str]          # CHECK movie|series|season|episode|live_event|short|...
    parent_id: Mapped[UUID | None] = mapped_column(ForeignKey("content_items.content_id"))
    title: Mapped[str]
    slug: Mapped[str]
    status: Mapped[str] = mapped_column(default="draft")  # draft|published|archived|scheduled
    publish_at: Mapped[datetime | None]
    maturity_rating: Mapped[str | None]
    # JSONB for type-varying metadata (movie extras, episode guide, live schedule, cast blob)
    metadata_json: Mapped[dict] = mapped_column(JSONB, default=dict)
    __table_args__ = (UniqueConstraint("tenant_id", "slug"),)
```
- **Relational columns** for fields used in WHERE/JOIN/ORDER BY (tenant_id, content_type, status, publish_at, slug, maturity_rating). **JSONB** for heterogeneous metadata.
- GIN index on `metadata_json` for containment queries; standard indexes per Suggestion 1 (`idx_content_status (tenant_id, status, publish_at)`).
- Every tenant-scoped query MUST filter by `tenant_id` (enforced via a `TenantScopedRepository` base and a `current_tenant` dependency). This is the primary OWASP A01 control.

**Testing**:
- `Unit: ContentItem with metadata_json={'hdr':'dolby_vision'} round-trips through Postgres JSONB`
- `Integration: JSONB containment query metadata_json @> {'hdr':'dolby_vision'} uses GIN index (EXPLAIN shows Bitmap Index Scan)`
- `Integration: inserting two content_items with same (tenant_id, slug) → IntegrityError; different tenant_id → OK` (tenant isolation)
- `Unit: TenantScopedRepository.query() injects tenant_id filter; a query missing it raises in tests`

#### 1.4 — Test harness and fixtures

**What**: pytest configuration with testcontainers and seed fixtures.

**Design**:
- `conftest.py` provides session-scoped `postgres_container`, `redis_container`; function-scoped `db_session` (rolls back after each test via nested transaction); `app_client` (httpx AsyncClient against the ASGI app).
- `tests/fixtures/` holds a small (~2s) sample MP4, a golden VAST 4.2 XML, and golden M3U8/MPD manifests for later phases.
- Seed factory functions (`make_tenant`, `make_user`, `make_content`) using `factory_boy`.

**Testing**:
- `Meta: pytest collects and runs the suite; db rolls back between tests (a row inserted in test A is absent in test B)`

### Definition of Done
All Phase-1 tasks implemented; `alembic upgrade head` succeeds on a fresh DB; `ruff` and `mypy --strict` pass; `docker-compose up` brings up api+postgres+redis+opensearch+minio; `GET /healthz` returns 200.

---

## Phase 2: AuthN/AuthZ, Subscriptions & Entitlement Engine

### Purpose
Build identity, OAuth 2.0 API auth, subscription plans, and the **entitlement resolution engine** — the heart of access control. After this phase the system can answer "does user U, on plan P, in country C, on device D, at time T, have the right to play content X?" with sub-50ms latency via Redis caching. This is foundational to playback, DRM, and ads, so it precedes the streaming engine.

### Tasks

#### 2.1 — User auth and OAuth 2.0 / OIDC

**What**: Registration, login, password hashing, OAuth 2.0 token issuance, and OIDC-compatible userinfo.

**Design**:
- Password hashing with `argon2`. OAuth 2.0 (RFC 6749) flows: Authorization Code (web), Client Credentials (service), Device Code (smart TV / console). Access tokens are signed JWTs (RFC 7519) with claims `{sub, tenant_id, scope, exp, iat, jti}`; refresh tokens rotated on use.
- Endpoints:
  - `POST /v1/auth/register` → `{user_id}`
  - `POST /v1/auth/token` (grant_type: password|refresh_token|client_credentials|device_code) → `{access_token, refresh_token, expires_in, token_type:"Bearer"}`
  - `GET /v1/auth/userinfo` (OIDC) → `{sub, email, email_verified, locale}`
- `api/deps.py`: `get_current_user` validates the bearer JWT (signature, exp, jti not revoked in Redis), returns the user + tenant. Scopes enforced via `require_scope("catalog:write")`.

**Testing**:
- `Unit: argon2 hash/verify round-trip; wrong password → False`
- `Unit: JWT issued then decoded → claims match; expired token → 401; tampered signature → 401`
- `Integration: refresh_token grant rotates token; reusing old refresh token → 401 (replay detection)`
- `Integration: device_code flow → pending until approved, then issues tokens`
- `Integration: request to scoped endpoint without scope → 403`

#### 2.2 — Subscription plans and user subscriptions

**What**: CRUD for `subscription_plans`; subscription lifecycle on `user_subscriptions`; webhook ingestion from payment providers.

**Design** (state machine for `user_subscriptions.status`):
```
trialing ─────► active ─────► past_due ─────► cancelled / expired
   │              │  ▲            │
   └──► cancelled └──┴── paused ──┘
```
- Endpoints: `POST/GET/PATCH /v1/plans`, `POST /v1/subscriptions`, `POST /v1/subscriptions/{id}:cancel`, `POST /v1/webhooks/payments/{provider}`.
- Payment provider adapter interface:
```python
class PaymentProvider(Protocol):
    def verify_webhook(self, body: bytes, headers: Mapping[str,str]) -> WebhookEvent: ...
    async def create_subscription(self, user: User, plan: Plan) -> ExternalSub: ...
    async def cancel(self, external_id: str) -> None: ...
```
- Webhook handler verifies signature (provider-specific), maps event → subscription state transition inside a DB transaction, and **invalidates the entitlement cache** for the affected user (publishes to Redis).
- Plan carries `max_concurrent_streams`, `max_devices`, `max_stream_quality`, `ad_supported`, `download_enabled`.

**Testing**:
- `Unit: state machine rejects invalid transition (expired → active raises)`
- `Integration (mocked Stripe): valid webhook signature, invoice.paid → subscription.status=active, cache invalidated`
- `Integration (mocked Stripe): invalid signature → 401, no state change`
- `Integration: cancel sets cancelled_at, keeps access until current_period_end`

#### 2.3 — Entitlement resolution engine

**What**: The service that resolves whether a user may access a given content item, combining subscription, PPV purchases, territorial availability, blackouts, and device limits.

**Design**:
```python
@dataclass
class EntitlementRequest:
    user_id: UUID; content_id: UUID; country_code: str
    device_id: UUID; at: datetime

@dataclass
class EntitlementDecision:
    allowed: bool
    reason: str | None          # 'no_subscription'|'territory_blocked'|'blackout'|'device_limit'|'window_not_open'|'ok'
    max_quality: str            # resolved from plan + DRM policy
    entitlement_type: str | None
    ttl_seconds: int            # cache TTL (min of relevant expiries)

async def resolve(req: EntitlementRequest) -> EntitlementDecision: ...
```
Resolution order (fail fast): (1) cache lookup `ent:{user}:{content}:{country}` in Redis; (2) active subscription OR active PPV `entitlement`; (3) `content_availability` window open for territory+tier+time; (4) no active `blackout_rules` for territory+time; (5) device within `max_devices`. Decision cached in Redis with `ttl_seconds = min(token_ttl, subscription_period_end-now, window_end-now)`.
- Concurrent-stream enforcement uses an atomic Redis counter `streams:{user}` with `INCR`/`EXPIRE`; checked at playback-token issuance (Phase 4), not here.

**Testing**:
- `Unit: active premium subscription, content in territory, no blackout → allowed, max_quality from plan`
- `Unit: content_availability window not yet open → denied, reason='window_not_open'`
- `Unit: active blackout for territory → denied, reason='blackout'`
- `Unit: no subscription, no PPV → denied, reason='no_subscription'`
- `Integration: second resolve within TTL served from Redis (DB not hit — assert via query counter)`
- `Integration: webhook upgrade invalidates cache → next resolve recomputes with new tier`

### Definition of Done
All tasks implemented and tested; OAuth flows produce valid OpenAPI security schemes; entitlement `resolve` p95 < 50ms against warm Redis (benchmark test); audited against OWASP REST cheat sheet (HTTPS-only, input validation, rate limiting on `/auth/token`).

---

## Phase 3: Ingestion, Transcoding & CMAF Packaging

### Purpose
Build the content pipeline: upload a source file, probe it, transcode it into an adaptive bitrate ladder, and package it once into CMAF segments served as both HLS (M3U8) and DASH (MPD) — the 2025/2026 encode-once consensus from `standards.md`. After this phase, content can be ingested and is ready for (unprotected) playback. This is the core production capability.

### Tasks

#### 3.1 — Asset ingestion and probing

**What**: Accept source uploads (direct multipart and pull-from-URL), store in object storage, and probe with ffprobe.

**Design**:
- `POST /v1/ingest/assets` → creates `media_assets` row (status=`pending`), returns a presigned S3 upload URL (direct) or accepts `{source_url}` for pull ingest (enqueues download task).
- On upload completion (S3 event or client callback `POST /v1/ingest/assets/{id}:complete`), enqueue `probe_asset` Celery task.
- `probe_asset` runs `ffprobe -show_streams -show_format -of json`, populates `width, height, codec_video, codec_audio, duration_seconds, framerate, bitrate_kbps, checksum_sha256`, sets status=`ready` (source) or `error`.
- Storage adapter interface (provider-abstracted):
```python
class ObjectStorage(Protocol):
    async def presign_put(self, key: str, expires: int) -> str: ...
    async def presign_get(self, key: str, expires: int) -> str: ...
    async def put_file(self, key: str, path: Path) -> None: ...
    async def get_to_file(self, key: str, dest: Path) -> None: ...
```

**Testing**:
- `Integration (MinIO): presign_put then PUT a fixture mp4 → object exists`
- `Integration (real ffprobe on fixture): probe populates width/height/duration; corrupt file → status=error with message`
- `Integration (mocked): pull-from-URL enqueues download task with correct key`

#### 3.2 — Encoding profiles and per-title ladder selection

**What**: Define bitrate-ladder `encoding_profiles` and a per-title heuristic that selects a content-appropriate subset of the ladder.

**Design**:
- Seed default ladders for H.264 and HEVC (240p→2160p) in `encoding_profiles`.
- Per-title selector (`transcode_service.select_ladder`): uses ffprobe-derived complexity signals (resolution, framerate, source bitrate, and a fast scene-complexity sample via `ffmpeg -vf select` SI/TI estimate) to drop rungs that exceed the source quality or are redundant. This is the heuristic baseline; the AI model replaces it in Phase 9.
```python
def select_ladder(source: AssetProbe, codec: str) -> list[EncodingProfile]:
    # cap top rung at source resolution; drop rungs whose target bitrate
    # exceeds source bitrate * 0.9 (no point re-encoding above source quality)
    ...
```

**Testing**:
- `Unit: 720p 3Mbps source → ladder caps at 720p, drops 1080p/2160p rungs`
- `Unit: high-complexity sample raises selected bitrates vs low-complexity (talking head)`
- `Unit: 4K source → full ladder retained`

#### 3.3 — Transcode worker and job lifecycle

**What**: Celery worker that executes FFmpeg transcodes, tracks `transcode_jobs` state, and produces fMP4 renditions.

**Design** (job state machine): `queued → running → completed | failed | cancelled`.
- `transcode_job` task: pulls source from storage, runs one FFmpeg invocation per rung producing CMAF-compatible fragmented MP4 (`-movflags +cmaf`, fixed GOP = `gop_seconds`), uploads renditions as `media_assets` (asset_type=`rendition`), updates `progress_pct` by parsing FFmpeg `-progress` output.
- Job callbacks: on completion/failure POST to tenant webhook URL (`media.transcode.completed` / `.failed`) and update DB. Tracks `cost_estimate_cents`/`actual_cost_cents` (CPU-seconds × rate) for the cost-transparency differentiator.
- Idempotency: re-running a completed job is a no-op (checks output asset existence by deterministic key).

**Testing**:
- `Integration (real ffmpeg, short fixture): transcode_job produces N renditions matching ladder, all fmp4, GOP-aligned (verified via ffprobe keyframe spacing)`
- `Unit: progress parser maps ffmpeg -progress lines → progress_pct`
- `Integration: failing ffmpeg (bad input) → status=failed, error_message set, failure webhook fired`
- `Integration: re-run completed job → no duplicate renditions`

#### 3.4 — CMAF/HLS/DASH manifest generation

**What**: Generate a single CMAF segment set and emit both an HLS master M3U8 (RFC 8216) and a DASH MPD (ISO/IEC 23009-1) referencing the same segments.

**Design**:
- After all renditions complete, a packaging step segments each rendition into CMAF chunks (`gop_seconds`-aligned) and writes:
  - HLS master `master.m3u8` + per-rendition media playlists with `#EXT-X-MAP` init segments.
  - DASH `manifest.mpd` with one `AdaptationSet` per media type, `Representation` per rung, `SegmentTemplate` using `$Number$`.
- Both reference identical `seg_*.m4s` files (encode-once). Persist `streaming_manifests` rows (format hls|dash, url).
- Generators live in `packaging/`; output validated against golden fixtures.

**Testing**:
- `Unit: HLS generator → master.m3u8 parses; #EXT-X-STREAM-INF count == rung count; bandwidth attrs match profiles`
- `Unit: DASH generator → MPD validates against the DASH-IF schema; SegmentTemplate timeline matches segment count`
- `Integration: both manifests reference the same segment files (set equality)`
- `E2E (real ffmpeg + hls.js/dash.js headless smoke): fixture content plays first segment in a headless player`

### Definition of Done
A fixture file can be ingested, probed, transcoded to a per-title ladder, packaged to CMAF, and exposed via both HLS and DASH manifests that load in a player. Docker build includes a pinned FFmpeg with documented codec/licence notes. Cost fields populated.

---

## Phase 4: Playback Authorisation, DRM & Secure Delivery

### Purpose
Gate delivery behind entitlements: issue short-lived signed playback tokens, validate them with sub-50ms latency, enforce concurrent-stream limits, encrypt content with Common Encryption (CENC), and broker DRM licenses for Widevine and FairPlay (MVP) with PlayReady. After this phase, protected content can only be played by entitled users on permitted devices — the OWASP A01 control made real.

### Tasks

#### 4.1 — Playback token issuance and validation

**What**: Issue a signed JWT playback token after an entitlement check; provide an edge-validatable endpoint and CDN signed-URL generation.

**Design**:
- `POST /v1/playback/{content_id}/authorize` → calls `entitlement_service.resolve`; if allowed, atomically `INCR streams:{user}` (reject if `> max_concurrent_streams`, reason `device_limit`/`concurrent_limit`), issues JWT `{sub, content_id, device_id, max_quality, exp (token_ttl), jti}` and returns `{playback_token, manifest_url, drm: {...}}`. `manifest_url` is a CDN signed URL.
- `GET /v1/playback/validate?token=...` → sub-50ms validation (signature + jti not revoked in Redis); used by origin/edge. Heartbeat `POST /v1/playback/{session}:heartbeat` refreshes the stream counter TTL; missed heartbeats expire the counter (frees a slot).
- CDN signed URLs via per-provider adapter (CloudFront keypair, Cloudflare token, etc.).

**Testing**:
- `Integration: authorize for entitled user → 200 token + signed manifest_url; counter incremented`
- `Integration: (N+1)th concurrent stream where plan allows N → 403 concurrent_limit, counter not incremented`
- `Unit: validate of valid token → ok; expired/revoked → 401`
- `Integration: heartbeat extends counter TTL; no heartbeat → counter expires, slot freed`
- `Benchmark: validate p95 < 50ms`

#### 4.2 — CENC encryption and key management

**What**: Encrypt CMAF segments once with Common Encryption (ISO/IEC 23001-7, AES-128-CTR), storing content encryption keys wrapped by KMS.

**Design**:
- Packaging step (extends 3.4) optionally encrypts via `shaka-packager` or FFmpeg CENC: generates a 16-byte CEK + key_id, encrypts segments, writes PSSH boxes for each DRM system into the manifests.
- Keys stored in `drm_keys` as `key_value_encrypted BYTEA` (envelope-encrypted by KMS adapter), with `kms_key_arn`, `iv`, `pssh_box`. KMS adapter interface:
```python
class KMS(Protocol):
    async def encrypt(self, plaintext: bytes) -> bytes: ...   # returns wrapped key
    async def decrypt(self, ciphertext: bytes) -> bytes: ...
```
- Follows NIST SP 800-57: keys generated server-side, never logged, rotation via `rotated_at`.

**Testing**:
- `Integration (local KMS): CEK encrypted then decrypted → round-trips; plaintext never persisted (assert column is ciphertext)`
- `Integration (shaka-packager on fixture): encrypted segments + PSSH present in manifest; ffprobe confirms encryption`
- `Unit: key rotation creates new drm_keys row, marks old rotated_at`

#### 4.3 — DRM license broker

**What**: License endpoints that, after entitlement + token validation, return DRM licenses for Widevine and FairPlay (PlayReady stubbed for v1.1), logging every request.

**Design**:
- `POST /v1/drm/{system}/license` (system ∈ widevine|fairplay|playready): validates playback token, re-checks entitlement (cheap, cached), looks up `drm_policies` (security_level, hdcp_required, max_resolution, license/playback duration), unwraps CEK via KMS, and produces a license response per the DRM system's protocol (delegated to a DRM SDK adapter; key-server integration for production).
- Every call writes `drm_license_requests` (granted|denied|error, denial_reason, ip, country) — audit trail and abuse detection.
- Policy maps plan tier → max_resolution + HDCP (e.g., UHD requires Widevine L1 + HDCP).

**Testing**:
- `Integration: entitled request → granted, drm_license_requests logged granted`
- `Integration: revoked token → denied, reason logged`
- `Unit: policy resolution: basic plan → max_resolution=hd; premium → uhd + hdcp_required`
- `Integration (mocked DRM SDK): widevine flow returns a license; unsupported system → 400`

### Definition of Done
Protected content requires a valid token and entitlement to obtain a manifest, segments are CENC-encrypted, and Widevine/FairPlay licenses are brokered and audited. Security review against OWASP A01 passes (no path bypasses entitlement). Validate p95 < 50ms.

---

## Phase 5: Catalog API, Search & Client SDK Surface

### Purpose
Expose the catalog for browse/search/detail and define the standardised client API surface consumed by web/iOS/Android SDKs. After this phase, a client app can authenticate, browse a searchable catalog, and request authorised playback — a complete viewer journey for VOD. Can be developed in parallel with Phase 4.

### Tasks

#### 5.1 — Catalog read API and OpenSearch indexing

**What**: Public catalog endpoints (browse, detail, episodes) and full-text/faceted search backed by OpenSearch.

**Design**:
- Endpoints: `GET /v1/catalog/items` (filter by type, genre, availability for the requester's territory), `GET /v1/catalog/items/{id}` (with seasons/episodes, images, tracks, manifests), `GET /v1/catalog/search?q=&genre=&year=` (OpenSearch), `GET /v1/catalog/search/suggest?q=` (autocomplete).
- Catalog responses are **territory- and entitlement-aware**: only items with an open `content_availability` window for the requester's country are returned; `entitled` boolean computed via the entitlement service (cached).
- An indexer Celery task syncs `content_items` (title, synopsis, cast, genres, tags) into OpenSearch on publish; uses schema.org `VideoObject` field naming for interoperability (per `standards.md`).
- Cursor pagination (`common/pagination.py`).

**Testing**:
- `Integration (OpenSearch testcontainer): publish content → indexed → search by title returns it; unpublished excluded`
- `Integration: catalog for country=US excludes items with no US availability window`
- `Unit: detail response assembles seasons→episodes hierarchy correctly`
- `Integration: suggest returns prefix matches ranked by view_count`

#### 5.2 — Editorial collections and continue-watching rows

**What**: Editorial `collections` (curated rows) plus dynamic rows (continue-watching, new releases) for a home-screen API.

**Design**:
- `GET /v1/catalog/home` returns ordered rows: editorial collections (from `collections`/`collection_items`), `continue_watching` (from `watch_history` where `0 < progress_pct < 95`), `new_releases` (by `publish_at`). Personalised rows are filled by Phase 7.
- CRUD `POST/PATCH /v1/collections` (admin scope).

**Testing**:
- `Integration: user with in-progress title → appears in continue_watching with resume_position`
- `Integration: completed title (progress 100%) → excluded from continue_watching`
- `Unit: home row ordering respects collection sort_order`

#### 5.3 — Client SDK contract and reference web SDK

**What**: A documented, versioned client API contract and a thin TypeScript web SDK wrapping auth, catalog, playback, and analytics calls.

**Design**:
- Generate the TS SDK types from `openapi.json` (openapi-typescript). The web SDK (`sdk/web/`) exposes `auth.login()`, `catalog.home()`, `catalog.search()`, `playback.authorize(contentId)` (returns token + manifest + DRM config), and `analytics.track(event)`.
- Player integration uses hls.js/dash.js + EME for DRM; SDK handles token refresh and heartbeat.
- iOS/Android SDK skeletons created with the same contract (full implementation is backlog).

**Testing**:
- `Unit (TS): SDK auth.login stores token, attaches Bearer header to subsequent calls`
- `E2E (Playwright, headless): login → home → select title → authorize → hls.js loads first segment`
- `Contract: generated SDK types match openapi.json (CI fails on drift)`

### Definition of Done
A headless E2E test completes login → browse → search → authorised playback. `openapi.json` is regenerated and committed; SDK types match. Catalog is territory-aware.

---

## Phase 6: Analytics Pipeline & QoE Monitoring

### Purpose
Ingest real-time playback telemetry, compute QoE/MOS metrics, and produce engagement reporting — the data backbone that feeds recommendations (Phase 7) and the unified analytics differentiator (Phase 8). After this phase, every play/pause/seek/buffer/complete event is captured, aggregated per session, and queryable.

### Tasks

#### 6.1 — Event ingestion API (AsyncAPI-documented)

**What**: High-throughput endpoint for batched playback events written to the partitioned `playback_events` table.

**Design**:
- `POST /v1/analytics/events` accepts a batch `{events: [PlaybackEvent...]}`; PlaybackEvent matches the AsyncAPI 3.0 schema (`event_type ∈ play|pause|resume|seek|buffer_start|buffer_end|quality_change|error|complete|heartbeat`, `position_seconds`, `bitrate_kbps`, `resolution`, `cdn_provider`).
- Events validated (Pydantic), enriched (country from IP, device_type from session), and buffered to Redis Stream, then flushed in batches to `playback_events` (monthly range partitions) by a Celery beat task. This decouples ingest latency from DB write throughput (per Suggestion 1 Con #1).
- `asyncapi.yaml` documents the event channel and schema.

**Testing**:
- `Unit: invalid event_type → 422 naming the field`
- `Integration: batch of 100 events → buffered to Redis Stream, then flushed to correct monthly partition`
- `Integration: events enriched with country_code from IP`
- `Load: 10k events/s sustained without ingest 5xx (buffer absorbs)`

#### 6.2 — QoE session aggregation and MOS estimation

**What**: Aggregate raw events into `qoe_session_metrics`, computing startup time, rebuffer ratio, quality switches, and an ITU-T P.1203-style MOS estimate.

**Design**:
- A rollup task groups events by `session_id`, computing `startup_time_ms` (auth→first play), `total_buffer_seconds`, `buffer_count`, `quality_changes`, `completion_pct`, and `mos_score` via a P.1203-derived parametric model (stalls + quality switches + average bitrate → MOS 1–5).
```python
def estimate_mos(startup_ms:int, rebuffer_ratio:float, switches:int, avg_bitrate:int) -> float:
    # ITU-T P.1203-inspired: penalise stalls heaviest, then switches, then low bitrate
    ...
```

**Testing**:
- `Unit: zero rebuffering, high bitrate → MOS near 5; frequent stalls → MOS < 2.5`
- `Integration: a synthetic session's events roll up to expected qoe_session_metrics`
- `Unit: completion_pct computed from max position / duration`

#### 6.3 — Engagement reporting API and pre-aggregation

**What**: Reporting endpoints (engagement, QoE by dimension, top content) backed by materialized views refreshed on a schedule.

**Design**:
- Materialized views: `mv_daily_content_engagement` (views, watch-time, completion by content/day), `mv_qoe_by_dimension` (MOS, rebuffer by content×device×country×CDN). Refreshed via Celery beat (per Suggestion 1 scaling notes).
- Endpoints: `GET /v1/analytics/content/{id}/engagement`, `GET /v1/analytics/qoe?group_by=device,country`. Admin/analytics scope only.

**Testing**:
- `Integration: refresh MV then query engagement → matches hand-computed totals from seeded events`
- `Integration: qoe?group_by=country returns one row per country with correct MOS`

### Definition of Done
Events ingested at target throughput via the buffer, QoE metrics computed per session, and reporting endpoints return correct aggregates. AsyncAPI spec committed and validated.

---

## Phase 7: Recommendation & Discovery Engine

### Purpose
Deliver the headline differentiator: a plug-and-play recommendation engine (content-based + collaborative filtering + hybrid) with cold-start handling and an A/B testing framework — no external ML platform required. After this phase, personalised rows appear on the home screen and recommendations re-score within an hour of viewing events. Requires Phases 5 and 6.

### Tasks

#### 7.1 — Feature pipeline and content-based model (cold start)

**What**: Build content feature vectors from metadata and serve content-based recommendations, solving cold-start.

**Design**:
- A Celery task builds TF-IDF / multi-hot vectors from genre, cast, tags, duration bucket, maturity — stored as model artifacts (S3) referenced by `recommendation_models` (model_type=`content_based`).
- `recommendation_service.similar(content_id, k)` returns nearest neighbours by cosine similarity. New users (no history) get content-based recs seeded from their first interactions or popular-in-territory.

**Testing**:
- `Unit: two same-genre/same-cast items have higher cosine similarity than unrelated items`
- `Integration: similar(content_id) returns k items excluding the seed, all available in territory`
- `Unit: brand-new user → cold-start path returns popular-in-territory, not empty`

#### 7.2 — Collaborative filtering and hybrid scoring

**What**: Train an implicit-feedback ALS model on watch history/ratings and combine with content-based scores.

**Design**:
- Nightly (and hourly incremental) Celery task trains ALS (`implicit` library) on a user×content interaction matrix weighted by completion_pct and ratings; stores factors as a model artifact. Accuracy metrics (NDCG@k, AUC) recorded in `recommendation_models.accuracy_metrics`.
- Hybrid scorer: `score = α·CF + (1-α)·CB`, α annealing with user history depth (more history → more CF). Retraining latency target < 1 hour (per `research.md`).
- `GET /v1/recommendations?context=home|detail|because_you_watched` returns personalised, territory- and entitlement-aware items.

**Testing**:
- `Integration: train ALS on synthetic interactions → users who co-watch get similar recs`
- `Unit: hybrid α weighting shifts toward CF as history grows`
- `Integration: recommendations exclude already-completed and territory-blocked content`
- `Integration: new viewing event → incremental retrain reflects it within the SLA window (test with shortened interval)`

#### 7.3 — A/B testing framework

**What**: Experiment assignment and variant serving for recommendation algorithms (and reusable for UI/ads/pricing).

**Design**:
- `experiments`, `experiment_variants`, `experiment_assignments` tables. Deterministic hashing assigns a user to a variant by `hash(user_id+experiment_id) % 100 < traffic_pct`, weighted across variants. Recommendation endpoint reads the user's active variant config (e.g., model_id or α).
- Outcomes measured by joining `experiment_assignments` to engagement MVs.

**Testing**:
- `Unit: assignment is deterministic and stable across calls; distribution matches weights over 10k users (±2%)`
- `Integration: variant config (model_id) drives which model serves recs`
- `Integration: results query attributes engagement to variant`

### Definition of Done
Personalised home rows render; cold-start users get sensible recs; ALS retrains within the < 1h SLA; A/B framework assigns deterministically and reports per-variant engagement. Recommendation API is territory/entitlement-aware.

---

## Phase 8: Advertising (SSAI), Live Streaming & Unified Analytics

### Purpose
Add monetisation and live capability: server-side ad insertion (VAST 4.2/VMAP) with SCTE-35 cue markers, live ingest (SRT/RTMP/WHIP) with record-to-VOD, and the unified analytics view that correlates engagement, entitlements, and recommendation quality — a documented gap no incumbent fills. Requires Phases 3, 4, 6.

### Tasks

#### 8.1 — Server-side ad insertion (VAST/VMAP + SCTE-35)

**What**: Stitch ads into the manifest/segments server-side for AVOD tiers, compliant with VAST 4.2 and VMAP, using SCTE-35 cue markers.

**Design**:
- `ad_break_points` define cue positions (`scte35_cue`); `ad_campaigns`/`ad_creatives` hold inventory with JSONB `targeting_rules`.
- At playback authorize for an ad-supported plan, the ad service builds a VMAP timeline, selects creatives by targeting (country, device, content genre), and produces a stitched HLS/DASH manifest with ad segments and `#EXT-X-DATERANGE`/`EventStream` SCTE-35 markers. SSAI proxies tracking beacons → `ad_impressions` (impression, quartiles, complete, click, skip).
- VAST 4.2 XML parsed/validated against golden fixtures.

**Testing**:
- `Unit: VMAP timeline built from ad_break_points; preroll+midroll positions correct`
- `Unit: VAST 4.2 fixture parses; malformed VAST → handled error, playback continues without ad`
- `Integration: ad-supported user gets stitched manifest with ad segments; premium (ad-free) user does not`
- `Integration: quartile beacons → ad_impressions rows with correct event_type`

#### 8.2 — Live ingest, packaging, and record-to-VOD

**What**: Accept live contribution (SRT preferred, RTMP for compatibility, WHIP for WebRTC per RFC 9725) and produce live HLS/DASH with DVR and automatic VOD asset.

**Design**:
- Ingest service exposes SRT/RTMP listeners and a WHIP endpoint; on stream start it creates a `content_items` `live_event` and a rolling CMAF live manifest (LL-HLS partial segments for sub-2s latency). SCTE-35 markers in the stream trigger ad breaks and blackouts.
- On stream end, segments are finalised into a VOD `media_asset` (record-to-VOD) and the live_event transitions to a VOD item.

**Testing**:
- `Integration (ffmpeg pushes SRT to ingest): live manifest updates with new segments; viewer can join`
- `Integration: stream end → VOD asset created and playable`
- `Unit: SCTE-35 in-stream marker → ad break / blackout event emitted`
- `Integration: blackout_rule active for territory → live manifest substitutes/blocks for that territory`

#### 8.3 — Unified analytics correlation

**What**: Cross-domain analytics correlating viewer drop-off with entitlement changes and recommendation variant — the unique differentiator.

**Design**:
- A reporting layer joins `qoe_session_metrics`, `entitlements`/`user_subscriptions` history, and `experiment_assignments` to answer: "Did the recommendation variant change completion rate?", "Does drop-off spike after a tier downgrade or a buffering event?".
- `GET /v1/analytics/correlation?dimension=recommendation_variant|entitlement_change|qoe` returns correlated metrics (e.g., completion by variant; churn vs. average MOS).

**Testing**:
- `Integration: seeded data where variant A has higher completion → correlation report ranks A above B`
- `Integration: users with high rebuffering show higher subsequent cancellation rate in the report`

### Definition of Done
AVOD users receive SSAI-stitched, VAST-tracked manifests; ad-free tiers do not. Live streams ingest via SRT/RTMP/WHIP, support DVR and SCTE-35 ad/blackout, and auto-convert to VOD. Unified correlation reports return correct cross-domain results.

---

## Phase 9: AI-Native Enhancements

### Purpose
Replace heuristics with models, delivering the AI-native advantage from `README.md`: content-aware bitrate prediction, churn prediction, automated captions, and content moderation. These are additive — each upgrades an existing heuristic without changing its interface. Requires Phases 3, 6, 7.

### Tasks

#### 9.1 — Content-aware per-title bitrate prediction

**What**: Replace the Phase-3 heuristic ladder selector with a model predicting optimal bitrates from content features.

**Design**:
- Extract per-scene complexity features (SI/TI, motion vectors, scene-cut density) via FFmpeg; train a regressor (gradient boosting) on historical (features → achieved-quality-at-bitrate) data to predict the minimal bitrate per rung meeting a target VMAF. Exposed behind the existing `select_ladder` interface (drop-in).

**Testing**:
- `Unit: model output respects the select_ladder contract (returns valid EncodingProfile list)`
- `Integration: high-motion content predicts higher bitrates than static content at equal target VMAF`
- `Regression: predicted ladder yields ≤ heuristic file size at equal measured VMAF on fixtures`

#### 9.2 — Churn prediction and proactive QoE

**What**: Flag at-risk viewers from viewing patterns; predict buffering before it happens.

**Design**:
- Churn model (gradient boosting / logistic) trained on engagement + QoE + entitlement features → `churn_risk` score surfaced in analytics and usable for retention experiments. A lightweight online model predicts rebuffer risk from recent throughput trend → playback SDK can pre-shift bitrate.

**Testing**:
- `Unit: declining watch-time + high rebuffering → high churn_risk`
- `Integration: backtest precision/recall on held-out cancellations exceeds baseline`

#### 9.3 — Automated captions and content moderation

**What**: ASR-generated WebVTT captions/translations and CV/NLP moderation for live and VOD.

**Design**:
- Caption task runs ASR → WebVTT (W3C), optional translation, attaching `subtitle_tracks` (is_sdh where applicable). Moderation task samples frames/audio, scores against policy categories, and flags content for review or live cut.

**Testing**:
- `Integration: ASR on fixture audio → valid WebVTT with timed cues; track attached`
- `Unit: WebVTT output validates against the W3C grammar`
- `Integration: flagged frame → moderation event raised; clean content → none`

### Definition of Done
AI ladder selector beats the heuristic on file-size-at-equal-VMAF; churn model beats baseline on backtest; captions generate valid WebVTT; moderation flags planted test content. All models swap in behind existing interfaces with no API changes.

---

## Phase 10: Multi-Tenancy Hardening, White-Label, Cost Transparency & Production Readiness

### Purpose
Make the platform deployable for independent organisations at scale: enforce tenant isolation everywhere, support white-label player config, surface transparent per-title cost breakdowns with budget caps, and complete operational hardening (rate limiting, observability, Helm deploy). Requires all prior phases.

### Tasks

#### 10.1 — Tenant isolation hardening and white-label config

**What**: Audit every query for tenant scoping; add per-tenant white-label configuration.

**Design**:
- Add a CI lint/test that fails if any tenant-scoped repository query omits `tenant_id`. Per-tenant `config` JSONB (already on `tenants`) drives white-label player theming (logo, colours, fonts), custom domains, and feature flags returned by `GET /v1/tenant/config`.
- Optional row-level security (RLS) policies as defence-in-depth.

**Testing**:
- `Integration: user in tenant A cannot read tenant B content/entitlements/analytics (403/empty across all read endpoints)`
- `Static: CI scan finds no tenant-scoped query missing tenant_id`
- `Integration: white-label config returns tenant theming`

#### 10.2 — Cost transparency and per-title budget caps

**What**: Aggregate transcoding/storage/delivery costs per title and enforce budget caps.

**Design**:
- Roll up `transcode_jobs.actual_cost_cents` + storage bytes×rate + CDN bytes×rate into a per-content cost view. `GET /v1/cost/content/{id}` returns the breakdown. A per-title `budget_cents` cap (tenant config) blocks further transcodes/redeliveries when exceeded (the cost-conscious-operator differentiator).

**Testing**:
- `Integration: completed transcodes + delivery metrics → cost breakdown matches sum of components`
- `Integration: exceeding budget cap → new transcode rejected with budget_exceeded`

#### 10.3 — Observability, rate limiting & Helm deployment

**What**: Production hardening: structured logging, metrics, tracing, API rate limiting, and a Helm chart.

**Design**:
- Prometheus metrics (request latency, entitlement-resolve latency, transcode queue depth, ingest event rate); OpenTelemetry tracing; structured JSON logs. Redis-backed rate limiting on auth and ingest endpoints (OWASP REST cheat sheet). Helm chart deploys api, worker(s), and dependencies to Kubernetes; HPA on worker queue depth.

**Testing**:
- `Integration: rate limit on /auth/token → 429 after threshold`
- `Integration: /metrics exposes entitlement and transcode metrics`
- `E2E (kind cluster, smoke): helm install → pods healthy, /healthz green, ingest→transcode→playback works`

### Definition of Done
No cross-tenant data access exists; white-label config drives theming; cost breakdowns and budget caps work; metrics/tracing/rate-limiting in place; Helm chart deploys to a kind cluster and passes the smoke E2E. Full security review against OWASP Top 10:2025 (esp. A01) and the REST cheat sheet.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Data Layer        ─── required by everything
    │
Phase 2: Auth, Subscriptions, Entitlements ─── requires Phase 1
    │
Phase 3: Ingestion, Transcoding, CMAF   ─── requires Phase 1 (uses entitlements at delivery)
    │
    ├── Phase 4: Playback Auth, DRM, Delivery ─── requires Phases 2 + 3
    │
    └── Phase 5: Catalog, Search, SDK         ─── requires Phases 2 + 3 (parallel with Phase 4)
            │
Phase 6: Analytics Pipeline & QoE       ─── requires Phases 4 + 5
    │
Phase 7: Recommendation & Discovery     ─── requires Phases 5 + 6
    │
Phase 8: Ads (SSAI), Live, Unified Analytics ─── requires Phases 3, 4, 6 (8.3 needs 7)
    │
Phase 9: AI-Native Enhancements         ─── requires Phases 3, 6, 7 (tasks independent, parallelisable)
    │
Phase 10: Tenancy Hardening, White-Label, Cost, Prod ─── requires all prior phases
```

**Parallelism opportunities:**
- **Phase 4 and Phase 5** can be developed concurrently once Phases 2 and 3 are complete (DRM/delivery vs. catalog/SDK are independent surfaces).
- Within **Phase 9**, tasks 9.1 (bitrate), 9.2 (churn), and 9.3 (captions/moderation) are fully independent and parallelisable.
- **Phase 8.1 (ads)** and **8.2 (live)** are independent of each other; only 8.3 (unified analytics) depends on Phase 7.

---

## Definition of Done (per phase)

Every phase must satisfy this checklist before it is considered complete:

1. All tasks in the phase implemented.
2. All unit and integration tests pass (`pytest`); coverage on new business logic ≥ 80%.
3. Linting and formatting pass (`ruff check`, `ruff format --check`).
4. Type checking passes (`mypy --strict` on `src/`).
5. Alembic migrations created and `upgrade head` / `downgrade` round-trip cleanly on a fresh DB.
6. Docker build succeeds; `docker-compose up` boots the full stack including the new components.
7. The phase's headline capability works end-to-end (per its phase-level Definition of Done).
8. New config options documented in `README.md` / `.env.example`.
9. New REST endpoints appear in the regenerated `openapi.json` (committed); new event channels appear in `asyncapi.yaml`.
10. Security-sensitive phases (2, 4, 10) audited against the OWASP REST Security Cheat Sheet and OWASP Top 10:2025 A01 (Broken Access Control).
11. No cross-tenant data leakage (tenant-scoping test passes).
```

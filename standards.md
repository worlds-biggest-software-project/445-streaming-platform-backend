# Standards & API Reference

> Project: Streaming Platform Backend · Candidate #445 · Generated: 2026-05-07

---

## Industry Standards & Specifications

### ISO / IEC Standards

**ISO/IEC 23009-1 — MPEG-DASH (Dynamic Adaptive Streaming over HTTP)**
- URL: https://www.iso.org/standard/83314.html
- The only ISO-ratified adaptive bitrate streaming standard. Defines the Media Presentation Description (MPD) manifest format and segment structures for codec-agnostic adaptive delivery over standard HTTP infrastructure. Ratified 2012, most recent revision 2022. Used by Netflix, YouTube, and the vast majority of broadcast-grade streaming platforms worldwide.

**ISO/IEC 23001-7 — Common Encryption (CENC)**
- URL: https://www.iso.org/standard/84637.html
- Defines a common encryption scheme for MPEG media containers, enabling a single encrypted file to be decrypted by multiple DRM systems (Widevine, PlayReady, FairPlay). Reduces storage costs significantly compared to system-specific encryption. Supports AES-128-CTR and AES-128-CBC cipher modes.

**ISO/IEC 23000-19 — Common Media Application Format (CMAF)**
- URL: https://www.iso.org/standard/85623.html
- Defines a unified media container (fragmented MP4/fMP4) that can be used as the segment format for both HLS and MPEG-DASH manifests. The 2025/2026 industry consensus is to encode once into CMAF and serve both HLS (M3U8) and DASH (MPD) manifests from the same segment store. Recognised with a Technical Emmy Award in 2025.

**ISO/IEC 14496-12 — ISOBMFF (ISO Base Media File Format)**
- URL: https://www.iso.org/standard/83102.html
- The container format underlying MP4, CMAF, and fragmented segments used in adaptive streaming. Understanding ISOBMFF is fundamental to implementing a custom packager or origin server.

---

### IETF / W3C Standards

**RFC 8216 — HTTP Live Streaming (HLS)**
- URL: https://datatracker.ietf.org/doc/html/rfc8216
- Apple's HLS specification, formalised as an IETF Informational RFC in 2017. Defines the M3U8 playlist format, segment naming, encryption, and variant stream selection for adaptive delivery. Remains the default delivery protocol for Apple device targets. The Low-Latency HLS (LL-HLS) extension (draft-pantos-hls-rfc8216bis) reduces glass-to-glass latency to under 2 seconds.

**RFC 9725 — WebRTC-HTTP Ingestion Protocol (WHIP)**
- URL: https://datatracker.ietf.org/doc/rfc9725/
- Published March 2025. Standardises how a WebRTC-based encoder or broadcaster sends a live stream to an ingest server over HTTP using an SDP offer/answer exchange. Eliminates the need for custom WebRTC signalling and makes WebRTC ingest interoperable across platforms and hardware encoders.

**draft-ietf-wish-whep — WebRTC-HTTP Egress Protocol (WHEP)**
- URL: https://datatracker.ietf.org/doc/draft-ietf-wish-whep/
- Internet Draft (2024–2026). Companion to WHIP; standardises WebRTC-based playback from an origin or CDN over HTTP. Together, WHIP and WHEP enable a fully standardised sub-second latency end-to-end pipeline.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- The standard for compact, URL-safe claims representation used for playback authorisation tokens and API authentication. Entitlement token validation at the CDN edge typically relies on signed JWTs. Short-lived tokens (15–60 minutes) with refresh token rotation are the industry security baseline.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The standard authorization framework used for API access control in streaming platform backends. All major streaming APIs (Twitch, YouTube, Mux, Cloudflare Stream) use OAuth 2.0 for developer and user-facing authentication.

**RFC 7235 — HTTP/1.1 Authentication**
- URL: https://datatracker.ietf.org/doc/html/rfc7235
- Defines the Bearer token authentication scheme used extensively in streaming platform REST APIs.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1**
- URL: https://spec.openapis.org/oas/v3.1.0
- The de-facto standard for documenting REST APIs. Major streaming infrastructure providers (Wowza, Mux, Cloudflare Stream, AWS MediaServices) publish OpenAPI-compatible API references. A streaming platform backend should expose its catalog, entitlement, and analytics APIs via an OpenAPI 3.1 spec.

**AsyncAPI 3.0**
- URL: https://www.asyncapi.com/docs/reference/specification/v3.0.0
- Equivalent to OpenAPI for event-driven and streaming APIs (Kafka, AMQP, WebSocket, SSE). Relevant for documenting the analytics event pipeline and real-time entitlement/notification streams. The streaming analytics event schema (play, pause, seek, buffer, complete) should be specified in AsyncAPI.

**VAST 4.x / VMAP — Video Ad Serving Template / Video Multiple Ad Playlist**
- URL: https://iabtechlab.com/standards/vast/ and https://iabtechlab.com/standards/vmap/
- IAB Tech Lab standards for server-side ad insertion (SSAI). VAST 4.2 is the current version, defining the XML schema for ad pods, companion ads, and verification. VMAP defines ad break scheduling within a video timeline. Any ad-supported streaming tier must implement VAST 4.x compliance.

**SCTE-35 (ANSI/SCTE 35)**
- URL: https://www.scte.org/standards/library/catalog/
- SCTE-35 defines in-stream cue markers for digital video that signal ad break opportunities, program transitions, and content substitutions within MPEG transport streams, HLS (`EXT-X-CUE-OUT`/`EXT-X-DATERANGE`), and MPEG-DASH (`EventStream`). Essential for dynamic ad insertion and regional blackout enforcement in live streams.

**SCTE-224 — Event Scheduling and Notification Interface (ESNI)**
- URL: https://account.scte.org/standards/library/catalog/
- API standard for scheduling content distribution events, blackouts, and ad replacements. Received a Technology & Engineering Emmy Award in 2022. Relevant to enterprise and broadcast-grade streaming backends.

**WebVTT (W3C)**
- URL: https://www.w3.org/TR/webvtt1/
- W3C Recommendation for Web Video Text Tracks — the standard format for closed captions, subtitles, and chapter markers delivered alongside HLS and DASH streams. Any platform supporting accessibility must generate WebVTT tracks.

---

### Security & Authentication Standards

**OWASP REST Security Cheat Sheet**
- URL: https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
- Covers HTTPS enforcement, input validation, JWT handling, rate limiting, and CORS configuration for REST APIs. The streaming backend API surface should be audited against this checklist.

**OWASP Top 10:2025 — A01 Broken Access Control**
- URL: https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/
- The most prevalent web application security risk, directly relevant to entitlement enforcement: incorrectly implemented access control can allow unauthenticated users to access protected streams.

**OpenID Connect 1.0 (OIDC)**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer on top of OAuth 2.0, used for user authentication in streaming platforms. Enables SSO across web, mobile, and connected device clients.

**NIST SP 800-57 — Key Management Recommendations**
- URL: https://csrc.nist.gov/publications/detail/sp/800-57-part-1/rev-5/final
- DRM key management and content encryption key (CEK) lifecycle management should follow NIST SP 800-57 guidance for key generation, storage, rotation, and revocation.

**AES-128 / AES-256 Encryption (FIPS 197)**
- URL: https://csrc.nist.gov/publications/detail/fips/197/final
- The symmetric encryption algorithm used in HLS segment encryption, CMAF/CENC content protection, and SRT transport encryption. FIPS 197 compliance is required for government and regulated-sector streaming deployments.

---

### Transport Protocol Standards

**SRT (Secure Reliable Transport) Protocol — IETF Internet Draft**
- URL: https://haivision.github.io/srt-rfc/draft-sharabayko-srt.html / https://github.com/Haivision/srt
- Open source (MPL-2.0) UDP-based transport protocol optimised for low-latency live video ingest over unpredictable networks. Provides built-in AES-128/256 encryption, ARQ packet recovery, and jitter buffering. Has 600+ member organisations in the SRT Alliance including AWS, Cloudflare, Google, Microsoft, and YouTube. The preferred modern replacement for RTMP as a contribution protocol.

**RTMP — Real-Time Messaging Protocol**
- URL: https://rtmp.veriskope.com/docs/spec/ (community spec)
- Despite being deprecated by Adobe, RTMP remains the most widely supported live ingest protocol in hardware and software encoders (OBS, Wirecast, ATEM). All major streaming platforms continue to support RTMP ingest for backward compatibility, though SRT and WHIP are the recommended replacements.

**RTSP 2.0 — Real Time Streaming Protocol (RFC 7826)**
- URL: https://datatracker.ietf.org/doc/html/rfc7826
- The standard protocol for controlling IP camera streams and professional AV equipment. Relevant for streaming platforms that ingest from surveillance, broadcast, or enterprise AV sources.

**WebRTC (W3C / IETF)**
- URL: https://www.w3.org/TR/webrtc/ and https://datatracker.ietf.org/wg/rtcweb/
- W3C API and IETF protocol suite for browser-native real-time audio/video. Uses DTLS-SRTP for encrypted media transport. The delivery mechanism for sub-1-second latency use cases; paired with WHIP/WHEP for standardised ingest/egress.

---

### Quality of Experience Standards

**ITU-T P.1203 — Parametric Bitstream-Based Quality Assessment for ABR Streaming**
- URL: https://www.itu.int/rec/T-REC-P.1203/
- The first ITU-T standardised QoE model for HTTP Adaptive Streaming. Predicts Mean Opinion Score (MOS) from bitstream-level parameters including stalling events, quality switches, and coding artifacts. Used to benchmark streaming quality against objective human-perception thresholds.

**ITU-T P.940 (2025) — Parametric QoE for Videotelephony**
- URL: https://www.itu.int/rec/T-REC-P.940/
- March 2025 recommendation covering multi-dimensional QoE monitoring including video quality, audio quality, and synchronisation. Applicable to interactive and low-latency streaming use cases.

---

## Similar Products — Developer Documentation & APIs

### Mux Video
- **Description:** Developer-first API platform for live and on-demand video. Handles ingest (RTMP/SRT), real-time transcoding, multi-CDN delivery (HLS), per-title AI encoding optimisation, and QoE analytics in a single API surface. Used by Spotify Greenroom, Linear, and thousands of product teams.
- **API Documentation:** https://docs.mux.com/api-reference
- **SDKs/Libraries:** Node.js, Python, Go, Ruby, Elixir (server-side); React, iOS (Swift), Android (Kotlin) player components
- **Developer Guide:** https://docs.mux.com/guides/video
- **Standards:** REST/JSON, OpenAPI-compatible, HLS delivery, RTMP/SRT ingest, WHIP ingest (beta)
- **Authentication:** HTTP Basic Auth with API key/secret; playback tokens are signed JWTs

### Cloudflare Stream
- **Description:** Serverless live and on-demand video platform tightly integrated with Cloudflare's global edge network. Bundles upload, encoding, storage, delivery, and a JavaScript player in one per-minute-billed API. Supports WebRTC ingest/egress via WHIP/WHEP (built on Cloudflare Calls/Realtime).
- **API Documentation:** https://developers.cloudflare.com/stream/
- **SDKs/Libraries:** JavaScript SDK for player control; REST API directly consumable from any HTTP client
- **Developer Guide:** https://developers.cloudflare.com/stream/get-started/
- **Standards:** REST/JSON, HLS/DASH delivery, RTMP ingest, WHIP/WHEP (beta/migration)
- **Authentication:** Cloudflare API token (Bearer); signed URL tokens for protected playback

### AWS Elemental Media Services
- **Description:** Suite of cloud-native media processing services: MediaLive (live encoding), MediaConvert (VOD transcoding), MediaPackage (just-in-time packaging/origination), MediaStore (origin storage), and IVS (Interactive Video Service for ultra-low-latency). The dominant infrastructure layer for large-scale streaming deployments.
- **API Documentation:** https://docs.aws.amazon.com/mediaservices/ (per-service API references)
- **SDKs/Libraries:** AWS SDK for all major languages (JavaScript/Node, Python/boto3, Java, Go, .NET, Ruby, PHP)
- **Developer Guide:** https://docs.aws.amazon.com/medialive/latest/ug/what-is.html
- **Standards:** REST/JSON (AWS Signature v4 auth), RTMP/RTP/SRT ingest, HLS/CMAF/DASH output, Widevine/PlayReady/FairPlay DRM, SCTE-35 support
- **Authentication:** AWS IAM (SigV4); signed CloudFront URLs for CDN-protected delivery

### Twitch Helix API
- **Description:** The official Twitch developer API for accessing live stream data, channel information, VOD clips, subscriptions, and chat. Provides entitlement-adjacent endpoints (subscription status, bits, channel point redemptions) relevant to streaming platform entitlement design patterns.
- **API Documentation:** https://dev.twitch.tv/docs/api/
- **SDKs/Libraries:** No official SDK; community wrappers available in most languages (Twitch4J for Java, twitchio for Python)
- **Developer Guide:** https://dev.twitch.tv/docs/api/guide
- **Standards:** REST/JSON; internal GraphQL API (not officially documented); EventSub for webhooks
- **Authentication:** OAuth 2.0 (Authorization Code, Client Credentials, Device flows)

### YouTube Data API v3 / Live Streaming API
- **Description:** Google's API for YouTube platform integration: video upload, metadata management, live broadcast scheduling, stream key management, and broadcast state transitions. The Live Streaming API manages `liveBroadcast` and `liveStream` resources. Provides design reference for broadcast lifecycle management.
- **API Documentation:** https://developers.google.com/youtube/v3/docs and https://developers.google.com/youtube/v3/live/docs
- **SDKs/Libraries:** Google API Client Libraries (Python, Java, JavaScript, Go, .NET, Ruby, PHP); community clients in most languages
- **Developer Guide:** https://developers.google.com/youtube/v3/live/getting-started
- **Standards:** REST/JSON; OpenAPI-compatible discovery document
- **Authentication:** OAuth 2.0 (user-delegated scopes); API Key for read-only public data

### Wowza Streaming Engine / Wowza Video
- **Description:** Long-standing media server software (Wowza Streaming Engine) and managed cloud service (Wowza Video). Provides RTMP/SRT/RTSP ingest, HLS/DASH output, low-latency WebRTC playback, SCTE-35 ad marker insertion, and DVR functionality. Widely used in broadcast and enterprise streaming.
- **API Documentation:** https://www.wowza.com/docs/wowza-streaming-engine-rest-api and https://www.wowza.com/docs/wowza-video-rest-api
- **SDKs/Libraries:** REST API (Swagger-documented); Java-based module SDK for Streaming Engine customisation; JavaScript player SDK
- **Developer Guide:** https://developer.wowza.com/
- **Standards:** REST/JSON (Swagger/OpenAPI), RTMP/SRT/RTSP/WebRTC ingest, HLS/DASH/CMAF output, SCTE-35, SMIL
- **Authentication:** HTTP Basic Auth (Streaming Engine); API key / Bearer token (Wowza Video cloud)

### Ant Media Server
- **Description:** Open-source (GPL-3.0 community / commercial enterprise) scalable live streaming server supporting RTMP, WebRTC (WHIP/WHEP), HLS, DASH, and SRT. Notable for supporting ultra-low-latency WebRTC playback to 10,000+ concurrent viewers via a scalable cluster architecture. Strong REST API and JavaScript/Android/iOS SDKs.
- **API Documentation:** https://antmedia.io/docs/rest-api-guide/
- **SDKs/Libraries:** JavaScript SDK, Android SDK, iOS SDK, Flutter SDK
- **Developer Guide:** https://antmedia.io/docs/
- **Standards:** REST/JSON (Swagger), RTMP/SRT/RTSP/WHIP/WHEP ingest, HLS/DASH/WebRTC delivery
- **Authentication:** JWT-based API security; signed stream tokens for playback

---

## Notes

**Emerging and evolving areas:**

- **Low-Latency HLS (LL-HLS):** Apple's extension to RFC 8216 reducing HLS latency to under 2 seconds via partial segments and blocking playlist reload. The spec continues to evolve (draft-pantos-hls-rfc8216bis); implementations are maturing across CDNs but full ecosystem support is still in progress.

- **WHEP standardisation:** As of mid-2026, WHEP remains an IETF Internet Draft rather than a published RFC. Implementations exist (Cloudflare Stream, Ant Media Server, Janus) but the spec may see minor changes before finalisation. Production use should track the IETF WISH working group.

- **AI-driven per-title encoding:** No formal standard exists yet; Netflix, Mux, and AWS MediaConvert each implement proprietary per-title encoding optimisation algorithms. The MPEG group (ISO/IEC JTC 1/SC 29) is exploring standardising encoding complexity metadata to enable interoperable per-title decisions.

- **Recommendation system APIs:** There is no industry standard API or data model for streaming content recommendation. Each platform implements proprietary feature stores and model-serving APIs. The closest approximation is the Linked Data / schema.org vocabulary for content metadata (https://schema.org/VideoObject) which enables structured catalog interoperability.

- **Subscription/entitlement management:** No ISO or IETF standard governs subscription lifecycle APIs. SCTE-224 addresses broadcast event scheduling, but subscription tiers, trial windows, and device limits are implemented via proprietary APIs. Emerging IAB and CableLabs work may produce guidance but no ratified standard exists as of 2026.

CORE_RISKS:
- Protocol breakage: replacing SockJS/STOMP with raw WebSocket changes semantics (subscribe/send, receipts/acks, heartbeats), risking subtle client regressions.
- Auth via `?token` leaks: query strings get logged by proxies and can appear in Referer; token replay/exposure risk without short TTL/rotation.
- Infra compatibility: LB/proxy WS timeouts, lack of pings, or missing sticky sessions can drop connections or misroute rooms.
- Delivery semantics drift: ordering, duplicates, and at-most-once vs. prior STOMP ack/receipt expectations may change.
- Backpressure/slow consumers: unbounded server buffers can exhaust memory; unclear drop/disconnect policy.
- REST “unchanged” ambiguity: mismatched JSON shapes, status codes, date formats, pagination, and CORS could break clients.
- Feature parity gaps: presence/typing/read-receipts/reconnect behavior may degrade if not re-specified.
- Security hardening gaps: origin checks, rate limiting, input validation, and DoS controls may be weaker after the rewrite.

MISSING_REQUIREMENTS:
- REST contract source-of-truth: OpenAPI/JSON Schemas, exact status codes, error bodies, pagination/filtering/sorting semantics, date/time formats.
- WS schema and versioning: message types, fields, server errors, envelope format, backward/forward compatibility strategy.
- Auth details: token type (JWT?), how issued/refreshed/revoked, expiry/clock skew, how conveyed (query vs cookie vs `Sec-WebSocket-Protocol`), audience/issuer/JWKS.
- Rooms/channels: identifiers, permissions, membership lifecycle, max sizes, cross-room messaging rules.
- Persistence/history: which messages are durable, retention limits, history fetch API, dedupe keys/idempotency, server timestamps/time zones.
- Reconnect/resume: retry/backoff, last-seen cursor or sequence for catch-up, handling missed messages.
- Presence/typing/receipts: definitions, timeouts, reconciliation across reconnect, last-seen semantics.
- Scale plan: single-node vs cluster, fanout backbone (Redis/NATS/Kafka), need for sticky sessions, shard strategy.
- Observability/SLOs: latency/throughput/error targets, metrics/logs/traces, dashboards/alerts.
- Nonfunctionals: peak concurrent connections, msgs/sec, message size limits, attachments policy, compliance constraints (PII/GDPR/retention).

TECHNICAL_GAPS:
- Go stack choices: HTTP router (chi/gin/fiber) and WS lib (nhooyr vs gorilla/websocket) with rationale; TLS termination and HTTP/1.1 vs HTTP/2 handling.
- Auth/JWT verification: JWKS fetch/cache, `kid` rotation, audience checks, clock skew, failure modes; origin/CORS policy for WS handshake.
- Connection lifecycle: ping/pong interval, read/write deadlines, bounded queues, slow-client handling, close codes and server-driven disconnect reasons.
- Ordering/idempotency: per-room sequencing, server-assigned IDs/timestamps, dedupe strategy on client and server.
- Horizontal scaling: room membership distribution, presence store, fanout via Redis/NATS, avoiding in-memory coupling and sticky sessions.
- Rate limiting/abuse: per-conn inbound/outbound limits, per-user/IP quotas, global backpressure/load shedding.
- REST parity validation: contract tests, golden responses, compatibility suite in CI; error/code mapping.
- Deployment: reverse proxy/LB config for WS (timeouts/keepalive), blue/green or shadow deployment, graceful shutdown, health probes.

ALTERNATIVE_DIRECTIONS:
- Strangler pattern: ship Go WS service first, keep Java REST as-is; later port REST endpoint-by-endpoint behind a gateway with contract tests.
- Dual-protocol transition: temporarily support both STOMP-over-WS and native WS in Go to de-risk frontend rollout; deprecate STOMP with telemetry.
- Client adapter: introduce a lightweight JS shim exposing current STOMP-like API but using native WS/JSON under the hood to minimize app code changes.
- Gateway fronting: terminate WS and REST at an API gateway (auth, CORS, rate limits) and route WS to Go and REST to Java for clean separation.
- Pub/sub backbone early: adopt Redis/NATS for fanout/presence now to ensure horizontal scalability and simplify future features.

QUESTIONS_FOR_USER:
- Can we run both STOMP and native WS during a transition? Any deadline to remove STOMP?
- What is the canonical REST contract (OpenAPI/collection), and must responses/errors/date formats match exactly?
- What auth token do clients have today? Are we allowed to avoid `?token` (prefer cookie or `Sec-WebSocket-Protocol`)? Any constraints?
- Which realtime features must be preserved (presence, typing, receipts), and what delivery/ordering guarantees are expected?
- Are messages persisted and must clients fetch history/catch up after reconnect? What retention/size limits apply?
- Scale targets: peak concurrent connections, rooms, messages/sec; deployment environment (k8s, LB/proxy details, timeouts).
- Do any clients rely on SockJS fallbacks/older browsers we still need to support?

CANDIDATE_CRITERIA:
- Exact REST parity proven by contract tests; minimal, well-scoped frontend changes for WS.
- Clear, versioned WS schema and robust auth flow; documented heartbeat, reconnect, and error handling.
- Safe-by-default runtime: origin checks, quotas/rate limits, bounded buffers, slow-client strategy.
- Horizontally scalable design using a shared pub/sub and presence store; no sticky-session dependency.
- Migration-friendly rollout: dual endpoints or adapter, canary/shadow testing, telemetry to decide cutover.
- Operational readiness: graceful shutdown, health probes, structured logs/traces, metrics/dashboards, reproducible local env and CI.

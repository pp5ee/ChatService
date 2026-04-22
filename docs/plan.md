# Go Migration Plan: Spring Chat Backend → Go (Minimal Frontend Change)

## Goal Description
Rewrite the Java/Spring chat backend in Go while keeping REST contracts, payloads, and port (8080) unchanged. Replace SockJS/STOMP with a native WebSocket endpoint at ws(s)://<host:8080>/chat using a query parameter token (?token=...), permitting only the minimal frontend change required to swap the real‑time layer. Continue using PostgreSQL with schema managed by Go migrations; preserve business semantics (users/chats/messages/memberships).

## Acceptance Criteria

Following TDD philosophy, each criterion includes positive and negative tests for deterministic verification.

- AC-1: REST contract parity with legacy backend
  - Positive Tests (expected to PASS):
    - POST /users with valid body {login,password,age,name} creates a user and returns success with defined response schema
    - POST /login with valid credentials returns Auth-Token in response (header or documented field) exactly as legacy contract
    - GET /users returns the expected fields for each user and excludes sensitive fields
    - GET /chats returns the same shape and semantics as legacy
    - GET /chats/{id}/messages returns messages for authorized member with default pagination behavior
  - Negative Tests (expected to FAIL):
    - POST /users with missing required fields returns validation error with consistent error schema
    - POST /login with wrong credentials does not return a token and returns 401 with error schema
    - GET /users includes no password_hash/token fields (assert absence)
    - GET /chats/{id}/messages by non‑member returns 403

- AC-1.1: Error model consistency
  - Positive: Each REST failure returns a consistent JSON error structure {code,message} and appropriate HTTP status
  - Negative: No endpoint returns stack traces or internal details in responses

- AC-2: Authentication and authorization semantics
  - Positive Tests:
    - Authenticated requests with valid Auth-Token access protected REST endpoints
    - Join/send/fetch for a chat is permitted only when the user is a member; joining via POST /chats/{id}/users enables subsequent actions
  - Negative Tests:
    - Requests lacking Auth-Token to protected endpoints return 401
    - Sending messages to a chat without membership returns 403

- AC-3: WebSocket protocol and auth
  - Positive Tests:
    - WS connects at /chat with a valid ?token=... and receives an ack or first heartbeat from server
    - Client send {"type":"subscribe","chatId":X} results in receiving subsequent broadcasts for that chat
    - Client send {"type":"message","chatId":X,"text":"..."} by a member persists the message and broadcasts {"type":"message",...}
  - Negative Tests:
    - WS connect without token or with invalid token is rejected with close code and no broadcast access
    - Subscribe or send to a chat the user is not a member of returns an error message {"type":"error","code":"forbidden"}

- AC-3.1: Backpressure and heartbeat
  - Positive: The server enforces a per-connection send buffer policy (documented) and emits heartbeats/pings at a documented interval
  - Negative: Slow clients do not cause unbounded memory growth; policy triggers drops or disconnects with an explicit close code

- AC-4: Broadcast-after-commit semantics
  - Positive Tests:
    - A message is broadcast only after the DB transaction commits; listeners never see messages that later roll back
  - Negative Tests:
    - Crashing between persist and broadcast does not result in duplicate or lost messages across restarts (validated with fault injection)

- AC-5: Message retrieval pagination and limits
  - Positive Tests:
    - GET /chats/{id}/messages supports limit and a cursor (sinceId or sinceTs) with documented defaults and max limits
  - Negative Tests:
    - Requests exceeding max limit are clamped or return validation error per spec

- AC-6: Security and privacy controls
  - Positive Tests:
    - No sensitive fields (password_hash, token) appear in any responses
    - All WS and REST requests accept only over TLS in production; Origin check is enforced for WS
  - Negative Tests:
    - Attempted XSS via message text is safely encoded in clients (server does not inject HTML); server returns plain text JSON

- AC-7: Token lifecycle policy
  - Positive Tests:
    - Token TTL and reuse policy enforced as documented (e.g., fixed TTL with re-login refresh)
    - Logout invalidates token and subsequent requests are rejected
  - Negative Tests:
    - Expired or revoked tokens cannot authenticate REST or WS

- AC-8: Observability and operations
  - Positive Tests:
    - Structured logs redact tokens; metrics cover WS connections, send buffer drops, publish latency; basic traces exist for message flow
  - Negative Tests:
    - Tokens are never logged in URLs or headers in application logs

- AC-9: Performance envelopes
  - Positive Tests:
    - REST endpoints and WS publish meet agreed P50/P95 latency thresholds under target load
  - Negative Tests:
    - Load beyond configured thresholds triggers backpressure/disconnects per policy rather than memory exhaustion

- AC-10: Tests and parity verification
  - Positive Tests:
    - Contract tests verify parity for REST schemas and status codes vs. Java baseline
    - WS integration tests verify subscribe/send/broadcast and auth paths
  - Negative Tests:
    - Tests fail when any endpoint deviates from expected contract or when WS emits before commit

## Path Boundaries

Path boundaries define the acceptable range of implementation quality and choices.

### Upper Bound (Maximum Acceptable Scope)
A Go service with REST parity and a robust WS subsystem supporting broadcast-after-commit via an outbox pattern, Redis (or NATS) for multi-node fanout, defined backpressure policy, structured logging/metrics, and automated contract + load tests. Deployment includes reverse proxy WS upgrade config and TLS enforcement.

### Lower Bound (Minimum Acceptable Scope)
A single-node Go service that preserves all REST contracts, implements the WS protocol at /chat with token query auth and membership enforcement, persists messages to PostgreSQL, and broadcasts after a successful commit using an in-process hub with documented backpressure. Basic metrics and redaction in logs are present.

### Allowed Choices
- Can use: Gin or Fiber for HTTP routing; sqlx or GORM for data access; bcrypt for password hashing; golang-migrate for schema; in-process WS hub initially; Redis/NATS optional for scaling; structured logging (zerolog/logrus), Prometheus metrics
- Cannot use: Logging of tokens (headers, URLs) in plaintext; emitting messages before commit; bypassing membership checks; exposing password_hash/token in any API

> **Note on Deterministic Designs**: The draft fixes WS endpoint, JSON message shapes, and auth via query token for WS. These choices are binding; REST contracts remain unchanged.

## Feasibility Hints and Suggestions

### Conceptual Approach
- Project layout: cmd/server/main.go; internal/http (REST handlers, router); internal/ws (hub, connection); internal/auth (token validation); internal/store (repositories); migrations/*.sql
- Auth: REST reads Auth-Token header for protected routes; WS validates ?token=... on Connect with origin check
- Persistence: Define users, chats, chat_user, message tables via migrations with indexes and FKs; enforce uniqueness on users.login
- WS flow: On subscribe, verify membership then register connection to chat topic; on message, authorize, persist in a transaction, then publish to subscribers after commit
- Backpressure: Per-connection buffered channel with max N; on overflow, drop oldest or disconnect with close code; document policy
- Reliability: Consider outbox pattern for future multi-node; initially, ensure publish happens after commit using a transactional boundary in code

### Relevant References
- internal/http/handlers/*.go — REST endpoints matching legacy routes
- internal/ws/hub.go — subscription routing and broadcast
- internal/auth/tokens.go — token validation and lifecycle
- migrations/*.sql — schema management
- cmd/server/main.go — wiring and configuration

## Dependencies and Sequence

### Milestones
1. Foundation: Go skeleton + schema
   - Phase A: Initialize Go module, router, config; add migrations for users/chats/message/chat_user with indexes and FKs
   - Phase B: Implement token store and bcrypt-based login/token issuance
2. REST Parity: Users, Chats, Messages
   - Step 1: Implement POST /users, POST /login, GET /users (field whitelist), GET /chats
   - Step 2: Implement POST /chats, POST /chats/{id}/users with membership checks
   - Step 3: Implement GET/POST /chats/{id}/messages with pagination and auth
3. WebSocket: Protocol and Auth
   - Step 1: Implement /chat WS endpoint; validate ?token; origin checks; heartbeats
   - Step 2: Implement subscribe/message flow with membership enforcement and broadcast-after-commit
   - Step 3: Backpressure policy and close codes; client guidance
4. Observability & Ops
   - Phase A: Structured logging with token redaction; metrics for connections, drops, latencies
   - Phase B: Reverse proxy config for WS upgrades; TLS/wss in non-dev; CORS/Origin policies
5. Validation
   - Phase A: Contract tests vs legacy; WS integration tests; load tests to target envelopes
   - Phase B: Cutover plan and rollback procedures

<Describe relative dependencies between components, not time estimates>

## Task Breakdown

Each task must include exactly one routing tag:
- `coding`: implemented by Claude
- `analyze`: executed via Codex (`/humanize:ask-codex`)

| Task ID | Description | Target AC | Tag (`coding`/`analyze`) | Depends On |
|---------|-------------|-----------|----------------------------|------------|
| task1 | Initialize Go project structure and config wiring | AC-2, AC-10 | coding | - |
| task2 | Write DB migrations for users/chats/chat_user/message with indexes/FKs | AC-5, AC-10 | coding | task1 |
| task3 | Implement POST /users and POST /login with bcrypt and token issuance | AC-1, AC-2, AC-7 | coding | task2 |
| task4 | Implement GET /users (field whitelist) and GET /chats | AC-1, AC-6 | coding | task3 |
| task5 | Implement POST /chats and POST /chats/{id}/users (membership) | AC-1, AC-2 | coding | task4 |
| task6 | Implement GET/POST /chats/{id}/messages with pagination | AC-1, AC-5 | coding | task5 |
| task7 | Implement WS /chat endpoint, auth via ?token, heartbeat | AC-3 | coding | task3 |
| task8 | Implement WS subscribe/message handling with broadcast-after-commit | AC-3, AC-4 | coding | task7, task6 |
| task9 | Enforce backpressure policy and close codes | AC-3.1, AC-9 | coding | task8 |
| task10 | Add structured logging, token redaction, metrics | AC-8 | coding | task1 |
| task11 | Write contract, integration, and load tests | AC-10 | coding | tasks 3–10 |
| task12 | Draft reverse proxy WS upgrade and TLS guidance | AC-8, AC-9 | analyze | task10 |

## Claude-Codex Deliberation

### Agreements
- Maintain REST contract parity and port 8080
- Use native WebSocket at /chat with minimal frontend change limited to the real‑time layer
- Continue PostgreSQL with Go migrations; preserve business semantics

### Resolved Disagreements
- WS auth mechanism: Codex recommended cookie-based auth for better secrecy; the draft fixes query parameter token for WS to minimize FE change. Resolution: proceed with query token per draft, with strict token redaction and TLS enforcement; revisit cookies in a future hardening milestone.

### Convergence Status
- Final Status: `partially_converged` (direct mode; single Codex-style review performed, no iterative rounds)

## Pending User Decisions

- DEC-1: Token TTL and rotation policy
  - Claude Position: Fixed TTL (e.g., 24h) with re-login to refresh; revoke on logout
  - Codex Position: Needs explicit policy to bound replay risk
  - Tradeoff Summary: Short TTL improves security but increases re-auth frequency
  - Decision Status: `PENDING`
- DEC-2: Concurrent sessions per user
  - Claude Position: Allow multiple or cap at N; invalidate oldest on new login
  - Codex Position: Prefer cap or single-session for simplicity
  - Tradeoff Summary: Convenience vs. attack surface and complexity
  - Decision Status: `PENDING`
- DEC-3: GET /users exposure policy
  - Claude Position: Return only non-sensitive fields (id, login, age, user_name)
  - Codex Position: Risks of data leakage if unconstrained
  - Tradeoff Summary: Transparency vs. privacy; scope fields explicitly
  - Decision Status: `PENDING`
- DEC-4: Message pagination mode
  - Claude Position: limit + sinceId cursor with defaults (e.g., 50 default, 200 max)
  - Codex Position: Any deterministic cursor; must avoid unbounded queries
  - Tradeoff Summary: Simplicity vs. flexibility
  - Decision Status: `PENDING`
- DEC-5: Slow-client WS policy
  - Claude Position: Drop oldest with warning, then disconnect on sustained overflow
  - Codex Position: Disconnect early to protect server
  - Tradeoff Summary: Continuity vs. resource safety
  - Decision Status: `PENDING`
- DEC-6: Day‑one scaling expectation
  - Claude Position: Single-node acceptable if documented path to Redis/NATS
  - Codex Position: Choose backbone now if immediate scale required
  - Tradeoff Summary: Speed vs. complexity
  - Decision Status: `PENDING`
- DEC-7: Enforce wss:// in all non-dev environments
  - Claude Position: Yes; mandatory TLS in staging/prod
  - Codex Position: Agrees; necessary to mitigate token leakage
  - Tradeoff Summary: Security vs. local convenience
  - Decision Status: `PENDING`
- DEC-8: Handling of legacy Java-issued tokens at cutover
  - Claude Position: Force re-login on switchover for clarity
  - Codex Position: Either re-issue or invalidate; be explicit
  - Tradeoff Summary: Simpler cutover vs. seamless user experience
  - Decision Status: `PENDING`

## Implementation Notes

### Code Style Requirements
- Implementation code and comments must NOT contain plan-specific terminology such as "AC-", "Milestone", "Step", "Phase", or similar workflow markers
- These terms are for plan documentation only, not for the resulting codebase
- Use descriptive, domain-appropriate naming in code instead

## Output File Convention

This template is used to produce the main output file (e.g., `plan.md`).

### Translated Language Variant

When `alternative_plan_language` resolves to a supported language name through merged config loading, a translated variant of the output file is also written after the main file. Humanize loads config from merged layers in this order: default config, optional user config, then optional project config; `alternative_plan_language` may be set at any of those layers. The variant filename is constructed by inserting `_<code>` (the ISO 639-1 code from the built-in mapping table) immediately before the file extension:

- `plan.md` becomes `plan_<code>.md` (e.g. `plan_zh.md` for Chinese, `plan_ko.md` for Korean)
- `docs/my-plan.md` becomes `docs/my-plan_<code>.md`
- `output` (no extension) becomes `output_<code>`

The translated variant file contains a full translation of the main plan file's current content in the configured language. All identifiers (`AC-*`, task IDs, file paths, API names, command flags) remain unchanged, as they are language-neutral.

When `alternative_plan_language` is empty, absent, set to `"English"`, or set to an unsupported language, no translated variant is written. Humanize does not auto-create `.humanize/config.json` when no project config file is present.

--- Original Design Draft Start ---

# Requirement

帮我把java 部分转写成go语言，前端保持现在不变

## Clarification Q&A



### Q1

我已梳理现有代码：这是一个基于 Spring 的后端 + 静态前端（保持不变）。当前前端依赖的后端契约如下：
- REST 接口与约定
  - POST /users 注册（Body: login/password/age/name）
  - POST /login 登录（请求头 login/password；响应头返回 Auth-Token）
  - GET /users 获取用户列表
  - GET /chats 获取聊天室列表
  - POST /chats 创建聊天室（请求头 Auth-Token，Body: {name}）
  - GET /chats/{chat-id}/messages 获取消息（请求头 Auth-Token）
  - POST /chats/{chat-id}/messages 发送消息（请求头 Auth-Token，Body: {message}），服务端保存后推送给订阅者
  - POST /chats/{chat-id}/users 进入聊天室（请求头 Auth-Token）
- 实时推送
  - 前端通过 SockJS('/chat') + STOMP 连接
  - 订阅主题 /topic/chats/{chatId}
  - 服务端保存消息后向该主题广播 MessageDto {from, message}
- 认证/授权
  - 登录生成随机 token，持久化到用户表；其余受保护接口从请求头或 Cookie 中读取 "Auth-Token"
- 数据库
  - PostgreSQL（jdbc:postgresql://localhost:5432/chat），表/关系：
    - itis_user(id, login, password_hash, age, user_name, token)
    - chat(id, creator_id, name)；chat_user(user_id, chat_id) 多对多
    - message(id, author_id, chat_id, text)
为保证前端完全不用改，Go 后端需保持相同的端口（默认 8080）、路径、请求/响应格式与 SockJS+STOMP 行为。
有两点需要您拍板：
1) 是否必须完全兼容 SockJS+STOMP 的 /chat 端点（前端不改一行）？如果是，我会在 Go 中实现 SockJS 服务端并提供一个简单的 STOMP 订阅/广播器来维持 /topic/chats/{id}；否则可以改用原生 WebSocket（这将需要改前端）。
2) 数据库是否继续沿用现有 PostgreSQL 与相同表结构/字段名（itis_user/chat/message/chat_user）？还是允许用 Go 的迁移工具创建/调整 schema？端口仍固定 8080 吗？
默认技术栈我建议：Gin（HTTP 路由）+ sqlx（或 GORM）+ bcrypt（密码）+ 随机安全 token 生成 + sockjs-go(+ 简易 STOMP broker) 以保证前端无感。如果您有偏好请告知。
确认以上两点后，回复“start”或“proceed”，我将生成详细的 Go 实施方案与里程碑。 
小结：我已提炼出前端依赖的后端契约与数据模型，列出两个关键决策点；待您确认后我会输出迁移实现计划。



### A1

可以改用原生 WebSocket，还是允许用 Go 的迁移工具创建/调整 schema



### Q2

我会把后端实时通道改为原生 WebSocket，并使用 Go 的数据库迁移（如 golang-migrate）管理 schema；其余 REST 接口、端口（8080）、PostgreSQL 保持不变以降低前端改动面。
建议的 WebSocket 约定（尽量复用原路径，减少前端改动）：
- 端点：ws(s)://<host:8080>/chat
- 客户端消息（JSON）：
  - {"type":"subscribe","chatId":123}
  - {"type":"message","chatId":123,"text":"..."}
- 服务端广播（JSON）：
  - {"type":"message","chatId":123,"from":"alice","text":"...","ts":1700000000}
  - 错误：{"type":"error","code":"unauthorized","message":"..."}
唯一需要您拍板的关键点：
- WebSocket 鉴权用哪种方式更合适？
  A) 使用登录后设置的 HttpOnly SameSite=Lax Cookie（更安全，URL 不泄露 token）
  B) 通过连接参数，如 ws://.../chat?token=...（实现简单，但有日志/转发时泄露风险）
请回复 A 或 B（或指定其它方案），然后输入 “start” 或 “proceed”，我就生成详细实施方案（路由、数据结构、迁移脚本、前端改动点最小集等）。
小结：已确认改用原生 WebSocket与Go迁移工具；待确定 WS 鉴权方式后即可输出实施计划。



### A2

B



### Q3

我先总结一下目前达成的要求，然后确认一个关键点。
已确认的需求与约束：
- 重写后端：Java/Spring → Go 实现，端口仍为 8080。
- 前端接口契约（REST 路由、请求/响应结构）保持不变：
  - POST /users、POST /login（登录颁发 token）、GET /users、GET /chats、POST /chats、GET/POST /chats/{id}/messages、POST /chats/{id}/users。
- 实时通道：由 SockJS/STOMP 改为原生 WebSocket，端点 ws://<host:8080>/chat。
  - 客户端发送：
    - {"type":"subscribe","chatId":123}
    - {"type":"message","chatId":123,"text":"..."}
  - 服务端广播：
    - {"type":"message","chatId":123,"from":"alice","text":"...","ts":1700000000}
    - 错误：{"type":"error","code":"unauthorized","message":"..."}
- WebSocket 鉴权：使用查询参数 token（ws://.../chat?token=...）。
- 数据库：继续使用 PostgreSQL，允许使用 Go 迁移工具（如 golang-migrate）管理/调整 schema；业务语义与现有表关系保持一致（用户/聊天室/消息/成员关系）。
- 登录颁发的 token 继续用于保护受限接口与 WebSocket。
需要您拍板的唯一问题：
- 前端最初要求“不改”，但改为原生 WebSocket 必然需要替换 SockJS/STOMP 客户端为原生 WS（连接时附带 token，按上述 JSON 协议收发消息）。请确认：我们可以做这处“最小修改”的前端改动吗（仅替换实时通讯层，其他不动）？
确认后请回复 “start” 或 “proceed”，我将生成详细的 Go 实施方案与最小前端改动清单。



### A3

最小修改

---

## Implementation Notes

- For any unspecified details (combat formulas, game balance, UI layout, tech choices, etc.), make reasonable decisions yourself and document them in the plan. Do NOT ask the user for clarification — proceed with sensible defaults.
- If referenced image files exist in the workspace, treat them as visual style references.

## Standard Deliverables (mandatory for every project)

- **README.md** — must be included at the project root with: project title & description, prerequisites, installation steps, usage examples with code snippets, configuration options, and project structure overview.
- **Git commits** — use conventional commit prefix `feat:` for all commits.

--- Original Design Draft End ---

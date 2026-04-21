# Go Backend Rewrite for Chat App (REST Parity + Native WebSocket)

## Goal Description
Rewrite the existing Java/Spring chat backend to Go while preserving the exact REST contracts, request/response shapes, and HTTP behaviors used by the current frontend. Replace SockJS/STOMP realtime with a native WebSocket endpoint at ws://<host:8080>/chat authenticated via query parameter token (?token=...). Keep the frontend unchanged except for the minimal replacement of the realtime layer to native WebSocket. Continue using PostgreSQL with Go-based migrations while maintaining the existing business data model (users, chats, messages, membership). Service port remains 8080.

## Acceptance Criteria

Following TDD philosophy, each criterion includes positive and negative tests for deterministic verification.

- AC-1: REST contract parity for all endpoints
  - Scope: POST /users, POST /login, GET /users, GET /chats, POST /chats, GET /chats/{id}/messages, POST /chats/{id}/messages, POST /chats/{id}/users
  - Positive Tests (expected to PASS):
    - For each endpoint, golden-response tests compare JSON body, headers, and HTTP status to current Java behavior for equivalent inputs
    - CORS headers and content types match existing behavior (including charset if any)
  - Negative Tests (expected to FAIL):
    - Invalid inputs (e.g., missing fields, invalid types) yield the same status codes and error bodies as today
    - Unauthorized access to protected endpoints without token yields the same rejection as today
  - AC-1.1: Error mapping parity
    - Positive: Common error scenarios (duplicate user, non-existent chat, etc.) map to the same codes/messages
    - Negative: No new error shapes or status codes are introduced beyond those already accepted by the frontend

- AC-2: Authentication and token flow
  - Positive Tests:
    - POST /login with valid credentials returns a token (persisted) and accepts subsequent protected REST calls with Auth-Token as before
    - Tokens are associated to users and revocable by clearing the stored token
  - Negative Tests:
    - Invalid credentials reject with existing status and message format
    - Missing or invalid token on protected endpoints is rejected consistently

- AC-3: Database schema and migrations
  - Positive Tests:
    - Applying migrations on a clean PostgreSQL instance creates tables for users, chats, chat_user, messages with expected columns and FKs
    - Rolling forward migrations preserves existing data; indices exist for common lookups (by login, chat_id)
  - Negative Tests:
    - Migrations abort safely on incompatible schema or missing database, leaving no partial state

- AC-4: Native WebSocket endpoint semantics (ws://<host:8080>/chat)
  - Positive Tests:
    - WS connection with ?token=<valid> succeeds; without or invalid token results in immediate error frame then close
    - Subscribe flow: {"type":"subscribe","chatId":X} causes server to begin delivering new messages for chat X
    - Send flow: {"type":"message","chatId":X,"text":"..."} persists and then broadcasts {"type":"message","chatId":X,"from":"<login>","text":"...","ts":<server-epoch-seconds>}
    - Multiple subscribers to the same chat all receive the broadcast
  - Negative Tests:
    - Messages to chats the user is not a member of are rejected with an error frame {"type":"error","code":"forbidden",...}
    - Malformed JSON and unknown message types are rejected with {"type":"error","code":"bad_request",...} and the connection remains open

- AC-4.1: Ordering and delivery
  - Positive Tests:
    - Per chat, broadcasts are delivered in insertion order (by server-assigned ID/ts)
  - Negative Tests:
    - No cross-chat ordering guarantees; slow clients may see disconnect under sustained backpressure rather than unbounded memory growth

- AC-5: Connection lifecycle, heartbeat, and backpressure
  - Positive Tests:
    - Server sends ping/pong or application-level heartbeats at a fixed interval; idle connections remain healthy behind common LBs
    - Each connection has bounded outbound queue; slow clients are shed with a clear close code and reason
  - Negative Tests:
    - Disabling heartbeats or infinite buffers must not occur; tests assert presence of heartbeat and finite queue limits

- AC-6: Observability and operability
  - Positive Tests:
    - /health (or equivalent) returns OK when DB reachable and WS accept loop running
    - Structured logs include request IDs and user identifiers where applicable; metrics export basic counters for REST, WS connections, messages sent
  - Negative Tests:
    - When DB is down, health reports degraded/unhealthy; connection attempts fail gracefully

- AC-7: Minimal frontend change validated
  - Positive Tests:
    - Static JS replaced to use native WebSocket at /chat with ?token=... and the defined JSON schema; chat pages continue to load lists via existing REST and receive new messages via WS
  - Negative Tests:
    - Removing the WS adapter causes realtime features to stop; REST-only pages (lists) remain functional

## Path Boundaries

Path boundaries define the acceptable range of implementation quality and choices.

### Upper Bound (Maximum Acceptable Scope)
A Go service providing exact REST parity with contract tests; native WebSocket with heartbeat, bounded queues, and per-chat broadcast fanout; PostgreSQL migrations and indices; health endpoints, metrics, and structured logs; minimal frontend patch replacing SockJS/STOMP with native WS; single-node deployment with clear horizontal-scale notes but no hard dependency on sticky sessions.

### Lower Bound (Minimum Acceptable Scope)
A single-process Go service on port 8080 that satisfies REST parity for the listed endpoints and implements the WS subscribe/message flows with token query authentication and per-chat broadcast, backed by PostgreSQL migrations. Basic health check and error logging are present.

### Allowed Choices
- Can use: Go 1.22+, chi (router), sqlx + pgx (DB), nhooyr/websocket (WS), bcrypt (passwords), golang-migrate (migrations)
- Alternatives allowed: gin instead of chi; gorilla/websocket instead of nhooyr
- Cannot use: Changing REST paths or JSON shapes; STOMP/SockJS on the server; different port; cookie-based auth in this phase (decision fixed to query param per draft)

> **Note on Deterministic Designs**: REST routes, shapes, and port are fixed to match the current frontend expectations. Realtime protocol is fixed to native WebSocket with the specified JSON envelope and query token auth.

## Feasibility Hints and Suggestions

> **Note**: This section is for reference and understanding only. These are conceptual suggestions, not prescriptive requirements.

### Conceptual Approach
- HTTP server (chi) with handlers mirroring existing controllers; reuse DTO naming to retain shapes
- Auth middleware reads Auth-Token for REST and ?token for WS; load user from DB
- DB layer using sqlx with context; migrations create itis_user, chat, chat_user, message tables and indices
- WS hub per process: map[chatID] -> set[conn]; on subscribe attach; on message: validate membership, insert row, broadcast JSON event
- Heartbeat: periodic ping; per-conn outbound channel with capacity N; on overflow close with “policy_violation”

Pseudocode sketch:
- POST /login: verify bcrypt(password_hash), issue random token, persist, return token
- WS /chat: validate token; loop read JSON; switch type=subscribe/message; broadcast on valid message

### Relevant References
- src/main/java/ru/itis/controllers/ChatsController.java - existing REST contract
- src/main/java/ru/itis/controllers/UsersController.java - registration/login flows
- src/main/java/ru/itis/config/StompWebSocketConfig.java - current WS/STOMP config (to be replaced)
- src/main/resources/static/js/stomp_chat.js - current client realtime logic
- src/main/resources/static/js/chat.js - chat UI interactions
- src/main/resources/static/js/chats_list.js - chat list behavior
- src/main/java/ru/itis/dto/MessageDto.java - message shape

## Dependencies and Sequence

### Milestones
1. Bootstrap and Data Layer
   - Phase A: Project skeleton, configuration, chi router, sqlx/pgx wiring
   - Phase B: Migrations for users/chats/messages with indices; seed dev data
2. Auth and Users
   - Step 1: POST /users (register) and POST /login (issue token)
   - Step 2: Auth middleware for protected routes
3. Chats and Membership
   - Step 1: GET /chats, POST /chats
   - Step 2: POST /chats/{id}/users (join)
4. Messages and History
   - Phase A: GET /chats/{id}/messages (history)
   - Phase B: POST /chats/{id}/messages (persist)
5. WebSocket Realtime
   - Step 1: /chat endpoint, subscribe/message flows, heartbeat and backpressure
   - Step 2: Per-chat broadcast and authorization checks
6. Parity Verification and Frontend Patch
   - Phase A: Contract/golden tests for REST
   - Phase B: Replace SockJS/STOMP client with native WS JSON flow in static JS
7. Operability
   - Step 1: Health endpoint, structured logging, basic metrics
   - Step 2: Graceful shutdown

<Describe relative dependencies between components, not time estimates>

## Task Breakdown

Each task must include exactly one routing tag:
- `coding`: implemented by Claude
- `analyze`: executed via Codex (`/humanize:ask-codex`)

| Task ID | Description | Target AC | Tag (`coding`/`analyze`) | Depends On |
|---------|-------------|-----------|----------------------------|------------|
| task1 | Scaffold Go service (chi, sqlx/pgx), config, project layout | AC-3 | coding | - |
| task2 | Write migrations for users/chats/messages/membership | AC-3 | coding | task1 |
| task3 | Implement POST /users and POST /login with bcrypt + token persistence | AC-2 | coding | task2 |
| task4 | Implement auth middleware (REST Auth-Token) | AC-2 | coding | task3 |
| task5 | Implement GET/POST chats and membership join | AC-1 | coding | task4 |
| task6 | Implement GET/POST messages (history + persist) | AC-1 | coding | task5 |
| task7 | Implement WS /chat with subscribe/message, heartbeat, backpressure | AC-4, AC-5 | coding | task6 |
| task8 | Add health, logs, and basic metrics | AC-6 | coding | task7 |
| task9 | Build REST contract tests against Java baseline (goldens) | AC-1 | analyze | task6 |
| task10 | Replace frontend realtime with native WS JSON flow | AC-7 | coding | task7 |
| task11 | Risk review: LB timeouts, origin checks, rate limit posture | AC-5, AC-6 | analyze | task7 |

## Claude-Codex Deliberation

### Agreements
- Need explicit REST contract verification (goldens/contract tests) to ensure parity
- WS requires heartbeat and bounded backpressure handling
- Security posture must consider origin checks, input validation, and rate limits
- Operational readiness (health/logs/metrics) is necessary for rollout

### Resolved Disagreements
- Query token in URL is accepted for this phase (per draft A2/B) despite leakage risks; mitigations include short token TTL and limiting token scope

### Convergence Status
- Final Status: `partially_converged` (direct mode; no iterative Codex rounds executed)

## Pending User Decisions

- DEC-1: Dual-protocol transition window (STOMP + WS) needed?
  - Claude Position: Optional; can ship WS-only with minimal frontend patch
  - Codex Position: Recommend dual support or adapter for safer rollout
  - Tradeoff Summary: Dual path reduces risk but adds temporary complexity
  - Decision Status: `PENDING`
- DEC-2: Canonical REST contract artifact
  - Claude Position: Generate minimal OpenAPI from current controllers and use as source-of-truth
  - Codex Position: Require explicit spec or Postman collection
  - Tradeoff Summary: Spec enables automation and CI parity checks
  - Decision Status: `PENDING`
- DEC-3: Token type and lifecycle
  - Claude Position: Random opaque tokens persisted; short TTL, rotate on login
  - Codex Position: Consider JWT with audience/issuer and rotation via JWKS
  - Tradeoff Summary: Opaque simpler; JWT eases stateless verification and multi-node
  - Decision Status: `PENDING`
- DEC-4: Required realtime features beyond messaging (presence/typing/receipts)
  - Claude Position: Not required in this phase
  - Codex Position: Clarify explicit requirements
  - Tradeoff Summary: Scope containment vs. feature parity expectations
  - Decision Status: `PENDING`
- DEC-5: Reconnect/catch-up strategy
  - Claude Position: Fetch history via REST on reconnect; no resume cursors
  - Codex Position: Define cursors/sequence for gaps
  - Tradeoff Summary: Simpler now vs. robustness on flaky networks
  - Decision Status: `PENDING`
- DEC-6: Scale targets and deployment environment
  - Claude Position: Single node acceptable initially; plan for Redis/NATS if scaling
  - Codex Position: Define targets to validate design choices
  - Tradeoff Summary: Right-size design vs. premature optimization
  - Decision Status: `PENDING`
- DEC-7: Browser compatibility (SockJS fallbacks)
  - Claude Position: Modern browsers only; no SockJS fallback
  - Codex Position: Verify client requirements
  - Tradeoff Summary: Simpler WS vs. legacy support
  - Decision Status: `PENDING`

## Implementation Notes

### Code Style Requirements
- Implementation code and comments must NOT contain plan-specific terminology such as "AC-", "Milestone", "Step", "Phase", or similar workflow markers
- These terms are for plan documentation only, not for the resulting codebase
- Use descriptive, domain-appropriate naming in code instead

## Output File Convention

This plan is written to docs/plan.md and includes the original draft below for traceability. No translated variant is generated (alternative_plan_language disabled).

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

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

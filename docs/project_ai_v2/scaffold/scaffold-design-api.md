> 本文是 `scaffold-design.md`（设计定稿）**分册 8/8：接口设计**（2026-12-14 新增设计域，编 **§16**；其余分册章节号不变）。
> 章节号与全集一致（不重编），跨分册引用按总纲「文档索引」跳转；摘要见 §5，本册为字段级实施契约（认证中心 + 用户中心）。

---

## 16. 接口设计（认证中心 + 用户中心，字段级契约）

### 16.0 通用约定

| 项 | 约定 |
|---|---|
| Base URL | 对外统一 `http://<INFRA_HOST>`（Nginx）；各服务前缀：认证 `/oauth2` `/login` `/userinfo`…、用户中心 `/api/user`、内部 `/internal` |
| 响应包络（业务接口） | `{ "code": 0, "message": "ok", "data": ... }`；错误 `code` 按 §4.5 码段（`1xxxxx` 参数/通用、`2xxxxx` 认证、`3xxxxx` 授权〔`30xxx` 受众、`31xxx` 权限不足〕、`60xxxx` 用户中心业务） |
| 鉴权 | `Authorization: Bearer <JWT>`；aud 含服务名；401（缺令牌/验签失败）、403（受众 `30xxx` / 权限 `31xxx`）形状全系统逐字段一致（§4.4） |
| 分页请求 | `page`（默认 1）、`size`（默认 10，≤100） |
| 分页响应 | `data: { "total": 0, "list": [...] }` |
| 时间格式 | `yyyy-MM-dd HH:mm:ss` |
| 协议端点豁免 | SAS/OIDC 端点返回**协议 JSON**（不套包络，红线 3 豁免）；错误按 RFC 6749（`invalid_grant` 等） |

### 16.1 认证中心（auth-center :9000）

**① 协议端点（SAS 默认，以 `/.well-known/openid-configuration` 实际输出为准）**：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/.well-known/openid-configuration` | 公开 | discovery 元数据 |
| GET | `/oauth2/jwks` | 公开 | 公钥集（`auth_jwk_key.active=1`） |
| GET | `/oauth2/authorize` | Session（未登录 302 登录页） | 入参 `response_type=code`、`client_id`、`redirect_uri`、`scope`、`state`、`code_challenge`、`code_challenge_method=S256`；出参 302 → `redirect_uri?code=...&state=...` |
| POST | `/oauth2/token` | 公开客户端 `client_id` + PKCE verifier；机密客户端加 client_secret | grant=`authorization_code` / `refresh_token`（轮换） |
| POST | `/oauth2/revoke` | client 凭证 | 令牌吊销（RT/AT） |
| POST | `/oauth2/introspect` | 机密客户端 | 令牌检视（预留） |
| GET | `/userinfo` | Bearer AT | OIDC 用户信息（`sub`/`name`/`roles`） |
| GET/POST | `/connect/logout` | Session | RP-initiated logout（`id_token_hint`、`post_logout_redirect_uri` 白名单） |

**`POST /oauth2/token` 响应（协议 JSON）**：

```json
{
  "access_token": "<JWT RS256>", "token_type": "Bearer", "expires_in": 1800,
  "refresh_token": "<RT，8h，轮换>", "id_token": "<JWT>", "scope": "openid profile"
}
```

JWT claims（AT）：`iss`=SCAFFOLD_ISSUER、`sub`=username、`name`=displayName、`aud`（服务名）、`roles`[]、`perms`[]（API 型快照，D18）、`iat`/`exp`。协议错误：`invalid_grant`（旧 RT 重放/验证码错）、`invalid_client`、`invalid_request`、`unauthorized_client`。

**② 页面/会话端点（自托管）**：

| 方法 | 路径 | 鉴权 | 请求 | 响应 |
|---|---|---|---|---|
| GET | `/login` | 公开 | — | 登录页 HTML（`static/login.html`） |
| POST | `/login` | 公开（CSRF + Redis 限流：同账号 5 次/5 分钟） | 表单 `username`、`password` | 成功：302 回 `continue` 参数（授权流程）；失败：登录页 + "用户名或密码错误"（防枚举）；用户中心不可用："认证服务暂不可用" |
| POST | `/logout` | Session | — | 清 Session Cookie，302 登录页 |

### 16.2 用户中心内部接口（user-center :8083，⚠️不经 Nginx 暴露）

**`POST /internal/users/verify`** — 认证中心消费，BCrypt 唯一比对点（§14.4）：

| 项 | 内容 |
|---|---|
| 鉴权 | `X-Internal-Secret: ${SCAFFOLD_INTERNAL_SECRET}`（缺失/不符 → 401） |
| 请求 | `{ "username": "admin", "password": "..." }`（均非空，否则 `100001`） |
| 成功 | `{ "code": 0, "message": "ok", "data": { "verified": true, "user": { "id": 1, "username": "admin", "displayName": "管理员", "enabled": true, "roles": ["ADMIN"], "perms": ["user:list", "..."] } } }` |
| 校验不通过 | `data.verified = false`（**用户不存在/密码错/停用一律同一结果**，防枚举） |
| `roles` | 角色 `code` 数组（含继承链展开） |
| `perms` | **API 型**权限点 `code` 数组（继承展开并集；不含 MENU/BUTTON/DIR） |
| 约束 | 响应**永不**含 `password`/哈希；超时建议 2s；用户中心异常 → HTTP 5xx → 认证中心转"认证服务暂不可用" |

### 16.3 用户中心管理 API（`/api/user/**`，aud 含 `user`）

**用户**：

| # | 方法/路径 | 权限点 | 请求 | 响应 data |
|---|---|---|---|---|
| 1 | GET `/api/user/users` | `user:list` | query：`page`/`size`/`username?`（模糊）/`enabled?` | `{total, list:[{id, username, displayName, enabled, roles:[{id,code,name}], createdAt, updatedAt}]}` |
| 2 | POST `/api/user/users` | `user:create` | `{username, password, displayName?, roleIds?:[]}` | `{id}` |
| 3 | PUT `/api/user/users/{id}` | `user:update` | `{displayName}` | `null` |
| 4 | PATCH `/api/user/users/{id}/status` | `user:update` | `{enabled}` | `null` |
| 5 | PATCH `/api/user/users/{id}/password` | `user:reset-pwd` | `{newPassword}` | `null` |
| 6 | PATCH `/api/user/me/password` | 登录即可 | `{oldPassword, newPassword}` | `null` |
| 7 | PUT `/api/user/users/{id}/roles` | `user:assign-role` | `{roleIds:[]}`（全量替换） | `null` |

**角色**：

| # | 方法/路径 | 权限点 | 请求 | 响应 data |
|---|---|---|---|---|
| 8a | GET `/api/user/roles` | `role:list` | query：`page`/`size`/`code?`/`name?`/`enabled?` | `{total, list:[{id, code, name, description, parentId, enabled, mutexGroup, createdAt}]}` |
| 8b | POST `/api/user/roles` | `role:create` | `{code, name, description?, parentId?, enabled?}` | `{id}` |
| 8c | PUT `/api/user/roles/{id}` | `role:update` | 同 POST（改后**禁止成环**：parentId 链校验） | `null` |
| 8d | DELETE `/api/user/roles/{id}` | `role:delete` | — | 有用户/子角色关联 → 拒绝（`600003`） |
| 9 | PUT `/api/user/roles/{id}/permissions` | `role:assign-perm` | `{permissionIds:[]}`（全量替换） | `null` |

**权限点**：

| # | 方法/路径 | 权限点 | 请求 | 响应 data |
|---|---|---|---|---|
| 10a | GET `/api/user/permissions` | `perm:list` | query：`type?`/`name?`/`enabled?` | `{total, list:[...]}` 或整树（`?tree=true`） |
| 10b | POST `/api/user/permissions` | `perm:create` | `{code?, type, name, parentId?, sort?, path?, component?, icon?, enabled?}`（`type=1(DIR)` 时 code 强制空串） | `{id}` |
| 10c | PUT `/api/user/permissions/{id}` | `perm:update` | 同 POST | `null` |
| 10d | DELETE `/api/user/permissions/{id}` | `perm:delete` | — | 有子节点/已被角色引用 → 拒绝（`600004`） |

**我的**：

| # | 方法/路径 | 权限点 | 响应 data |
|---|---|---|---|
| 11 | GET `/api/user/me/menus` | 登录即可 | 菜单树：`[{id, name, path, component, icon, type, children:[...], perms:[]}]`——仅 DIR/MENU/BUTTON，按角色权限并集过滤（无权节点不返回） |
| 12 | GET `/api/user/me/permissions` | 登录即可 | `["user:list", ...]`（API 型权限码，与 JWT perms 同源） |

### 16.4 错误码表（用户中心 `60xxxx` + 授权细分）

| code | HTTP | 场景 | message 示例 |
|---|---|---|---|
| 0 | 200 | 成功 | ok |
| 100001 | 400 | 参数校验失败 | 参数校验失败：username 不能为空 |
| 200001 | 401 | 缺令牌/验签失败/内部密钥错 | 未认证 |
| 300001 | 403 | 令牌受众不符（A9） | 令牌不是签发给本系统的 |
| 310001 | 403 | 权限不足（D18） | 没有该操作权限 |
| 600001 | 400 | 用户名已存在 | 用户名已存在 |
| 600002 | 400 | 角色/权限点编码已存在 | 角色编码已存在 |
| 600003 | 400 | 角色已被用户/子角色引用，不可删除 | 角色已被授权，请先解绑 |
| 600004 | 400 | 权限点有子节点/已被引用，不可删除 | 权限点存在下级或已被引用 |
| 600005 | 400 | 角色继承成环 | 角色父级形成循环 |
| 600006 | 400 | 旧密码校验失败（me/password） | 旧密码不正确 |
| 900000 | 500 | 未知异常（不泄堆栈） | 系统繁忙，请稍后重试 |

- 新增错误码**必须**在本表登记并同步根 README；**不得**复用他段（§4.5）。
- verify 内部接口的业务失败不走错误码（一律 `verified:false`），仅参数错误/密钥错误/系统异常走包络错误。

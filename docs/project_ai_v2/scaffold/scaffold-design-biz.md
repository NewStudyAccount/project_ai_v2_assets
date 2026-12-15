> 本文是 `scaffold-design.md`（设计定稿）**分册 6/10：业务设计·用户中心**（2026-12-14 新增设计域，编 **§14**；其余分册章节号不变）。
> 章节号与全集一致（不重编），跨分册引用（§x.y / 红线 N / D N）按总纲「文档索引」跳转；全局红线见总纲 §3.3。

---

## 14. 业务设计：用户中心（首个真实业务系统，OA 升级基座）

> 2026-12-14 定案（D17/D18）：业务范围暂只一套系统——**用户中心**，且其后续将升级为 **OA 系统**，因此本期即落地**完整 RBAC 权限模型**。认证中心 + 用户中心构成账号与认证的完整闭环：**用户中心是账号与权限域唯一属主**（账号/凭证/状态/资料/角色/权限），**认证中心认证时调用户中心取用户数据**（校验凭证接口），令牌签发仍只在认证中心。

### 14.1 业务定位与边界

| 域 | 归属 | 内容 |
|---|---|---|
| 账号与凭证 | **用户中心** | 用户名、密码（BCrypt）、启用/停用——**密码只存这里（红线 1）** |
| **权限模型（RBAC）** | **用户中心** | 角色、权限点（目录/菜单/按钮/接口）、用户-角色、角色-权限、角色继承（14.3） |
| 用户资料 | **用户中心** | 显示名、头像等（本期并入账号表，演进拆 `user_profile`） |
| 认证流程与令牌 | **认证中心** | 登录页、会话、授权码/PKCE、JWT 签发与轮换（§4.1 auth 分册）；**不存密码、不裁决业务权限** |
| 其他业务系统 | （按需逐个补齐） | 沿用 §4.6 单系统骨架扩展，各系统自有业务与权限（角色/权限不出各自系统） |

**本期功能清单（用户中心）**：

1. 账号管理：列表/查询、创建、编辑（显示名）、启用/停用、初始化/重置密码、用户授权（分配角色）；
2. **权限管理（OA 基座，D18）**：角色管理（增删改、**权限分配**、**角色继承**）、权限点管理（目录/菜单/按钮/接口四型，树形）；
3. **认证取数接口**：`POST /internal/users/verify`——校验凭证并返回用户**身份**数据（不含角色/权限，14.4）；
4. **我的权限**：`GET /api/user/me/menus`（菜单/按钮树，前端动态路由与按钮可见性）；
5. 管理面前端 `user-center-web`：用户 / 角色 / 权限点三个管理页（风格 §13）。

**非目标（本期）**：注册自助流程、组织/部门（OA 升级首扩点）、数据权限（行级）、第三方账号绑定、密码找回、RBAC2 约束的运行时强校验（模型已留位，14.3）。

### 14.2 系统构成（六件套，§4.4 口径）

| 项 | 值 |
|---|---|
| 后端 | `backend/user-center/`（api / common〔core·web·datasource〕/ framework / gateway / service / server 六件套） |
| 前端 | `frontend/user-center-web/`（Vue3 + Element Plus + `lib/{api,auth}`，自带设计令牌 §13） |
| 端口 / Nacos 服务名 | 后端 `8083` / `user-center`；前端 `5175` |
| aud / 错误码段 | aud `user`；业务码段 **`60xxxx`**（登记根 README §4.5）；权限不足 403 码 **`31xxx`**（授权段细分，14.5） |
| Nginx 路由 | `/api/user/**` → `user-center :8083`；`/user/**` → user-center-web 构建产物（§4.2） |
| 数据库 | MySQL `ai_user_center`（UTF8MB4，独立于 `ai_auth_center`） |

### 14.3 数据模型与 RBAC 模型（库 `ai_user_center`）

**模型形态（D18：RBAC3 形态）**——"完整 RBAC"的三层含义：

| 层 | 内容 | 本期实现 |
|---|---|---|
| **RBAC0 核心** | User / Role / Permission 三要素 + User-Role + Role-Permission 两条授权链 | ✅ 完整实现 |
| **RBAC1 继承** | 角色树（`sys_role.parent_id`），权限取继承链**并集** | ✅ 实现（递归展开） |
| **RBAC2 约束** | 职责分离（互斥角色）、基数约束（如"审批人 ≤N"） | **模型留位**（`sys_role` 表字段），运行时校验随 OA 升级实施 |

**表清单（6 表）**：

| 表 | 用途 | 关键列/索引 |
|---|---|---|
| `sys_user` | 账号 + 凭证 + 状态 + 资料 | `id` PK、`username` 唯一索引、`password`（BCrypt，⚠️全库唯一密码落点）、`enabled`、`display_name`、`created_at`、`updated_at`（**原 `roles` 字段废除**，授权走关系表） |
| `sys_role` | 角色 | `id` PK、`code` 唯一、`name`、`description`、`parent_id`（继承，RBAC1）、`enabled`、预留 `mutex_group`（互斥角色组）/ `max_users`（基数约束，RBAC2） |
| `sys_permission` | 权限点（四型） | `id` PK、`code` 唯一、`type`（`DIR`/`MENU`/`BUTTON`/`API`）、`name`、`parent_id`（树）、`sort`、`enabled` |
| `sys_user_role` | 用户 ↔ 角色 | `user_id` + `role_id` 联合唯一索引 |
| `sys_role_permission` | 角色 ↔ 权限点 | `role_id` + `permission_id` 联合唯一索引 |
| `sys_permission_ext`（预留） | 权限点扩展（路由/组件/图标等 OA 菜单属性） | 本期并入 `sys_permission`，字段膨胀时拆出 |

**权限点四型与生效面**：

| type | 示例 code | 生效面 | 消费方 |
|---|---|---|---|
| `DIR` | （仅分组，无鉴权语义） | 前端菜单目录 | `/api/user/me/menus` 树 |
| `MENU` | `user:list` | 前端菜单/路由可见性 | 同上 |
| `BUTTON` | `user:create` | 前端按钮可见性 | 同上（树内节点） |
| `API` | `user:create`（可与按钮同码） | **后端接口鉴权** | 本系统权限源 + `@RequiresPerm`（内部解析） |

- `code` 全局唯一（建议 `资源:操作` 命名：`user:list` / `role:assign-perm` / `perm:edit`）；一个 code 可同时挂 BUTTON 与 API 两个点（前端可见性与后端校验共享标识）。
- 授权语义：**用户 → 角色（含继承链）→ 权限点**，取值 = 继承展开后的**并集**。
- 数据访问 MyBatis-Plus（D13）；过滤条件**下推 SQL**（§4.7）；`password` **永不**出现在任何出参 DTO（红线 1，grep 验查）。
- 种子数据：`sql/seed-user-center.sql`（幂等）——管理员角色（全权限）+ 1 个管理员账号 + 权限点基线（用户/角色/权限管理）。

### 14.4 认证集成：`POST /internal/users/verify` + 权限生效面

**接口定义**（用户中心提供，认证中心消费）：

```
POST /internal/users/verify
Header: X-Internal-Secret: ${SCAFFOLD_INTERNAL_SECRET}
Body:   { "username": "admin", "password": "..." }
200:    { "code": 0, "message": "ok", "data": {
            "verified": true,
            "user": { "id": 1, "username": "admin", "displayName": "管理员",
                      "enabled": true } } }
```

- **出参只含身份，不含角色/权限**（边界：**角色、权限信息只在各系统内部使用、不出各自系统**）——verify 是用户中心→认证中心的**跨系统**取数，故不携带 RBAC 数据；认证中心只据此装配身份 claims。
- **职责边界（D17）**：BCrypt 比对**只在用户中心**，**密码与哈希永不离开用户中心**；认证中心只消费"校验结果 + 身份数据"（**不含角色/权限**）。
- **防账号枚举**：用户不存在 / 密码错 / 账号停用 → 一律 `verified: false`；认证中心统一提示"用户名或密码错误"。
- **失败语义**：用户中心不可用/超时（建议 2s）→ "认证服务暂不可用"；**不得**降级本地校验。
- **安全**：`/internal/**` **不经 Nginx 暴露**（外部 404）+ `X-Internal-Secret`（环境变量，零硬编码）；演进 client_credentials JWT（§12）。

**认证时序**：

```mermaid
sequenceDiagram
    participant FW as 前端 lib/auth
    participant A as auth-center
    participant U as user-center
    FW->>A: GET /oauth2/authorize（PKCE）
    A-->>FW: 登录页 → POST /login（username/password）
    A->>U: POST /internal/users/verify（X-Internal-Secret）
    U->>U: BCrypt 比对（唯一比对点）→ 身份数据（角色/权限留本系统内部，不出）
    U-->>A: verified + user（id/username/displayName/enabled）
    A->>A: 装配 claims（sub/name）→ 发授权码
    FW->>A: POST /oauth2/token（code + code_verifier）
    A-->>FW: AT（JWT 30min）+ RT（8h，轮换）
    FW->>U: GET /api/user/me/menus（Bearer）
    U-->>FW: 菜单/按钮树（本系统内部按角色权限过滤）
```

**权限生效面**：

| 面 | 机制 | 位置 |
|---|---|---|
| 后端接口 | `@RequiresPerm("user:list")`（`common-web` 提供的 MethodSecurity 切面）→ 以 JWT `sub` 在**本系统**权限源内解析当前用户权限并比对（**不读 JWT perms**）→ 缺 → **403（code `31xxx`）** | 各系统（含 user-center 管理 API 自身；权限解析不出本系统） |
| 前端路由/菜单 | 登录后调 `GET /api/user/me/menus`，动态注册路由 | 各系统前端 `lib/` + views |
| 前端按钮 | 菜单树内 BUTTON 节点驱动显示/隐藏 | 各前端 |
| 令牌 claims | `sub`=username、`name`=displayName（**仅身份，不含角色/权限**） | auth-center 签发 |

**权限生效语义（明确边界）**：角色/权限**不进 JWT**、由各系统在**本系统内部**解析——权限变更在**下一次鉴权即生效**（如需缓存，TTL 内可见、可配）；角色/权限数据全程**不出各自系统**（跨系统只传身份 `sub`）。

### 14.5 管理面 API（`/api/user/**`，Bearer JWT，aud 含 `user`）

| # | 接口 | 权限点 | 说明 |
|---|---|---|---|
| 1 | `GET /api/user/users` | `user:list` | 列表/条件查询（分页；⚠️过滤下推 SQL，出参无 password） |
| 2 | `POST /api/user/users` | `user:create` | 创建账号（初始密码 BCrypt 入库） |
| 3 | `PUT /api/user/users/{id}` | `user:update` | 编辑显示名 |
| 4 | `PATCH /api/user/users/{id}/status` | `user:update` | 启用/停用（停用后认证一律 `verified:false`） |
| 5 | `PATCH /api/user/users/{id}/password` | `user:reset-pwd` | 管理员重置密码 |
| 6 | `PATCH /api/user/me/password` | （登录即可） | 用户自改密码（校验旧密码） |
| 7 | `PUT /api/user/users/{id}/roles` | `user:assign-role` | 用户授权（分配角色） |
| 8 | `GET/POST/PUT/DELETE /api/user/roles[/{id}]` | `role:list/create/update/delete` | 角色管理（含 `parent_id` 继承） |
| 9 | `PUT /api/user/roles/{id}/permissions` | `role:assign-perm` | 角色权限分配 |
| 10 | `GET/POST/PUT/DELETE /api/user/permissions[/{id}]` | `perm:list/create/update/delete` | 权限点管理（树，四型） |
| 11 | `GET /api/user/me/menus` | （登录即可） | 我的菜单/按钮树（按角色权限过滤） |
| 12 | `GET /api/user/me/permissions` | （登录即可） | 我的权限码（调试/前端兜底） |

统一响应体/错误码段 `60xxxx`（§4.5）；401/403 形状与其他系统逐字段一致（§4.4 契约）；**403 细分**：`30xxx` 受众/令牌不符（A9）、`31xxx` 权限不足。

### 14.6 与红线 / 测试的联动

- **红线 1 不变**：密码只存用户中心 `sys_user`；除用户中心外**不得**存储密码、**不得**引入 BCrypt；令牌签发只在认证中心。
- **grep 验查更新（§11-6）**：除 `backend/user-center/` 外无 `password` 列/BCrypt 依赖；user-center 无 token 签发类；`verify`/`me/*` 响应 DTO 无 `password` 字段、**verify 出参无 `roles`/`perms` 字段**；**JWT claims 无 `roles`/`perms`**；`@RequiresPerm` 权限源为**本系统内部**（grep 验查角色/权限不出各自系统）。
- **测试要点（§11-9/10/11）**：①认证集成——密码错/停用/不存在统一提示（防枚举）；用户中心不可用的失败语义；verify 响应无密码/哈希**、无角色/权限字段**（抓包比对）；②`/internal/**` 外部 404、无 `X-Internal-Secret` 401；③**RBAC**——无 `user:list` 的账号调 `GET /api/user/users` → 403（`31xxx`）；角色改权限后**下一次鉴权即生效**（`@RequiresPerm` 内部解析，不读 JWT）；菜单树按权限过滤（无权菜单不返回）；角色继承（子角色权限并集）用例；互斥角色字段仅模型校验（唯一索引）不做强约束。
- **实施插槽（§9）**：P5（user-center 六表 RBAC + 管理 API + `@RequiresPerm` 切面）、P6（三个管理页 + 动态菜单/按钮权限）、§11-11。

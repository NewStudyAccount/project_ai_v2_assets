> 本文是 `scaffold-design.md`（设计定稿）**分册 3/8：认证中心设计**。覆盖原章节：§4.1、§5–§7。
> 章节号与全集一致（不重编），跨分册引用（§x.y / 红线 N / D N）按总纲「文档索引」跳转；全局红线见总纲 §3.3，需求与决策记录见总纲。

---

## 4. 详细设计

### 4.1 认证中心 `auth-center`（Spring Boot 3.5.x + SAS 1.5.8）

**技术组成**：`spring-boot-starter-oauth2-authorization-server`（SAS 1.5.8，BOM 未管理时显式定版）+ `spring-boot-starter-jdbc`（SAS 官方 JDBC 仓储底座）+ `spring-boot-starter-data-redis` + `spring-session-data-redis`（Session 落 Redis）+ MyBatis-Plus（D13，仅 `auth_jwk_key` 表）+ Nacos discovery client。端口 `9000`，注册至 Nacos（服务名 `auth-center`）；issuer 由 `SCAFFOLD_ISSUER` 注入（§4.2）。**用户数据不在本系统**——认证时经 `POST /internal/users/verify` 调用户中心取数（§14，Boot 内置 `RestClient`）。

**协议端点（SAS 默认，A2）**：`/.well-known/openid-configuration`、`/oauth2/authorize`、`/oauth2/token`、`/oauth2/jwks`、`/oauth2/revoke`、`/oauth2/introspect`、`/userinfo`（OIDC）、`/connect/logout`（RP-initiated logout）；登录页自托管（表单 POST `/login`）；`/logout`（**本地登出**，POST，Spring Security 默认行为：清认证中心 Session Cookie）。

> ⚠️ 上述路径为 SAS 默认值，**实施时以 `/.well-known/openid-configuration` 实际输出为准**（Nginx 路由表、接入文档、冒烟脚本三处同源）；**不得**手写 `/jwks` 之类的非默认路径。

**SAS 提供（零自研）与自建边界**：

| SAS 框架提供 | 本项目自建 |
|---|---|
| 授权码、PKCE S256 校验、token/jwks/discovery 端点、refresh 轮换与重放拒绝、DPoP 校验器 | 登录页 UI + `RemoteUserAuthenticationProvider`（**调用户中心 verify**，§14.4；本地无密码、无 BCrypt）；客户端种子数据；RSA 密钥对首启生成入库；Redis 会话集成；登录限流（Redis 计数）；**L1 自定义 token generator（D10，见下）** |

**认证取数（2026-12-14，D17）**：本系统**不存用户数据**——登录时 `RemoteUserAuthenticationProvider` 经 `RestClient` 调用户中心 `POST /internal/users/verify`（服务间凭证 `X-Internal-Secret`；契约、防枚举与失败语义见 §14.4）；**密码与哈希永不进入本系统**（红线 1）。认证成功后按返回数据装配 claims（`sub`/`name`/`roles`/`perms`——perms 为 API 型权限快照，D18，§14.4）。

**refresh token 策略（D10 定案：L1 扩展点自建）**：

- **问题**：SAS 1.5.8 源码 `OAuth2RefreshTokenGenerator#isPublicClientForAuthorizationCodeGrant` 对"授权码流程 + 认证方式 `none`（公开客户端）"返回 null——即**不给 SPA 发 refresh token**（gh-297 的少数派保守默认）。刷新端无此检查，轮换机制本身对公开客户端畅通。
- **依据**：IETF [RFC 10017《OAuth 2.0 for Browser-Based Applications》](https://datatracker.ietf.org/doc/html/rfc10017) §6.3 将"浏览器 OAuth 客户端（公开客户端持 refresh token）"列为与 BFF 并列的三种 BCP 模式之一；§4 确认授权码+PKCE+refresh token 为浏览器应用最佳实践；主流 IdP（Auth0/Okta/Keycloak/Cognito/Azure AD）对 SPA 均发 refresh token 并默认轮换。本方案**偏离 SAS 一家默认、不偏离标准**。
- **做法（官方扩展点）**：auth-center 注册自定义 `OAuth2TokenGenerator` bean（组合 JwtGenerator + AccessTokenGenerator + **自定义 RefreshTokenGenerator**，后者仅去掉"公开客户端×授权码"分支的拦截，约 30 行）；客户端种子数据注册 `authorization_code` + `refresh_token` 两个 grant type；`TokenSettings.reuseRefreshTokens=false`（轮换）。
- **约束（红线 7）**：该自定义全库仅此一处；轮换必开；须配单测覆盖（§11-1）。
- **令牌参数**：access token **30min**、refresh token **8h**（轮换）、ID token 30min。
- **DPoP（D11 预留演进）**：本期不启用；SAS 已内置 `DPoPProofVerifier`，后续按 §12 演进路径接入。

**各系统与认证中心的关联（三层）**：

| 层 | 机制 | 落点 |
|---|---|---|
| ① 注册时（静态关联） | 新系统在 `oauth2_registered_client` 加一条记录（client_id/redirect_uri 白名单/aud/grant types）；**dev（`:5173`/`:5174`）与生产（`/console`、`/portal`）两套 redirect_uri 同时登记**，精确匹配、无通配 | 种子 `sql/seed.sql`；**零改认证中心代码**（红线 2） |
| ② 登录时（动态授权） | 授权码 + PKCE：前端 `lib/auth` 走 discovery → 登录页（SSO 由认证中心 Session 决定是否免登）→ 换码取 token | 前端只认 `VITE_ISSUER`，不硬编码端点 |
| ③ 调 API 时（验签关联） | 资源后端 `issuer-uri` 自动发现 JWKS → 本地验签（iss/exp/签名，失败 **401**）+ aud 裁决（不含本系统 aud，**403**） | 后端零手工密钥分发 |

**三通道凭证表**：通道① 浏览器↔认证中心 = Session Cookie（SSO 根基）；通道② 浏览器↔业务后端 = `Authorization: Bearer`（无状态，D 定案否决 Cookie/BFF）；通道③ 机密客户端↔认证中心 = client_secret（本项目仅服务端对端场景预留，SPA 不持有密钥）；**通道④ 认证中心↔用户中心 = `X-Internal-Secret` 服务间凭证**（`/internal/**` 不经 Nginx 暴露；演进 client_credentials JWT，§12）。

**SSO**：同域不同路径部署（`/console`、`/portal` 共享认证中心 Session Cookie）；切换系统时授权请求发现 Session 存活即免登发码。

## 5. 接口设计（摘要）

> 字段级契约见 `docs/` 接入文档（S5 交付）。

| # | 接口 | 鉴权 | 变化 |
|---|---|---|---|
| 1 | `GET /.well-known/openid-configuration`、`/oauth2/jwks` | 公开 | 新增 |
| 2 | `GET /oauth2/authorize`、`POST /oauth2/token` | PKCE + client 凭证（公开客户端 `none`） | 新增（含 refresh_token 轮换，见 §4.1） |
| 3 | `POST /login`（自托管登录表单） | 公开（CSRF 保护） | 新增 |
| 4 | `GET /api/console/**` | Bearer JWT（aud 含 console） | 新增 |
| 5 | `GET /api/portal/**` | Bearer JWT（aud 含 portal） | 新增 |
| 6 | 统一 401/403 响应体 | — | 新增（缺令牌/验签失败 **401**；aud 不匹配 **403**，A9；各系统前置过滤与资源层共用） |
| 7 | `POST /internal/users/verify`（认证取数，服务间） | `X-Internal-Secret` | 新增（用户中心提供、认证中心消费；契约见 §14.4） |

**错误码**：见 §4.5 码段表；新增段登记在根 `README.md`。

---

## 6. 数据模型

MySQL 库 `scaffold_auth`（UTF8MB4）——**令牌/授权记录的唯一落点**（A3 单一口径）；**用户数据归用户中心库 `scaffold_user`（§14），本库不含 user 表**（2026-12-14，D17）；Redis 默认库 0 只存 **Session 与登录限流**（key 前缀 `scaffold:`），**不存令牌元数据**；**Nacos 注册数据存于 Nacos 自身（内存/内置 Derby），不落本项目库**。

| 表 | 用途 | 关键列/索引 |
|---|---|---|
| `oauth2_registered_client` | 接入系统注册（SAS 标准结构） | `id` PK、`client_id` 唯一索引、`redirect_uris`（dev/prod 两套）、`client_name` |
| `oauth2_authorization` | 授权/令牌元数据（SAS 标准结构；RT 轮换在此更新） | `state`/`code` 索引、`access_token_expires_at` |
| `auth_jwk_key` | **RSA 密钥对**（§4.1/§4.6 的"首启生成入库"落点，A5 补） | `kid` PK/唯一索引、`public_key`(PEM)、`private_key`(PEM，⚠️仅库内)、`active`、`created_at`、`retired_at` |

**存储实现分工（A4/A5）**：

- **SAS 两张标准表**（`oauth2_registered_client`、`oauth2_authorization`）：DDL **直接引用官方原文**（`oauth2-registered-client-schema.sql`、`oauth2-authorization-schema.sql`），**不得手写或改列**；访问用官方 `JdbcRegisteredClientRepository` / `JdbcOAuth2AuthorizationService`（JdbcTemplate），**不写 Mapper**。
- **`auth_jwk_key`**：MyBatis-Plus（D13）实体 + Mapper；与 SAS 官方 Jdbc 仓储共存于同一 DataSource，**不冲突**。
- **授权同意页**：本期 `requireAuthorizationConsent(false)`（第一方 SPA 无第三方授权场景）→ **不建** `oauth2_authorization_consent`；若日后开启同意页，再按 SAS 官方 consent schema 补表。
- **密钥生命周期**：首启生成 RSA≥2048 入库，`kid` 稳定并随 JWKS 暴露；轮换时旧密钥 `active=0` + `retired_at`，**不删**（保留验签窗口）；源码永不出现私钥串（§7 grep 项）。

- **规模预期**：脚手架量级（用户 <100、客户端 <10），无分表分库。
- **生命周期**：演示数据随 `sql/seed.sql` 可重建；**重启不清库**（D6 定案持久化）。
- 数据访问：SAS 标准表走官方 Jdbc 仓储；密钥表走 **MyBatis-Plus**（D13）；**用户数据在用户中心 `scaffold_user`（§14.3）**；业务系统新增业务表在各 `backend/*/sql/` 自收并登记。

---

## 7. 安全设计

| 红线/风险 | 设计响应 |
|---|---|
| 密码泄露面 | 密码只存用户中心 `user_account`、仅用户中心读写；认证中心只见校验结果（§14.4）；**除用户中心外** grep 验查不得出现密码字段/BCrypt 依赖（红线 1） |
| 令牌伪造 | RSA + JWKS 分发，资源端本地验签 + aud 校验；永不 HS256 共享密钥给资源端（红线 4） |
| 开放重定向 | `redirect_uri` 白名单精确匹配，未命中即拒绝 |
| PKCE | 公开客户端**必须** `S256` + `requireProofKey`（防 PKCE 降级） |
| **refresh token 策略偏离官方默认（D10/L1）** | 依据 RFC 10017 §6.3（三模式并列）与主流 IdP 默认；缓解：**轮换必开**（`reuseRefreshTokens=false`，旧 RT 重放 → invalid_grant）、RT TTL 8h、token 只存内存（红线 5/7）；**自定义 generator 全库唯一**（红线 7，grep 验查） |
| XSS 窃取令牌 | 短寿命 AT（30min）+ RT 轮换 + CSP/SRI（接入指南给前端基线）；**DPoP 预留演进**（D11，§12） |
| 暴力登录 | Spring Security + Redis 计数限流（同账号 5 次/5 分钟锁定，演示参数） |
| 演示弱口令 | `admin/admin123` 仅限本地，README 显著标注；**不得**用于共享环境 |
| 密钥硬编码 | 密钥对入库自动生成；grep 验查源码无私钥串 |
| **内部接口暴露面（D17）** | `/internal/**` 不经 Nginx 暴露（外部 404）+ `X-Internal-Secret` 服务间凭证（环境变量，零硬编码）；verify 响应永不含 password/哈希（§14.4） |
| **私钥静态存储（A5）** | `auth_jwk_key.private_key` 是全系统最高敏感资产：库访问最小权限、备份加密/脱敏、轮换演练入运维手册；疑似泄露即 `active=0` 吊销并重签（§6 密钥生命周期） |
| **依赖线风险（D9）** | SAS 1.5.x 为末代线（原仓库归档，仅安全补丁）：锁定 1.5.8 + 关注 Spring 安全公告；升级路径见 §12 |

---

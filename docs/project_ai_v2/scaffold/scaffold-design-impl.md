> 本文是 `scaffold-design.md`（设计定稿）**分册 4/10：实施与验证**。覆盖原章节：§9–§11。
> 章节号与全集一致（不重编），跨分册引用（§x.y / 红线 N / D N）按总纲「文档索引」跳转；全局红线见总纲 §3.3，需求与决策记录见总纲。

---

## 9. 实施拆分

| 阶段 | 内容 | 依赖 | 可并行 |
|---|---|---|---|
| P0 | 环境与中间件：**全栈虚拟机（2026-12-14 二次定案）**——中间件连通性验证（80 / 3306 / 6379 / 8848+9848+9849 / 9092）+ 连接信息登记（`SCAFFOLD_INFRA_HOST` 单点，`SCAFFOLD_ISSUER=http://<INFRA_HOST>`，§3.1 连接口径）；Nginx `nginx.conf` 部署与前端产物目录规划（虚拟机内）；`sql/schema-auth-center.sql`+`seed-auth-center.sql` 执行到虚拟机 MySQL；根 README 端口/服务名/连接表 | 无 | ✅ 与 P1/P2 |
| P1 | 后端骨架：Maven 父 pom + 各系统聚合 pom + 模块骨架（`xxx-api` / `xxx-common`〔core·web·datasource 族，core 必建，§4.4〕/ `xxx-framework` / `xxx-gateway` / `xxx-service` / `xxx-server`，其中 api/server 必建）与统一契约（响应体/异常/错误码，§4.5） | 无 | ✅ 与 P0/P2 |
| P2 | 前端骨架：pnpm workspace 根 + 各前端 `lib/{api,auth,perm}`（oauth4webapi 封装 + 权限件，§13.8）+ Lint 统一配置 | 无 | ✅ 与 P0/P1 |
| P3 | `auth-center`：SAS 全端点 + **认证取数（调用户中心 verify，§14.4）** + Redis 会话 + 登录页 + **L1 自定义 generator（放行+轮换）+ Nacos 注册** | P0、P1、P5（verify 联调） | |
| P4 | 各系统接入层：缺令牌前置过滤 + 统一 **401/403**（缺令牌、验签失败 → 401；aud 不匹配 → 403，A9；原网关职责下沉 §4.2）；Nginx 路由表初稿（**按 discovery 实际端点**，含 `/userinfo`、`/connect/**`，A2） | P1、P0 | |
| P5 | **`user-center`（真实业务，§14）**：六件套 + **RBAC 六表**（sys_user/sys_role/sys_permission/sys_user_role/sys_role_permission + 继承）+ `/internal/users/verify`（BCrypt 唯一比对点）+ 管理 API（含角色/权限分配）+ `@RequiresPerm` 切面 + Nacos 注册（其余业务系统按需逐个补） | P1（user-center 不依赖 P3） | ✅ |
| P6 | `user-center-web`（**用户/角色/权限三管理页 + 动态菜单/按钮权限**）：页面 + 自带 `lib/auth` 登录 + 调 API | P2、P3、P4、P5 | ✅ |
| P7 | `nginx/` 配置（部署至虚拟机，**先于后端启动**）+ `scripts/start-all`（中间件连通确认 + 应用启动序，sh/ps1 双版本 §17.3）、`smoke-test` 全链路冒烟 | P0–P6 | |
| P8 | 红线 grep 验查（含红线 7 自定义点唯一性）+ 统一编译（`mvn -q package`、`pnpm -r build`）+ **版本兼容核对**（Boot 3.5 ↔ SC 2025.0 ↔ SCA 2025.0.0.0 三线 + SAS 1.5.8 ↔ SS 6.5）+ diff review | P7 | |

**实施规则**（本流程默认）：并行子代理文件集互斥、不跑构建；主会话统一编译 + diff review。

---

## 10. 文档修订清单

> S5 据此逐份升版，完成打勾；**对外交付文档优先**。

| 类别 | 文档 | 修订内容 | 完成 |
|---|---|---|---|
| 对外交付 | `README.md`（代码仓根） | 总览、端口/**Nacos 服务名**分配表、技术栈版本表、目录说明 | ☐ |
| 对外交付 | `docs/getting-started.md`（代码仓） | 环境前置（**全栈虚拟机**：中间件连通/端口放行 + `SCAFFOLD_INFRA_HOST`/`SCAFFOLD_ISSUER` 登记 + Nginx 配置与产物发布）+ 一键启动 + 冒烟步骤 | ☐ |
| 对外交付 | `docs/auth-integration-guide.md`（代码仓） | **新系统接入指南**（§4.6 六步）+ 红线 + **refresh token 策略说明（L1/轮换/8h）** + **演进路径小节（DPoP、链路追踪三方案对比、BFF 备选）** | ☐ |
| 内部（设计资产） | 资产仓 `scaffold/style-guide.html` | **前端风格对照页**（§13）：设计令牌实况 + Element Plus 主题映射 + 各系统/组件基线图 | ☑（2026-12-14，同日归位资产仓） |
| 内部（设计资产） | 资产仓 `scaffold/prototype.html` | **可点击原型**（用户中心管理端 + 登录全流程），右侧接口栏逐步记录每步操作所用接口（§16），含数据库 ER 图视图（§15） | ☑（2026-12-14，同日归位资产仓） |
| 内部 | 本定稿 `scaffold-design.md` | 实施中端口/参数微调回写 | ☐ |
| 内部 | change `tasks.md` | 逐条勾选（随 S4/S5） | ☐ |

---

## 11. 测试要点

1. **RT 轮换（红线 7 验证）**：换码取得 RT → 刷新得新 AT+新 RT → **重放旧 RT → `invalid_grant`**；且轮换全程无 `reuseRefreshTokens=true` 配置残留。
2. **全链路冒烟**：`scripts/smoke-test`（sh/ps1，§17.3）——按 P0 序启动全栈 → admin 登录 → user-center API 200 → 未带令牌调 API 得统一 401 响应体；**401/403/业务错误体逐字段比对**（契约兜底，§4.4）；多系统后补跨系统 SSO 免重登与错误体比对。
3. **aud 隔离（A9）**：持仅含某系统 aud 的令牌调另一系统 API → **403**（`3xxxxx` 码段），**不得**返回 401——验签链只判 iss/exp/签名（失败 401），aud 在认证成功后裁决（§4.7 ④），以保证前端不会把"令牌不对系统"误判成"该刷新"。
4. **Nacos 注册可见（降级定位）**：停掉某业务系统实例 → Nacos 控制台实例变不健康/被剔除（Nginx 直连路由不受注册影响）；重启后恢复（P7 冒烟项）。
5. **可扩展性**：按 §4.6 六步新增一个业务系统（不改 auth-center 代码）→ 登录与调用成功（红线 2）。
6. **红线 grep**：除 `backend/user-center/` 外无密码存储/无 BCrypt 依赖；user-center 无令牌签发；verify 出参无 password/角色/权限字段；前端无明文密钥/无 localStorage 存 token；源码无硬编码私钥；**自定义 generator 全库唯一**（红线 1/5/6/7）。
7. **编译门**：`mvn -q -DskipTests package` 与 `pnpm -r build` 全绿；版本与 §3.2 表一致（红线 8）。
8. **重定向安全**：未注册 redirect_uri 被拒绝。
9. **认证集成（§14.4）**：密码错 / 账号停用 / 用户不存在 → 统一"用户名或密码错误"（防枚举）；用户中心不可用 → "认证服务暂不可用"；verify 响应不含 password/哈希**及角色/权限字段**（抓包比对）。
10. **内部接口收敛**：经 Nginx 访问 `/internal/**` → 404；无 `X-Internal-Secret` 的调用 → 401。
11. **RBAC（§14.3）**：无 `user:list` 的账号调用户列表 → 403（`31xxx`）；角色继承取并集；权限变更后**下一次鉴权即生效**（`@RequiresPerm` 内部解析，不读 JWT）；无权菜单不返回（`/api/user/me/menus` 过滤）。

---

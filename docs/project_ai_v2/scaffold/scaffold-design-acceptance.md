> 本文是 `scaffold-design.md`（设计定稿）**分册 10/10：验收标准与检查单**（2026-12-15 新增设计域，编 **§18**；其余分册章节号不变）。
> 章节号与全集一致（不重编）。本册是 **P8 收口判据**——没全过 = 没做完；勾选项直接在本册打勾留痕。

---

## 18. 验收标准（DoD）/ 上线检查单 / 演示脚本

### 18.1 完成定义（DoD——一个版本算"做完"的八条判据）

| # | 判据 | 验证方式 | 勾 |
|---|---|---|---|
| 1 | 全部分册评审通过（总纲 + 10 分册 + 清单无 P0 遗留） | 评审记录 | ☐ |
| 2 | **§11 测试要点 11 条全绿**（用例级明细待 #18 测试设计补齐前，按要点逐条执行留证） | 测试记录/截图 | ☐ |
| 3 | **红线 grep 验查全过**（18.2 命令逐条执行，输出留档） | 命令输出 | ☐ |
| 4 | **编译门全绿**：`mvn -q -DskipTests package` 与 `pnpm -r build` 零报错零警告（约定级别） | 构建日志 | ☐ |
| 5 | **全链路冒烟走通**：`smoke-test`（登录→三系统调用→SSO 免登→401/403 形状→RBAC 用例） | 冒烟脚本输出 | ☐ |
| 6 | **环境变量清单无"待填"遗留**（§17.8 全部有值或书面豁免） | 对照 §17.8 | ☐ |
| 7 | **文档交付勾完**（impl §10 清单：README / getting-started / auth-integration-guide） | 文档存在性 | ☐ |
| 8 | **演示脚本走通**（18.4 顺序一遍过） | 演示记录 | ☐ |

> 八条全勾才允许进入"完成"状态；任一条不过 → 回对应 P 阶段返工，不得口头豁免。

### 18.2 红线 grep 验查清单（可执行，逐条留档）

| 红线 | 命令（仓库根执行） | 期望 |
|---|---|---|
| 1 密码只在用户中心 | `grep -rln "BCrypt\|password" backend/ --include="*.java" \| grep -v user-center` | **空**（除 user-center 外无密码/BCrypt） |
| 1 签发只在认证中心 | `grep -rln "OAuth2TokenGenerator\|JwtGenerator" backend/` | 仅 auth-center 路径 |
| 2 新系统零改认证中心 | 接入第三系统后 `git diff --stat auth-center/` | **空** |
| 3 响应体契约 | 契约比对（§11-2）：console 与 portal 的 401/403/错误体逐字段 diff | 逐字段一致 |
| 4 验签+aud 在资源端 | 代码审查：`issuer-uri` + aud 配置存在、无"只解码不验签"实现（红线 4） | 通过 |
| 5 前端令牌只在内存 | `grep -rn "localStorage\|sessionStorage" frontend/` | **无 token 存取**（仅允许非敏感项） |
| 5 前端无明文密码 | `grep -rln "password" frontend/*/src/lib/` | 仅登录表单字段 |
| 6 无自造算法 | 依赖清单无 BouncyCastle 自实现；密码学只用 BCrypt/RSA（红线 6） | 通过 |
| 7 自定义 generator 唯一 | `grep -rc "class .*OAuth2TokenGenerator" --include="*.java" .` | **全局 = 1** |
| 7 轮换必开 | `grep -rn "reuseRefreshTokens" .` | 仅 `false` |
| 8 版本锁定 | 对照 §3.2 表与实际 `pom.xml`/`package.json` 版本 | 逐项一致 |
| verify 出参无哈希 | 审查 verify 响应 DTO + 抓包（§11-9） | 无 password/哈希 |
| /internal 收敛 | Nginx 路由表 `grep -n "internal" nginx/` | **空** |

### 18.3 上线检查单（部署验收，§17 配套）

| 序 | 检查项 | 方法 | 判据 | 勾 |
|---|---|---|---|---|
| 1 | 端口放行 | `telnet <INFRA_HOST> 80/3306/6379/8848/9848/9849/9092` | 全通 | ☐ |
| 2 | 环境变量已注入 | `env \| grep SCAFFOLD`（各服务进程环境） | 与 §17.2 一致 | ☐ |
| 3 | Nginx 路由表 | 对照 §4.2 逐行（含 `/userinfo` `/connect/**`；**无** `/internal`） | 一致 | ☐ |
| 4 | 4 服务健康 | `curl <port>/actuator/health` ×4 | 全 UP | ☐ |
| 5 | issuer 三处同值 | discovery `iss` = 资源端配置 = `VITE_ISSUER` | 一致 | ☐ |
| 6 | SSO 流程 | console 登录后访问 portal 免重登 | 通过 | ☐ |
| 7 | 隔离用例 | aud 403（`30xxx`）/ 权限 403（`31xxx`）/ verify 防枚举三态 | 通过 | ☐ |
| 8 | 备份任务就位 | crontab/计划任务存在 + 一次成功输出 | 通过 | ☐ |
| 9 | 代码仓文档三件套 | `README.md`、`docs/getting-started.md`、`docs/auth-integration-guide.md` 存在且端口表正确 | 通过 | ☐ |

### 18.4 演示验收脚本（评审走查顺序——与 `prototype.html` 点击序一致）

| 步 | 操作 | 期望看到 | 同时核对右栏接口 |
|---|---|---|---|
| 1 | LoginView 点"登录" | 跳 auth-center 登录页（同款令牌视觉） | `GET /oauth2/authorize` → `GET /login` |
| 2 | 提交 admin/admin123 | 进入用户中心管理端，动态菜单出现 | `POST /login` + `POST /internal/users/verify` + `POST /oauth2/token` + `GET /api/user/me/menus` |
| 3 | 用户管理：新增/停用/重置密码/分配角色 | 表格与 toast 响应 | `POST/PATCH/PUT /api/user/users...` |
| 4 | 角色管理：权限分配；删除 USER | 删除被拒提示 600003 | `PUT /api/user/roles/{id}/permissions`、`DELETE` |
| 5 | 权限管理：树 + 增删 | 四型权限点可见 | `GET/POST/DELETE /api/user/permissions...` |
| 6 | 退出登录 | 回登录入口，Session 清 | `POST /logout` |
| 7 | （可选实机）持 console 令牌调 portal API | 403 `30xxx`；无权账号调用户列表 403 `31xxx` | §11-3/§11-11 |

**演示判据**：每步右栏接口与 §16 契约逐条一致；全程无 5xx；提示语与 17.7/§14.4 语义一致。

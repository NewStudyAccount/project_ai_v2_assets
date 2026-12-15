> 本文是 `scaffold-design.md`（设计定稿）**分册 9/10：部署与运维设计**（2026-12-15 新增设计域，编 **§17**；其余分册章节号不变）。
> 章节号与全集一致（不重编），跨分册引用按总纲「文档索引」跳转。凡需现场信息处标 **【待填】**，汇总见 17.8 待填清单。

---

## 17. 部署与运维设计（全栈虚拟机，2026-12-14 拓扑）

### 17.1 部署物清单与目录布局

**部署物清单**：

| 部署物 | 来源 | 数量 | 说明 |
|---|---|---|---|
| 后端 jar | `auth-center`（单模块）、`user-center-server`、`console-server`、`portal-server` | 4 | `mvn -q -DskipTests package` 产物；唯一可部署 jar 口径（§4.4） |
| 前端 dist | `user-center-web`、`console-web`、`portal-web` | 3 | `pnpm -r build` 产物，发布至 Nginx 目录 |
| Nginx 配置 | `nginx/nginx.conf` | 1 | 路由表见 §4.2；`/internal/**` **不登记** |
| SQL 脚本 | `sql/schema-auth-center.sql`、`schema-user-center.sql`、`seed-auth-center.sql`、`seed-user-center.sql` | 4 | 幂等可重放（§15.0），初始化于虚拟机 MySQL |
| 运维脚本 | `scripts/start-all`、`stop-all`、`smoke-test` | 3 组 | sh / ps1 双版本（17.3） |

**虚拟机目录布局**（Linux 形态；Windows 对应 `C:\scaffold\`，待 17.8 定）：

```
/opt/scaffold/                    # 部署根【待填：最终路径】
├── apps/
│   ├── auth-center/              # auth-center.jar + logs/
│   ├── user-center/              # user-center-server.jar + logs/
│   ├── console/                  # console-server.jar + logs/
│   └── portal/                   # portal-server.jar + logs/
├── nginx/
│   ├── conf.d/scaffold.conf      # 路由表（§4.2）
│   └── html/{console,portal,user}/   # 三套前端产物
├── scripts/                      # start-all.sh / stop-all.sh / smoke-test.sh（+ .ps1）
└── backup/                       # MySQL 备份输出（17.5）
```

### 17.2 环境变量清单（一页汇总——实施时逐项填，全局生效）

| 变量 | 用途 | 示例/建议值 | 填写时点 | 状态 |
|---|---|---|---|---|
| `SCAFFOLD_INFRA_HOST` | 虚拟机地址，**一切连接串的派生源**（§3.1 连接口径） | `192.168.56.101` | 用户提供 | **【待填】** |
| `SCAFFOLD_ISSUER` | 令牌签发方，**三处同值**（auth 配置 / 资源端 issuer-uri / VITE_ISSUER） | `http://<INFRA_HOST>` | 随上值自动 | **【待填】** |
| `SCAFFOLD_INTERNAL_SECRET` | 服务间凭证（verify 接口，§14.4） | 随机 32 位（`openssl rand -hex 16`） | 实施时生成 | **【待填】** |
| `SCAFFOLD_MYSQL_URL` | JDBC 连接串（auth-center / user-center 各自库名） | `jdbc:mysql://<INFRA_HOST>:3306/ai_auth_center?useSSL=false&serverTimezone=Asia/Shanghai` | 派生 | 模板已定 |
| `SCAFFOLD_MYSQL_USER` / `_PASSWORD` | 数据库账号（建议独立应用账号，非 root） | `scaffold` / 【待填】 | 用户提供 | **【待填】** |
| `SCAFFOLD_REDIS_HOST` / `_PORT` | Session/限流 | `<INFRA_HOST>` / `6379` | 派生 | 模板已定 |
| `SCAFFOLD_NACOS_HOST` / `_PORT` | 注册发现 | `<INFRA_HOST>` / `8848` | 派生 | 模板已定 |
| `SCAFFOLD_KAFKA_HOST` / `_PORT` | MQ（本期无业务消费） | `<INFRA_HOST>` / `9092` | 派生 | 模板已定 |
| `VITE_ISSUER` | 前端构建期注入（= `SCAFFOLD_ISSUER`） | `http://<INFRA_HOST>` | 构建时 | 随 issuer |
| 演示口令 | `admin/admin123` | 仅本地/演示环境 | 种子已定 | ⚠️ README 标注 |

**注入方式**：应用侧 systemd `EnvironmentFile=/opt/scaffold/apps/.env`（或启动脚本 `export`）；前端产物由 Vite 构建期烘焙 `VITE_ISSUER`（改 issuer 需重新构建前端）。**源码零硬编码**（红线，§7 grep）。

### 17.3 启动 / 停止脚本设计

**启动序（唯一正确顺序，§3.1）**：中间件连通确认 → **Nginx**（issuer discovery 依赖）→ **user-center**（verify 依赖）→ auth-center → console → portal → 前端产物核对。

`start-all` 逻辑（sh 与 ps1 同构）：

1. 连通性探测：逐个 `nc -z <INFRA_HOST> 3306/6379/8848/9848/9849/9092`（ps1 用 `Test-NetConnection`）→ 失败即报错退出；
2. 启动/确认 Nginx（`nginx -t && nginx -s reload`）；
3. 按序启动 4 个 jar（`java -jar`；建议 systemd unit `scaffold-<svc>.service` 管理，`Restart=on-failure`）；
4. 逐服务健康探测（`curl -f localhost:<port>/actuator/health`，超时 30s 重试 3 次）；
5. 打印启动汇总表（服务/端口/健康状态）。

`stop-all`：**逆序**停止（portal → console → auth-center → user-center → Nginx），`kill` 后 10s 未退强杀。`smoke-test`：脚本化 §11-2 全链路冒烟。**【待填】**：虚拟机 OS（Linux→以 .sh 为主；Windows→以 .ps1 为主，另一份降为可选）。

### 17.4 日志规范

| 项 | 规范 |
|---|---|
| 路径 | `/opt/scaffold/apps/<svc>/logs/<svc>.log` |
| 滚动 | logback：按天 + 单文件 10MB，保留 7 天【待填：保留天数】 |
| 级别 | 默认 INFO；登录失败/验签失败/权限拒绝 = WARN；未知异常 ERROR（**不泄堆栈给响应**，红线 3） |
| 必记事件 | 登录成功/失败（**绝不打印密码**）、verify 调用失败（含超时）、令牌签发/吊销、验签失败、403 权限拒绝、RT 重放拒绝 |
| traceId | MDC 预留位（D15 演进，本期不实现） |

### 17.5 备份与恢复

| 项 | 策略 | 状态 |
|---|---|---|
| MySQL 全量 | `mysqldump ai_auth_center ai_user_center` 每日一次 → `/opt/scaffold/backup/` | **【待填】**：执行时间/保留天数/是否异地 |
| **私钥表特殊处置** | `sys_jwk_key` 备份**含签发私钥** → 备份文件加密存放、访问最小化（§7 风险行） | 规则已定 |
| Redis | **不备份**（Session/限流可丢，用户重登即恢复；取舍已定） | — |
| 恢复演练 | 每月一次恢复到临时库验证可启动（`mysql < backup.sql`） | **【待填】**：演练责任人 |

### 17.6 健康检查与监控

| 检查点 | 方法 | 判据 |
|---|---|---|
| 4 个 Java 服务 | `GET <port>/actuator/health`（仅暴露 health，§3.2） | 200 + `{"status":"UP"}` |
| Nginx | `curl -I http://<INFRA_HOST>/console/` | 200 |
| 中间件 | 17.3 步骤 1 的端口探测 | 全通 |
| 业务抽查 | `GET /.well-known/openid-configuration`（auth）、`POST /internal/users/verify` 带密钥（user-center） | 协议 JSON / `verified` |

- 监控告警本期不做（D15，演进 §12）；**【待填】**：如需最简告警（如 cron + 邮件），实施时定。

### 17.7 故障排查表（现象 → 原因 → 定位 → 处置）

| 现象 | 最可能原因 | 定位 | 处置 |
|---|---|---|---|
| Nacos 注册失败 / 收不到实例 | 9848/9849 未放行（只放了 8848） | `telnet <INFRA_HOST> 9848` | 虚拟机防火墙放行 8848/9848/9849 |
| 资源端验签失败（401）| issuer 三处不同值 / Nginx 未先于后端启动 | 比对 discovery 返回 `iss` 与各处 `SCAFFOLD_ISSUER` | 统一变量值；按 17.3 启动序重启 |
| 登录报"认证服务暂不可用" | user-center 未启 / verify 超时 / `SCAFFOLD_INTERNAL_SECRET` 不一致 | `curl -XPOST <INFRA_HOST>:8083/internal/users/verify` 带密钥（不经 Nginx 应 404，直连端口应 200） | 启 user-center；两服务密钥取同一变量 |
| 登录永远"用户名或密码错误" | 三态统一提示是**防枚举设计**（§14.4） | 看 auth-center WARN 日志分辨真实原因 | 按日志处理；勿改提示语 |
| 刷新报 `invalid_grant` | RT 轮换后旧 RT 重放（预期行为）；连续发生→存储异常 | 查 `oauth2_authorization` 该用户记录 | 正常语义=重新登录；异常=清理该行 |
| 403（`31xxx`）| 权限不足 / 权限快照过期 | 对照 JWT `perms` 与接口权限点 | 分配权限→**刷新令牌**生效（§14.4 快照语义） |
| 403（`30xxx`）| 令牌 aud 不含本系统 | 查 `seed-auth-center.sql` 客户端 aud 与系统名 | 改注册行 aud（数据面，红线 2） |
| 前端取用户信息返回 HTML | Nginx 漏登记 `/userinfo` `/connect/**`（落进 SPA fallback） | 对照 §4.2 路由表 | 补路由（A2 教训） |
| 外部能访问 `/internal/**` | Nginx 误登记该前缀 | 查 nginx.conf | 删除该行（§14.4 收敛） |

### 17.8 待填清单（一次填完，全局生效）

| # | 项 | 填什么 | 填写人/时点 | 当前 |
|---|---|---|---|---|
| 1 | `SCAFFOLD_INFRA_HOST` | 虚拟机 IP 或域名 | 用户，实施前 | **【待填】** |
| 2 | 虚拟机 OS | Linux 发行版 / Windows Server，决定脚本主版本与目录形态 | 用户，实施前 | **【待填】** |
| 3 | 部署根路径 | `/opt/scaffold` 或 `C:\scaffold`（可直接采纳建议值） | 实施时 | 建议值已给 |
| 4 | MySQL 应用账号 | 用户名/密码（非 root） | 用户，实施前 | **【待填】** |
| 5 | `SCAFFOLD_INTERNAL_SECRET` | 32 位随机串（两服务同源） | 实施时生成 | **【待填】** |
| 6 | 备份策略 | 执行时间/保留天数/存放（可直接采纳"每日 02:00 保留 7 天本地"） | 用户确认 | 建议值已给 |
| 7 | 日志保留天数 | 建议 7 天 | 用户确认 | 建议值已给 |
| 8 | 最简告警 | 是否需要 cron+邮件；不需要则留空 | 用户确认 | **【待填】** |

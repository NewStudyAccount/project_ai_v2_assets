> 本文是 `scaffold-design.md`（设计定稿）**分册 1/8：系统架构设计**。覆盖原章节：§3.1–§3.2、§4.2–§4.3、§8、§12。
> 章节号与全集一致（不重编），跨分册引用（§x.y / 红线 N / D N）按总纲「文档索引」跳转；全局红线见总纲 §3.3，需求与决策记录见总纲。

---

## 3. 总体设计

### 3.1 运行时架构（微服务形态）

```mermaid
flowchart LR
    B[浏览器] --> N[Nginx :80 统一入口·虚拟机]
    N -->|静态资源 /console /portal /user| FW[console-web / portal-web / user-center-web]
    N -->|/.well-known /oauth2 /userinfo /connect /login /logout| A[auth-center :9000<br/>SAS 1.5.8 · 自带登录页]
    N -->|/api/console/**| C[console :8081]
    N -->|/api/portal/**| P[portal :8082]
    N -->|/api/user/**| U[user-center :8083]
    A -->|verify·X-Internal-Secret| U
    A -. 注册/心跳 .-> NC[(Nacos :8848)]
    C -. 注册/心跳 .-> NC
    P -. 注册/心跳 .-> NC
    U -. 注册/心跳 .-> NC
    A --> M[(MySQL 3306<br/>scaffold_auth)]
    U --> M2[(MySQL<br/>scaffold_user)]
    A --> R[(Redis 6379)]
    FW -. PKCE 授权码 .-> A
    C & P -. JWKS 本地验签 .-> A
```

- **部署形态（2026-12-14 二次定案：全栈虚拟机）**：中间件（MySQL/Redis/Nacos/Kafka）+ **Nginx** + 三后端（auth-center/console/portal）+ 前端构建产物**全部运行在虚拟机**；开发机仅承担开发/构建/浏览器访问。P0 改为"**连通性验证 + 连接信息登记 + 应用部署**"。
- **中间件连接口径（A1 同款单点）**：虚拟机地址由 `SCAFFOLD_INFRA_HOST` 环境变量**单点定义**，各连接串统一派生、**不得**散落硬编码 IP——MySQL `jdbc:mysql://<INFRA_HOST>:3306/scaffold_auth`、Redis `<INFRA_HOST>:6379`、Nacos `spring.cloud.nacos.server-addr=<INFRA_HOST>:8848`、Kafka `bootstrap-servers=<INFRA_HOST>:9092`、Nacos 控制台 `http://<INFRA_HOST>:8080`；**对外入口 `http://<INFRA_HOST>`（Nginx :80，亦为 issuer 基准值）**，Nginx 反代目标为虚拟机本机回环 `127.0.0.1:9000/8081/8082`。虚拟机侧需对开发机放行 **80 / 3306 / 6379 / 8848 / 9848 / 9849 / 9092**（+8080 控制台），属 P0 检查项。
- **启动顺序（P0 脚本固化，虚拟机内）**：中间件常驻 → **Nginx**（issuer discovery 依赖，**必须先于后端**）→ **user-center**（认证取数依赖，先于 auth-center）→ auth-center → console / portal；前端为静态产物，发布至 Nginx 目录即生效。
- **Nacos 接入要点**：虚拟机已部署（3.x 单机）；客户端 gRPC 端口 = 8848+1000/1001（**9848/9849 必须同时放行**，只放 8848 会注册异常）；控制台 `http://<INFRA_HOST>:8080`（3.x 独立端口，版本口径见 §3.2）。
- **Kafka 接入要点**：虚拟机已部署 KRaft 单机（Broker `9092`，无 ZooKeeper）；本期基础设施就位、无业务生产/消费（D16，组件口径见 §3.2）。
- **令牌流**：前端经授权码 + PKCE 在认证中心登录 → 取 JWT（含 audience）→ `Authorization: Bearer` → Nginx 透传 → 资源后端**缺令牌前置过滤 + 本地 JWKS 验签**（验签/过期失败 → 401；aud 不含本系统 → **403**，裁决分工见 §4.7 ④）。
- **issuer 口径（唯一事实源，A1）**：`SCAFFOLD_ISSUER` 环境变量单点定义，**三处必须同值**——认证中心 `AuthorizationServerSettings.issuer(...)`、各资源后端 `spring.security.oauth2.resourceserver.jwt.issuer-uri`、前端 `VITE_ISSUER`。**基准值 `http://<INFRA_HOST>`（虚拟机 Nginx 对外地址，2026-12-14 全栈虚拟机定案；Nginx 须先于后端启动）**；开发变体可临时取 `http://localhost:9000`。详见 §4.2。

### 3.2 组件版本表（D9/D12 定案；patch 版本实施时锁定）

| 类别 | 组件 | 版本 | 锁定方式/依据 |
|---|---|---|---|
| 语言/构建 | Java / Maven | **21 (LTS)** / 3.8.8 | 本机已装（21.0.7；满足 Boot 3.5 对 Maven ≥3.6.3） |
| | Node / pnpm | 22 LTS / 12.4.2 | 本机已装 |
| 后端 | **Spring Boot** | **3.5.x**（最新补丁；已核 3.5.14/2026-04） | Maven Central metadata；实施时定点 |
| | Spring Security | 6.5.x | 随 Boot BOM |
| | **Spring Authorization Server** | **1.5.8** | Maven Central 已核（`spring-security-oauth2-authorization-server`）；⚠️ 原仓库已归档，1.5.x 为末代线（风险见 §7） |
| | Spring Cloud | **2025.0.x** train（已核 2025.0.2/2026-05；SCA 依赖底座） | `spring-cloud-dependencies` BOM；⚠️ Spring Cloud Gateway 已随"无统一网关"定案**取消**（D5 修订，见 §4.2）；实施时核对官方 compatibility 矩阵 |
| | 数据访问 | **MyBatis-Plus 3.5.x**（D13） | 实施时锁定 |
| | 驱动 / 连接池 / Redis 客户端 | mysql-connector-j 9.x / HikariCP（Boot 默认）/ Lettuce | 随 Boot BOM |
| | **Session 存储** | `spring-session-data-redis` 3.x | 随 Boot BOM；认证中心 Session 落 Redis（`spring.session.store-type=redis`），多实例与重启不掉登录的前提（§4.1） |
| | **JDBC（SAS 官方仓储底座）** | `spring-boot-starter-jdbc`（JdbcTemplate + DataSource） | 随 Boot BOM；`JdbcRegisteredClientRepository`/`JdbcOAuth2AuthorizationService` 官方实现依赖它；业务表仍走 MyBatis-Plus（D13），两者并存**不冲突** |
| | 通用（Web / JSON / 参数校验） | `spring-boot-starter-web`（Servlet 栈）/ Jackson / `spring-boot-starter-validation` | 随 Boot BOM |
| | 测试 | JUnit 5 / spring-security-test / Mockito | 随 Boot BOM；§11-1 RT 轮换单测依赖 |
| 令牌与安全 | **令牌格式 / 签名** | **JWT，RS256（RSA ≥2048）+ JWKS** | SAS `JwtGenerator` 签发 → Nginx 透传 → 资源端缺令牌过滤 + 本地验签 + aud（红线 4）；密钥对首启生成入库（§4.1）；形态口径见下注 |
| | JWT 库 | **Nimbus JOSE+JWT**（`spring-security-oauth2-jose`） | 随 Boot BOM 零显式定版；**不得**混引第二套 JWT 库（jjwt / auth0 等），验签栈唯一 |
| | 密码哈希 | BCrypt（`spring-security-crypto`） | 随 Boot BOM；红线 6 |
| 微服务治理（D12） | **Spring Cloud Alibaba** | **2025.0.0.0**（2025.0.x 线） | SCA 官方版本说明已核：2025.0.0.0 ↔ SC 2025.0.x + Boot 3.5.x；⚠️ 2025.1.x 为 Boot 4 线，**不得**混用；BOM `spring-cloud-alibaba-dependencies` 显式 import |
| | Nacos 客户端（`spring-cloud-starter-alibaba-nacos-discovery`） | 随 SCA BOM（配套 Nacos client 3.0.3） | 三 Java 服务共用同一 starter；**不得**绕过 SCA 自引裸 `nacos-client` |
| | **Nacos Server** | **3.3.x**（主线稳定，实施时锁定 ≥3.3.1；如需严格同版可回退官方配套基线 3.0.3） | 官方 release 锁定；**虚拟机已部署**（2026-12-14）；3.x 控制台为独立端口（`http://<INFRA_HOST>:8080`） |
| | Spring Cloud LoadBalancer | 4.x（随 SC 2025.0.x BOM） | `spring-cloud-starter-loadbalancer`；原 `lb://` 路由已取消，本期仅作服务间调用预留（无消费方可不引），实施时随 train 定点 |
| | Spring Boot Actuator | 随 Boot BOM | `/actuator/health` 健康检查 + 优雅停机（Nacos 心跳/下线、P7 冒烟依赖）；仅暴露 health |
| 消息中间件（D16） | **Apache Kafka**（Server） | **4.x**（KRaft 单机、无 ZooKeeper；已核 4.3.x/2026-09，实施时锁定最新补丁） | 默认 MQ 定案（D16）；Broker 需 JDK 17+（Java 21 满足）；**虚拟机已部署**（2026-12-14，KRaft 单机）；**备选对比**：RabbitMQ 4.x（低延迟任务分发/复杂路由/死信更顺手）、RocketMQ 5.3.1（事务消息、SCA 2025.0.0.0 配套）——Kafka 以事件回放/多下游独立消费/日志栈统一胜出 |
| | 客户端 | spring-kafka 3.3.x + kafka-clients 3.8.x（均随 Boot BOM） | `org.springframework.kafka:spring-kafka`；⚠️ spring-kafka 4.x / kafka-clients 3.9+ 需 `spring-kafka.version`/`kafka.version` 覆盖并先核兼容（Boot 4 线，勿混用）；本期依赖就位、无业务生产/消费 |
| 前端 | Vue / vue-router / Pinia | 3.5.x / 4.x / 3.x | 实施时 `npm view` 锁定 |
| | Vite / TypeScript | Node 22 兼容的最新稳定线 / 5.x | 实施时 `npm view` 锁定 |
| | axios / OIDC 库 | 1.x / **`oauth4webapi`**（D14，封装于各前端 `lib/auth`） | 实施时锁定 |
| | **UI 组件库** | **Element Plus 2.x** + `@element-plus/icons-vue` | 实施时 `npm view` 锁定；只做行为，视觉由自有设计令牌经 CSS 变量裁决（ui 分册 §13.2/§13.4） |
| | 样式机制 | 原生 CSS 变量（设计令牌）+ Element Plus 主题覆盖 | 零预处理器依赖；令牌契约见 ui 分册 §13 |
| | Lint | ESLint 9.x（flat config）+ Prettier | 根目录统一配置 |
| 数据/中间件 | MySQL | Server **8.x**；库 `scaffold_auth` UTF8MB4（§6） | **虚拟机已搭建**（2026-12-14）；实施时登记实际版本与连接信息（`SCAFFOLD_INFRA_HOST`） |
| | Redis | Server **7.x+**；仅承担 **Session / 登录限流**（§4.1/§7），令牌与授权记录一律落 MySQL（§6，A3）；key 前缀 `scaffold:` | **虚拟机已搭建**（2026-12-14）；实施时登记版本与连接信息 |
| 入口 | Nginx | stable 线 | **虚拟机已部署**（2026-12-14）；实施时锁定版本，部署 `nginx.conf` 与前端产物（D5） |

**依赖管理（BOM import 顺序，微服务版本对齐的根）**：Maven 父 pom 取 `spring-boot-starter-parent:3.5.x`，`dependencyManagement` 依次 import `spring-cloud-dependencies:2025.0.x` → `spring-cloud-alibaba-dependencies:2025.0.0.0`；SAS 1.5.8 不受 BOM 管理，显式定版。**Boot / Spring Cloud / SCA 三线必须同线对齐**（3.5.x ↔ 2025.0.x ↔ 2025.0.0.0）；Boot 4 线组件（SC 2025.1.x、SCA 2025.1.x、spring-kafka 4.x）本期一律**不得**引入。

**令牌形态口径（"JWT 或更好的"）**：本期定案普通 **JWT（RS256 + JWKS 本地验签，无状态）**；**"更好" = DPoP 绑定令牌（RFC 9449）**——proof 将令牌绑定到客户端密钥，XSS 窃走即作废，SAS 已内置 `DPoPProofVerifier`，按 D11/§12 开关式接入。对比否决项：opaque token 需回查 introspection 端点、破坏资源端无状态（与通道②定案冲突）；PASETO 框架生态小、SAS 无原生支持。

**演进预留组件（本期不引入，仅登记去向）**：

| 组件 | 去向 / 备注 |
|---|---|
| OpenFeign（服务间调用） | §12（D12 c/d 档）；出现跨服务调用时引入 |
| 熔断限流：Resilience4j 或 Sentinel | §12；与 SCA 生态对齐时优先 Sentinel（SCA 2025.0.0.0 配套 1.8.9） |
| Nacos Config（配置中心） | §12（D12 c 档）；复用同一 Nacos Server，**零新增部署** |
| 事件驱动/异步解耦（Kafka 生产消费模板、本地消息表/事务消息 + 对账兜底） | §12（D16 演进项）；Kafka 基础设施已就位，业务接入按需 |
| 链路追踪：Micrometer Tracing + Zipkin → SkyWalking agent | §12（D15）三方案对比，演进顺序 ①→② |
| DPoP 前端密钥对 / proof 生成 | §12（D11）；SAS 已内置 `DPoPProofVerifier` |
| springdoc-openapi（在线 API 文档/调试 UI） | 本期接入文档手写（D8）；仅 dev 环境可选引入，**不得**作为对外契约源 |

**锁定规则（红线）**：所有 patch/次版本**必须**在实施时经 Maven Central / npm registry 实时查询后定点写入，**不得**凭记忆填版本；微服务三线（Boot/SC/SCA）与 Nacos client/server 配套关系变更时**必须**先核官方 compatibility 矩阵再改本表。

## 4. 详细设计

### 4.2 统一入口 Nginx（无统一网关，直连各系统）

> 2026-12-07 修订（D5）：按"每个系统独立运行"口径**取消 Spring Cloud Gateway**——统一网关只是看似全局的一层运行时依赖；路由与接入收口由 Nginx + 各系统自身完成。**除认证中心（自带登录页），其余系统均为前后端分离。**

- Nginx（`:80`，**虚拟机**）为**唯一入口**：托管两前端构建产物（`/console/`、`/portal/`，SPA fallback），按路径前缀**直连虚拟机内**各服务（反代 `127.0.0.1:9000 / 8081 / 8082`）；**不做**业务逻辑、**不做**令牌裁决。
- **路由表（`nginx.conf`；目标均为虚拟机内回环 `127.0.0.1:<port>`）**：

| 路径前缀 | 目标 |
|---|---|
| `/console/**`、`/portal/**` | 前端构建产物（SPA fallback） |
| `/.well-known/**` | `auth-center :9000`（discovery / jwks 元数据） |
| `/oauth2/**` | `auth-center :9000`（authorize / token / jwks / revoke / introspect） |
| `/userinfo`、`/connect/**` | `auth-center :9000`（OIDC userinfo / RP-initiated logout） |
| `/login`、`/logout` | `auth-center :9000`（自托管登录页 / 本地登出） |
| `/api/console/**` | `console :8081` |
| `/api/portal/**` | `portal :8082` |
| `/api/user/**` | `user-center :8083` |

> **`/internal/**` 不登记**（用户中心认证取数接口，外部访问 404；§14.4）。

> **路由键与 SAS 端点同源（A2）**：以上前缀以 `/.well-known/openid-configuration` 实际输出为准。`/userinfo` 与 `/connect/**` **必须**单独登记——否则会落进 `/console/**` 的 SPA fallback，返回 HTML 而非 JSON（表现为取用户信息静默失败、登出 404）。**不得**登记 `/jwks` 这类非默认路径。

**issuer 口径（A1，唯一事实源）**：

- **三处同值**：认证中心 `AuthorizationServerSettings.issuer(${SCAFFOLD_ISSUER})`、资源后端 `spring.security.oauth2.resourceserver.jwt.issuer-uri: ${SCAFFOLD_ISSUER}`、前端 `VITE_ISSUER`。任一处漂移 → `iss` 不匹配，**全站令牌校验失败**。
- **基准值（2026-12-14 全栈虚拟机定案）**：`SCAFFOLD_ISSUER = http://<INFRA_HOST>`（虚拟机 Nginx :80 对外地址）——浏览器（开发机）与资源端（虚拟机内）均可达，discovery 返回的绝对端点同源，无需另配。
- **启动序倒置（原备选升格的连带）**：资源端启动期 discovery 经 Nginx → **Nginx 必须先于后端启动**（§3.1 启动序已同步；原"localhost:9000 直连免倒序"口径随之作废）。
- **开发变体（可选）**：后端全栈在开发机直跑调试时，可临时 `SCAFFOLD_ISSUER=http://localhost:9000`（本地 auth-center）——三处同值机制不变、仅取值不同；**基准拓扑仍以虚拟机为准**。
- **dev 跨源后果**：开发机 SPA（`:5173`/`:5174`）调 `http://<INFRA_HOST>` 的 token / userinfo 属跨源 → auth-center **必须**配 CORS 白名单（仅这两个来源，禁 `*`）；虚拟机同源部署（都走 Nginx）无此问题。

- **缺令牌前置过滤下沉各系统**：各系统接入层（`xxx-gateway` filter / framework Security）自查"有无令牌"（缺 → 统一 401 响应体），并**本地 JWKS 验签（iss/exp/签名）+ aud 裁决**（红线 4 裁决不变）。**401/403 分工固定（A9）**：签名/过期/格式失败 → **401**（`authenticationEntryPoint`）；签名通过但 **aud 不含本系统 → 403**（`accessDeniedHandler`，码段 `3xxxxx`）——否则前端会把"令牌不是发给本系统的"误判为"该刷新"，陷入刷新循环。
- **多实例扩展**：Nginx upstream 组（同系统多端口）做负载均衡；Session 已落 Redis（§3.2）、授权记录落 MySQL，多实例无需粘性会话。
- dev 阶段（开发机跑前端）：`/api/**` 走 Vite proxy → `http://<INFRA_HOST>`（同源化，业务接口零 CORS）；OIDC 走 `VITE_ISSUER=http://<INFRA_HOST>` + auth-center 的 dev CORS 白名单（见上）。
- **实施前置**：Nginx 已在虚拟机（2026-12-14）；实施内容 = `nginx.conf` 部署 + 前端产物发布目录规划。

### 4.3 业务系统（用户中心 + 2 示例系统，微服务形态）

| 系统 | 前端 | 后端 | 端口 | Nacos 服务名 |
|---|---|---|---|---|
| **user-center（用户中心，真实业务 §14）** | `frontend/user-center-web` | `backend/user-center/`（六件套，部署单元 user-center-server） | 5175 / 8083 | `user-center` |
| console（管理端，模板示例） | `frontend/console-web`（Vue3+Vite+TS） | `backend/console/`（多模块资源服务，部署单元 console-server） | 5173 / 8081 | `console` |
| portal（门户端，模板示例） | `frontend/portal-web` | `backend/portal/`（多模块资源服务，部署单元 portal-server） | 5174 / 8082 | `portal` |

- 后端均含：`oauth2-resource-server`（issuer-uri + aud 校验）+ Nacos discovery + MyBatis-Plus（业务表归属各自库；用户中心建 `user_account`，示例系统本期无表）。
- 各系统数据/启动/代码完全独立，**零共享代码**（系统自治口径，风险 R-4 由结构根除）；跨系统一致性只靠 §4.5 契约；**认证取数除外**（auth-center → user-center 内部接口，§14.4）。

## 8. 兼容性与迁移

| 对象 | 影响 | 处理 |
|---|---|---|
| 存量数据 | 无（空仓空库） | `sql/schema.sql` + `seed.sql` 一次初始化 |
| 旧版本调用方 | 无 | — |
| 发布顺序 | — | 虚拟机内：中间件 + **Nginx**（常驻，**须先于后端**，issuer discovery 依赖）→ `auth-center → console/portal（server 部署单元）` → 前端产物发布至 Nginx；开发机仅构建与上传（**无 gateway 环节**） |
| 回滚 | — | git revert 单提交粒度；SQL 幂等可重放 |

---
## 12. 演进路径（D11/D15/D9 预留，本期不做）

| 项 | 现状 | 演进动作 | 触发条件 |
|---|---|---|---|
| **DPoP（D11）** | 未启用 | SAS 已内置 `DPoPProofVerifier`：前端生成密钥对、token 端点带 proof、资源端校验 `cnf.jkt`；开关式接入 | 对 XSS 窃 token 有硬性防护要求 |
| **链路追踪（D15）** | 本期不做 | 方案对比：**① Micrometer Tracing + Zipkin**（Boot 官方一等公民，zipkin.jar 单进程无 docker 可跑，trace+指标同体系，UI 基础）→ **② SkyWalking**（javaagent 零代码侵入，拓扑/告警/日志关联强，国内生产标配，OAP+UI+存储 3 进程）→ **③ Jaeger+OTel**（CNCF 标准、OTLP 原生，只管 trace）。**①→② 为低风险单向升级**（去 zipkin 依赖 + 启动脚本加 agent，服务代码零改动），故建议演进顺序 ①→② | 多服务联调定位困难/需要告警 |
| **BFF 备选** | 否决（D 会话口径：前后端分离+无状态） | 若安全基线提升：按 RFC 10017 §6.1 评估 BFF（令牌出浏览器）；影响 §3 拓扑与 §4.1 通道② | 安全评审要求令牌不进浏览器 |
| **SAS 版本线（D9）** | 1.5.8 末代线 | 关注 Spring 安全公告；若生态迁移（Boot 4/SS 7）再评估 SAS 7.x 线 | Boot 4 成为主流后 |
| **配置中心/Feign/熔断（D12 c/d 档）** | 仅注册发现 | Nacos 配置能力启用（改 bootstrap 配置）；服务间调用出现时再引 OpenFeign+Resilience4j | 服务数 >3 或出现跨服务调用 |
| **消息队列（D16）** | Kafka 4.x KRaft 就位，无业务接入 | 生产/消费模板（spring-kafka）+ 幂等消费（msgId 去重）+ 本地消息表/事务消息对账兜底 | 出现跨服务事件通知 / 削峰 / 异步解耦 |

---

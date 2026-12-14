> 本文是 `scaffold-design.md`（设计定稿）**分册 2/8：项目结构设计**。覆盖原章节：§4.4–§4.7。
> 章节号与全集一致（不重编），跨分册引用（§x.y / 红线 N / D N）按总纲「文档索引」跳转；全局红线见总纲 §3.3，需求与决策记录见总纲。

---

## 4. 详细设计

### 4.4 系统内模块与契约（系统自治口径，无 `shared/`）

> 2026-12-07 修订：取消 `shared/` 目录——公共能力下沉到各后端系统内部模块（**按需创建**），跨系统只共享**契约**（§4.5 响应体/错误码 + OIDC 流程），**不共享代码**（微服务自治：允许重复实现，拒绝跨系统代码耦合）。

**系统内标准模块（"如果服务确认需要"的操作化）**：

| 模块 | 职责 | 何时建 |
|---|---|---|
| `xxx-common`（**模块族**） | 按职责/中间件进一步拆为 `common-*` 子模块（2026-12-14 增补，见下表）：**只放无系统参数的代码件**（封装/基类/工具） | `core` 必建，其余按需 |
| `xxx-framework` | **系统级装配与参数**：Security 资源服务聚合（issuer-uri + aud）、Nacos 注册、profile/组件装配（引入所需 `common-*`）；**不放通用代码件**（代码件归 common 族） | 必建（业务系统装配落点） |
| `xxx-gateway` | 接入层：Controller、缺令牌前置过滤（`filter/`）、**仅 HTTP 适配对象**（分页包装、请求上下文；**契约 DTO 一律放 `xxx-api`，不在本模块重复定义**），**不写业务**（统一网关已取消，此即系统唯一接入层 §4.2） | 必建（服务入口） |
| `xxx-api` | **契约 DTO 的唯一归属地**：出入参 DTO + 接口定义（前端 `types/` 对齐、跨系统调用对齐）；纯 POJO/接口，零依赖 | **必建**（gateway 的 Controller 依赖其 DTO，A8 切分） |
| `xxx-service` | **具体业务模块**：业务逻辑、service/mapper/entity（`mq/` 预留位同此层，D16） | 有业务即建 |
| `xxx-server` | **启动模块**：`XxxApplication`、`application.yml`、打包装配（**唯一可部署 jar**）；只装配，不写业务/接口 | 必建（系统启动入口） |

**common 模块族（`xxx-common-*`，"如果服务确认需要"下沉到子模块粒度）**：

| 子模块 | 职责 | 何时建 |
|---|---|---|
| `xxx-common-core` | `Result<T>`、错误码常量、`BizException`、纯工具、**401/403 响应形状常量**（契约实现落点，**零中间件依赖**） | **必建**（红线 3） |
| `xxx-common-web` | 全局异常处理器（`@RestControllerAdvice`，业务/校验异常 → `1xxxxx`/业务码段）、请求上下文、参数校验适配 | 有 Controller 即建 |
| `xxx-common-redis` | RedisTemplate 封装、序列化规约、key 规约（`scaffold:`）、通用计数/限流件 | 用到 Redis 即建 |
| `xxx-common-datasource` | MyBatis-Plus 基座：分页插件、类型处理、BaseEntity/审计填充、BaseMapper 约定（⚠️过滤下推 SQL） | 用到 DB 即建（本期依赖就位、无业务表） |
| `xxx-common-mq` | Kafka 生产/消费模板、幂等件（msgId 去重，D16） | 业务接入 MQ 时建（本期不建） |

- **族内依赖**：`core` 为公共底座（零依赖）；`web/redis/datasource/mq` 可依赖 `core`，**彼此互不依赖**、按需组合。
- **边界**：`common-*` 只放**无系统参数的代码件**；系统参数与装配（issuer-uri、aud、服务名、profile）**一律归 `xxx-framework`**。
- **依赖方向**：任何模块可依赖 `xxx-common-*`；`common-*` **不得**依赖业务模块（api/gateway/service/server）。

**本期落位**：

| 系统 | api | common | framework | gateway | service | server | 说明 |
|---|---|---|---|---|---|---|---|
| `auth-center` | — | — | — | — | — | — | **单模块**（整体只有一个认证功能，不拆模块）：登录页 + provider/generator/key/mapper 全在 `com.scaffold.auth` 包内（⚠️红线 7 落点） |
| `user-center` | ✅（verify 契约 + 管理 DTO） | ✅（core/web/datasource，含 `@RequiresPerm` 切面） | ✅ | ✅ | ✅（账号业务 + **RBAC** + **BCrypt 唯一比对点**） | ✅ | **真实业务系统（§14）**，六件套全量，OA 升级基座 |
| `console` / `portal` | ✅（hello 契约） | ✅（core/web/datasource；redis/mq 本期不建，按需） | ✅ | ✅ | ✅（hello 业务） | ✅ | 模板参考系（六件套全链路示范） |

**前端同口径**：`shared-api`/`shared-auth` 取消，各前端自带 `src/lib/{api,auth}`（同 `oauth4webapi` 流程、同 Result 契约）；**允许实现重复，禁止跨系统共享前端代码**；token 只存内存（红线 5）不变。登录封装出现 N 份拷贝是系统自治的**有意取舍**；第三系统出现且实现趋同时再评估抽 npm 私有包（§12 演进）。

**契约一致性硬约束**：各系统独立实现响应体/错误码/**401 与 403 形状**，但必须与 §4.5 **逐字段一致**——实施时以契约测试/冒烟比对兜底（§11-2）。

### 4.5 统一规范（红线 3 落地）

- 响应体 `{ "code": 0, "message": "ok", "data": ... }`；错误码段：`0` 成功；`1xxxxx` 参数/通用；`2xxxxx` 认证；`3xxxxx` 授权（**`30xxx` 受众/令牌不符、`31xxx` 权限不足**）；`9xxxxx` 系统；业务段 `40xxxx`（console）、`50xxxx`（portal）、`60xxxx`（user-center）——新增模块**必须**申请新段，**不得**复用他段。
- 本契约是跨系统的**唯一共享物**：各系统在 `xxx-common-core`/`xxx-common-web` 独立实现，形状/码段**逐字段一致**，**不得**跨系统共享代码（§4.4 系统自治口径）。
- 鉴权头 `Authorization: Bearer <jwt>`，全系统唯一。
- 端口/服务名分配表**必须**写入根 README；新增系统**必须**登记，**不得**冲突。

### 4.6 工程文件结构与目录规范（整体树 + 单系统切片模板）

> 整体工程文件结构如下（⚠️ 标注为红线/约束落点；构建产物 `target/`、`dist/`、`node_modules/` 一律不入库）。

```
project_ai_v2/
├── README.md                    # 总入口：端口/Nacos 服务名分配表（§4.5）、技术栈版本表、目录说明（§10 对外交付）
├── pom.xml                      # Maven 父：modules = auth-center、backend/console（聚合）、backend/portal（聚合）；统一 BOM（§3.2）
├── package.json                 # pnpm workspace 根：dev / build / lint（pnpm -r）
├── pnpm-workspace.yaml          # frontend/*（无 shared 包，系统自治 §4.4）
├── tsconfig.base.json           # 前端 TS 基座（各包 extends）
├── .editorconfig / .gitignore   # 忽略 target/、dist/、node_modules/、logs/、.env.local、*.log
│
├── auth-center/                 # 认证中心 :9000（单模块 Spring Boot，Nacos 服务名 auth-center；整体只有一个认证功能不拆模块，全项目唯一自带登录页的系统）
│   ├── pom.xml
│   └── src/
│       ├── main/java/com/scaffold/auth/
│       │   ├── AuthApplication.java
│       │   ├── config/          # SecurityConfig、SAS 定制、RedisConfig、MybatisPlusConfig
│       │   ├── auth/
│       │   │   ├── provider/    # RemoteUserAuthenticationProvider（调用户中心 verify §14.4；本地无密码/BCrypt）
│       │   │   ├── generator/   # ⚠️ 自定义 OAuth2TokenGenerator（红线 7 全库唯一）
│       │   │   └── key/         # RSA 密钥对首启生成入库（⚠️源码无私钥串）
│       │   ├── web/             # LoginController（表单 POST /login）
│       │   ├── service/ + impl/
│       │   ├── mapper/ + entity/ # auth_jwk_key（MyBatis-Plus）；SAS 两张标准表走官方 Jdbc 仓储（§6）
│       │   └── dto/
│       ├── main/resources/
│       │   ├── application.yml  # 端口 9000、spring.application.name=auth-center
│       │   └── static/login.html # 登录页（表单 POST + 原生 JS，零新增依赖）
│       └── test/java/           # RT 轮换 / 重放拒绝单测（§11-1）
│
├── backend/                     # 业务系统：每系统一个 Maven 聚合，结构镜像（模块按需裁剪，§4.4）
│   ├── user-center/             # 用户中心（真实业务 §14；Nacos 服务名 user-center :8083，部署单元 user-center-server）
│   │   ├── pom.xml              # 聚合 pom
│   │   ├── user-center-api/     # 契约：verify DTO + 管理 API DTO（⚠️出参永无 password）
│   │   ├── user-center-common/  # 族：core / web / datasource（⚠️password 只在本系统 user_account）
│   │   ├── user-center-framework/ # Security 资源服务 / MyBatis-Plus / Nacos 装配
│   │   ├── user-center-gateway/ # 管理 API + `/internal/users/verify`（⚠️不经 Nginx 暴露）
│   │   ├── user-center-service/ # 账号业务 + **RBAC（角色/权限/授权，D18）** + verify 实现（⚠️BCrypt 唯一比对点）
│   │   └── user-center-server/  # 启动模块（唯一可部署 jar）
│   ├── console/                 # console 系统（模板示例；Nacos 服务名 console :8081，部署单元 console-server）
│   │   ├── pom.xml              # 聚合 pom
│   │   ├── console-api/         # 契约：出入参 DTO + 接口定义（前端 types/ 对齐）
│   │   ├── console-common/      # common 模块族（聚合，§4.4）：core 必建，web/datasource 本期建，redis/mq 按需
│   │   │   ├── console-common-core/       # Result/异常/错误码/常量/工具（契约实现，零中间件）
│   │   │   ├── console-common-web/        # 全局异常处理器/请求上下文/校验适配
│   │   │   └── console-common-datasource/ # MyBatis-Plus 基座（分页/审计填充；本期无业务表）
│   │   ├── console-framework/   # 系统级装配：Security 资源服务（issuer-uri+aud）/Nacos 注册/profile（不放代码件）
│   │   ├── console-gateway/     # 接入层：HelloController + filter/（缺令牌前置过滤）+ dto/（仅 HTTP 适配；契约 DTO 在 console-api；⚠️不写业务）
│   │   ├── console-service/     # 具体业务模块：impl/（hello 业务）+ mapper/entity（⚠️过滤下推 SQL）+ mq/（D16 预留位）
│   │   └── console-server/      # 启动模块：ConsoleApplication + application.yml + 打包装配（唯一可部署 jar，只装配不写业务）
│   └── portal/                  # portal 系统（同构，Nacos 服务名 portal :8082）
│
├── frontend/                    # pnpm workspace：每系统一个包，结构镜像
│   ├── console-web/             # :5173，@scaffold/console-web
│   │   ├── package.json         # 外购依赖：vue、element-plus、axios、oauth4webapi（零内部包依赖，系统自治）
│   │   ├── vite.config.ts       # dev proxy：/api → http://<INFRA_HOST>（虚拟机服务，同源化零 CORS）；OIDC 走 VITE_ISSUER
│   │   ├── tsconfig.json / index.html
│   │   ├── .env.development / .env.production  # VITE_ISSUER、VITE_API_BASE（前端只认 issuer 地址）
│   │   └── src/
│   │       ├── main.ts、App.vue
│   │       ├── router/index.ts
│   │       ├── views/           # LoginView.vue（跳转授权端点的入口页，凭证表单只在 auth-center）、HomeView.vue
│   │       ├── lib/
│   │       │   ├── api/         # request.ts（axios + Result 解包 + 401 跳登录）、hello.ts（→ /api/console/**）
│   │       │   └── auth/        # oauth4webapi 授权码+PKCE 封装、token-memory.ts ⚠️红线 5（各前端自带，不共享）
│   │       ├── styles/          # tokens.css（设计令牌·跨前端逐字段一致 §13）、base.css、element-override.css
│   │       ├── stores/          # auth.ts（Pinia，token 内存态 ⚠️红线 5）
│   │       └── types/           # Result<T> 等契约类型（与 console-api 模块对齐）
│   ├── portal-web/              # :5174，@scaffold/portal-web（同构，自带 lib/ 不引用他系统）
│   └── user-center-web/         # :5175，@scaffold/user-center-web（用户管理页 §14，风格 §13）
│
├── nginx/
│   └── nginx.conf               # :80 唯一入口：SPA fallback（/console、/portal）+ 按路径直连各系统（路由表 §4.2）
│
├── sql/
│   ├── schema.sql               # scaffold_auth 三张表（§6，UTF8MB4；SAS 两张标准表引用官方 DDL 原文）
│   ├── schema-user.sql          # scaffold_user.user_account（§14.3；⚠️password 全库唯一落点）
│   ├── seed.sql                 # 客户端种子（幂等可重放；⚠️红线 2 的数据面——新系统只在此加一行）
│   └── seed-user.sql            # 用户中心账号种子（演示口令仅 README 标注）
│
├── scripts/
│   ├── start-all.ps1            # 启动序（虚拟机内）：中间件+Nginx 常驻→auth-center→console/portal→前端产物发布
│   ├── stop-all.ps1             # 逆序停止
│   └── smoke-test.ps1           # 全链路冒烟（§11-2）
│
└── docs/                        # 仅使用/接入文档（D8；过程/设计文档全在资产仓，风格对照页与原型不入代码仓）
    ├── getting-started.md       # 环境前置 + 一键启动 + 冒烟（§10）
    └── auth-integration-guide.md # 新系统接入六步 + 红线 + RT 策略 + 演进路径（§10）
```

**文件结构约定**：
- **产物不入库**：`target/`、`dist/`、`node_modules/`、`logs/`、`.env.local` 进 `.gitignore`；仓库只收源码与配置。
- **命名一致**：`spring.application.name` = Nacos 服务名 = **系统名**（console / portal / auth-center），Nginx 路由表按系统名登记端口；模块名 `xxx-<职责>`；Java 包 `com.scaffold.<sys>.<模块>`（auth-center 单模块为 `com.scaffold.auth`）；前端包 `@scaffold/<name>`。
- **配置落点唯一**：Java 侧只写 `application.yml`，前端只写 `.env.*` + `vite.config.ts`；密钥/口令零硬编码（§7），演示口令仅 `sql/seed.sql` + README。
- **结构镜像 + 模块按需**：`backend/*` 彼此同构、`frontend/*` 彼此同构、单系统前后端纵向对齐——复制即扩展（红线 2 的结构兑现）；系统内模块按 §4.4 裁剪，**不得**建无消费方的空壳模块。
- **分支/提交**：`master`，首个提交在 P0 完成后；单提交粒度可回滚（§8）。
- **Lint**：ESLint 9 flat config + Prettier 统一放根目录；后端 checkstyle 宽松基线。

**单系统纵向切片模板（以 console 为例，R3 的可复制单元）**：

```
backend/console/（Maven 聚合）                       frontend/console-web/
├─ pom.xml（聚合）                                   src/
├─ console-api/       契约 DTO + 接口定义             ├─ main.ts、App.vue、router/index.ts
├─ console-common/    族:core·web·datasource      ├─ views/  LoginView.vue(跳转授权入口页), HomeView.vue
├─ console-framework/ Security(issuer+aud)·MP·Redis   ├─ lib/api/  request.ts, hello.ts
├─ console-gateway/   Controller+filter(缺令牌过滤)    ├─ lib/auth/ oauth4webapi 封装, token-memory.ts（红线 5）
├─ console-service/   具体业务（hello）+ mapper/entity  └─ styles/ tokens.css（令牌契约 §13）· element-override.css
└─ console-server/    启动模块（Application+yml+打包，只装配不写业务）
依赖：内部模块 + oauth2-resource-server、nacos-discovery、mybatis-plus   依赖：vue、axios、oauth4webapi、pinia（零内部包依赖）
```

**新系统接入 = 复制 6 步（红线 2 的操作化）**：

| # | 动作 | 是否碰认证中心 |
|---|---|---|
| 1 | 复制 `frontend/console-web` → `xxx-web`，改名改端口（自带 `lib/`，零外部前端依赖） | ❌ |
| 2 | 复制 `backend/console/` → `backend/xxx/`，改模块名/包名/Nacos 服务名，按需裁剪模块（§4.4） | ❌ |
| 3 | `oauth2_registered_client` 加 1 条（client_id/redirect_uri/aud/grant types） | ✅ **只加一行数据** |
| 4 | 申请 1 个新 aud + 1 段错误码（40xxxx/50xxxx 后新段） | ❌ 不碰代码 |
| 5 | Nginx 路由表加 1 行 `/api/xxx/**` → `xxx:<port>`（§4.2） | ❌ 不碰认证中心 |
| 6 | 端口/服务名分配表登记 | — |

### 4.7 后端架构（全服务通用：分层 / 模块依赖 / 核心流程）

> 本节是全服务通用的后端架构约定，4.1–4.4 为各模块细节、4.6 为目录落地；只使用 §3.2 已定组件，**不引入新组件**。

**① 模块依赖（系统内 Maven DAG 单向；系统之间零代码依赖）**：

```mermaid
flowchart BT
    subgraph SYS[任一业务系统内部（console / portal 同构；auth-center 单模块除外）]
        API[xxx-api<br/>契约 DTO + 接口定义]
        SRVX[xxx-server<br/>启动装配：Application/yml/打包]
        GWX[xxx-gateway<br/>接入层：Controller/Filter]
        SVC[xxx-service<br/>具体业务：service/mapper/entity]
        FWX[xxx-framework<br/>横切配置：Security/MP/Redis/Nacos]
        CMX[xxx-common-*<br/>core·web·redis·datasource（按需）]
    end
    SRVX --> GWX
    SRVX --> SVC
    GWX --> SVC
    GWX --> API
    GWX --> CMX
    SVC --> FWX
    SVC --> API
    FWX --> CMX
```

- 系统内部依赖**单向、无环**（A8 补全 `gateway → api` 边）：`xxx-server → {xxx-gateway, xxx-service}`；`xxx-gateway → {xxx-service, xxx-api, xxx-common-*}`；`xxx-service → {xxx-framework, xxx-api, xxx-common-*}`；`xxx-framework → xxx-common-*`；族内 `xxx-common-{web,redis,datasource,mq} → xxx-common-core`（core 零依赖）。`xxx-server` **只做装配**（唯一可部署 jar）；`xxx-api` 为纯契约（POJO/接口，**零依赖**），其 DTO 是 gateway 出参/入参的唯一来源。
- 系统之间**零代码依赖**：只经 HTTP 契约（§4.5 响应体/错误码 + OIDC 流程）——取消 shared/ 后的一致性机制就是"**契约共享、实现重复**"。
- **无统一网关**（2026-12-07 取消，§4.2）：缺令牌前置过滤下沉各系统 `xxx-gateway.filter/`；Nginx 直连各系统端口；各系统**不依赖**任何其他系统（红线 1/2 的结构保证，auth-center 同理）。

**② 统一内部分层（每个服务相同；gateway 为 Filter 形态例外）**：

```mermaid
flowchart LR
    C["接入层 · Controller<br/>参数校验 + 包装 Result&lt;T&gt;"] --> S["业务层 · Service 接口+Impl<br/>业务编排 + 事务边界"] --> M["数据层 · Mapper / Redis<br/>MyBatis-Plus BaseMapper"]
    X["横切 · xxx-common-* / xxx-framework<br/>Result · 全局异常 · 错误码 · Security 聚合 · 日志"] -.织入.-> C
    X -.-> S
    X -.-> M
```

**分层硬约束**（S4 可抽查）：
1. Controller 只做参数校验（`spring-boot-starter-validation`）+ 调 Service + 包装 `Result<T>`，**不写业务、不直接查库**；
2. Service 只做业务编排与事务边界，**不接触** HttpServletRequest/Response；
3. Mapper 只做数据访问（BaseMapper + 条件构造器），过滤条件**下推到 SQL**，**不得**全表捞出后内存过滤；
4. entity 只在数据层流转，出参/入参一律 DTO（校验注解打在 DTO 上）；
5. 响应体、异常、错误码、鉴权配置的**形状/码段**必须与 §4.5 **逐字段一致**（实现在各系统 `xxx-common-*`/`xxx-framework`；**不得**跨系统共享代码、**不得**自定义形状——红线 3 的契约面）。

**③ 包结构规范（`com.scaffold.<sys>.<模块>`，与 §4.6 树一致）**：

```
com.scaffold.<sys>.api/         # 契约：dto/、contract/（纯 POJO/接口，零依赖）
com.scaffold.<sys>.common.core/       # result/、exception/、constants/、util/（契约实现，零中间件）
com.scaffold.<sys>.common.web/        # advice/（全局异常收敛）、context/（请求上下文）、validation/
com.scaffold.<sys>.common.redis/      # template 封装、序列化规约、key 规约（用到 Redis 才建）
com.scaffold.<sys>.common.datasource/ # mybatis/（分页、审计填充、BaseEntity、BaseMapper 约定）
com.scaffold.<sys>.common.mq/         # 生产/消费模板、幂等件（D16 预留，本期不建）
com.scaffold.<sys>.framework/   # security/（资源服务聚合）、mybatis/、redis/、config/
com.scaffold.<sys>.gateway/     # 接入层：controller/、dto/（仅 HTTP 适配；契约 DTO 在 api）、filter/（缺令牌前置过滤）、config/
com.scaffold.<sys>.service/     # 具体业务：impl/、mapper/、entity/、mq/（D16 预留位）
com.scaffold.<sys>.server/      # 启动模块：XxxApplication + 装配（yml 在 resources/；只装配不写业务）
```

- 分层硬约束（②）在模块内继续适用：controller 只调 service、service 不碰 HTTP、mapper 过滤下推 SQL。
- auth-center 为单模块例外（不拆模块）：`com.scaffold.auth` 包内 auth/{provider,generator,key}、web/、service/、mapper/、config/ 平铺；⚠️红线 7 落点 `auth/generator/`；登录页在 `resources/static/`。

**④ 核心流程**：

```mermaid
sequenceDiagram
    participant FW as 前端 lib/auth（自带）
    participant A as auth-center
    participant API as console / portal（资源服务）
    FW->>A: GET /oauth2/authorize（PKCE S256，经 Nginx）
    A-->>FW: 登录页 → POST /login（BCrypt + Redis 限流）
    A-->>FW: 授权码（绑定 code_challenge）
    FW->>A: POST /oauth2/token（code + code_verifier）
    A-->>FW: AT（JWT 30min）+ RT（8h，轮换）
    FW->>API: GET /api/console/**（Bearer，经 Nginx 直连）
    API->>API: 前置过滤：有无令牌（无 → 统一 401）
    API->>API: JWKS 本地验签：iss/exp/签名（失败 → 401）
    API->>API: aud 是否含本系统（否 → 403，accessDeniedHandler）
    API-->>FW: Result&lt;T&gt;
    Note over FW,A: 刷新：POST /oauth2/token（refresh_token）→ 新 AT + 新 RT；旧 RT 重放 → invalid_grant
```

| 流程 | 关键裁决点 | 落点 |
|---|---|---|
| 登录发令牌 | PKCE S256 校验 → 自定义 generator 放行公开客户端 RT（全库唯一，红线 7） | auth-center：web/ → auth/generator/ |
| API 调用 | 各系统自查"有无令牌"（缺 → 统一 401）；**签名裁决在资源后端本地**（失败 401）；**aud 裁决在认证成功之后**（不匹配 → `AccessDeniedException` → 403，**不得**在验签链里判 aud，否则会退化成 401 触发前端刷新循环）（红线 4、A9） | 各系统 xxx-gateway.filter/ + xxx-framework Security 聚合 |
| 令牌刷新 | 轮换必开；旧 RT 重放 → `invalid_grant`（§11-1） | auth-center token 端点 |
| 异常收敛 | 业务/校验异常 → 全局异常处理器 → `{code, message}`（码段 §4.5）；鉴权失败 → 统一 401/403；未知异常 → `9xxxxx` 且**不泄堆栈**（红线 3） | 各系统 xxx-common-web 收敛 + xxx-common-core 形状常量（逐字段一致） |

**⑤ 配置架构**：

| 层 | 内容 |
|---|---|
| 依赖/版本 | 父 pom + BOM 三级 import（§3.2 依赖管理），版本零散声明**不允许** |
| 服务配置 | `spring.application.name` = Nacos 服务名 = 系统名（三处**必须**一致）；端口按 §4.5 分配表，Nginx 路由表按此登记 |
| 中间件连接 | MySQL/Redis/Nacos/Kafka 连接串**统一由 `SCAFFOLD_INFRA_HOST`（虚拟机地址）派生**（§3.1 连接口径，arch 分册）；**不得**散落硬编码 IP |
| 资源服务配置 | `issuer-uri` + `aud` 两行接入（xxx-framework 聚合默认值），零手工密钥；`issuer-uri` 取值来自 `SCAFFOLD_ISSUER`，与认证中心、前端**三处同值**（§4.2） |
| profile | `dev`（开发机跑应用、连虚拟机中间件）；**`vm`（全栈虚拟机基准，2026-12-14 定案）**；`prod` 只留空壳占位 |
| 部署形态 | **全栈虚拟机**：jar / 前端产物发布至虚拟机；`SCAFFOLD_ISSUER=http://<INFRA_HOST>`（Nginx 对外地址），**Nginx 先于后端启动**（arch §3.1） |
| 敏感项 | 演示口令仅 `sql/seed.sql` + README 标注；源码零硬编码（§7 grep 验查） |

**⑥ 可扩展性落点**：新系统后端接入 = 复制 `backend/console/` 整聚合改名/服务名 + Nginx 路由加一行（§4.6 六步）——**零共享代码使复制零外部牵连**，分层结构与验签链路原样复用（红线 2 的结构兑现）。

**⑦ 演进位（只留位、不实现）**：`xxx-service.mq/`（D16 Kafka）；OpenFeign + 熔断（§12）；Nacos Config（§12）；MDC traceId（D15 链路追踪）——演进代码按层落位，**不得**破坏上述分层与依赖方向。

---

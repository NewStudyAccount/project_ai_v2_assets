> 本文是 `scaffold-design.md`（设计定稿）**分册 7/10：数据库设计**（2026-12-14 新增设计域，编 **§15**；其余分册章节号不变）。
> 章节号与全集一致（不重编），跨分册引用按总纲「文档索引」跳转；表级概览见 §6（auth）/§14.3（user），本册为 DDL 级实施设计。

---

## 15. 数据库设计（MySQL 8，DDL 级）

### 15.0 全局规约

| 项 | 规约 |
|---|---|
| 实例/库 | 虚拟机 MySQL 8.x（`SCAFFOLD_INFRA_HOST:3306`）；库 `ai_auth_center`（认证域）、`ai_user_center`（账号与权限域），UTF8MB4 / `utf8mb4_0900_ai_ci` |
| 命名 | **命名链（D19）**：系统名 = Nacos 服务名 = 库名后缀——库 **`ai_<sys>`**（`ai_auth_center` / `ai_user_center`，未来 `ai_console` / `ai_portal`）；**表名前缀统一 `sys_`**（若依式）：系统资源表 `sys_user`/`sys_role`/`sys_permission`/`sys_user_role`/`sys_role_permission`/`sys_jwk_key`，**业务表 `biz_*`**（如 `biz_hello`）；SAS 官方两表 `oauth2_*` 为**唯一例外**（官方仓储写死表名，不可改）；关联表 `<前缀>_<a>_<b>`；列规约 `snake_case`、表名单数；**索引名 = `uk_`/`idx_` + 表名 + 列名**（全局可辨，如 `uk_sys_user_username`、`idx_sys_role_parent_id`） |
| 主键 | `id BIGINT AUTO_INCREMENT`（脚手架量级；OA 升级如需分布式 id 再换雪花，**只改生成策略不动表结构**） |
| 公共列 | `created_at DATETIME DEFAULT CURRENT_TIMESTAMP`；`updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` |
| 状态位 | `enabled TINYINT(1) NOT NULL DEFAULT 1`（1 启用 / 0 停用；不做软删除） |
| 布尔 | `TINYINT(1)`；枚举用 `TINYINT` + 列注释 |
| 脚本 | `sql/schema-auth-center.sql`（ai_auth_center）/ `sql/schema-user.sql`（ai_user_center）/ `sql/seed-auth-center.sql` / `sql/seed-user.sql`；**全部 `IF NOT EXISTS` / `INSERT ... ON DUPLICATE KEY UPDATE`，幂等可重放** |
| 红线关联 | `password` 全库唯一落点 = `ai_user_center.sys_user`（红线 1）；SAS 官方两表 **DDL 直接引用官方原文，不得手写或改列**（§6） |

### 15.1 ER 总览

```mermaid
erDiagram
    sys_user ||--o{ sys_user_role : "持有角色"
    sys_role ||--o{ sys_user_role : "授予用户"
    sys_role ||--o{ sys_role_permission : "拥有权限"
    sys_permission ||--o{ sys_role_permission : "被授予"
    sys_role ||--o{ sys_role : "parent_id 继承（RBAC1）"
    sys_permission ||--o{ sys_permission : "parent_id 树"
    sys_user {
        bigint id PK
        varchar username UK
        varchar password "BCrypt ⚠️唯一密码落点"
        varchar display_name
        tinyint enabled
    }
    sys_role {
        bigint id PK
        varchar code UK
        varchar name
        bigint parent_id "RBAC1 继承"
        varchar mutex_group "RBAC2 留位"
        int max_users "RBAC2 留位"
    }
    sys_permission {
        bigint id PK
        varchar code UK
        tinyint type "1DIR 2MENU 3BUTTON 4API"
        bigint parent_id
        varchar path
        varchar component
    }
    sys_user_role {
        bigint user_id UK
        bigint role_id UK
    }
    sys_role_permission {
        bigint role_id UK
        bigint permission_id UK
    }
```

认证域（`ai_auth_center`）与账号域**无外键、无跨库关联**（系统自治；关联只经 verify 接口的 username 语义）。

### 15.2 库 `ai_auth_center`（认证域，3 表）

**①② SAS 官方两表**——DDL 直接引用官方原文（SAS 1.5.8 jar 内 `oauth2-registered-client-schema.sql`、`oauth2-authorization-schema.sql`），**不得手写或改列**；列摘要如下（仅备查）：

| 表 | 关键列摘要 | 访问方式 |
|---|---|---|
| `oauth2_registered_client` | `id`、`client_id`（uk）、`client_secret`、`client_name`、`client_authentication_methods`、`authorization_grant_types`、`redirect_uris`、`scopes`、`client_settings`、`token_settings` | `JdbcRegisteredClientRepository` |
| `oauth2_authorization` | `id`、`registered_client_id`、`principal_name`、`authorization_grant_type`、`attributes`、`state`、`authorization_code_*`、`access_token_*`、`oidc_id_token_*`、`refresh_token_*`（各 value/issued_at/expires_at/metadata） | `JdbcOAuth2AuthorizationService`（RT 轮换在此更新） |

**③ `sys_jwk_key`（自建）**：

```sql
CREATE TABLE IF NOT EXISTS sys_jwk_key (
  id          BIGINT       NOT NULL AUTO_INCREMENT,
  kid         VARCHAR(64)  NOT NULL COMMENT '密钥标识，随 JWKS 暴露',
  public_key  TEXT         NOT NULL COMMENT 'PEM 公钥',
  private_key TEXT         NOT NULL COMMENT 'PEM 私钥（⚠️仅库内，源码零出现）',
  active      TINYINT(1)   NOT NULL DEFAULT 1 COMMENT '1=签发中 0=已吊销（保留验签窗口，不删行）',
  created_at  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  retired_at  DATETIME     NULL COMMENT '吊销时间',
  PRIMARY KEY (id),
  UNIQUE KEY uk_sys_jwk_key_kid (kid),
  KEY idx_sys_jwk_key_active (active)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
  COMMENT='RSA 密钥对（首启生成入库，§6 密钥生命周期）';
```

### 15.3 库 `ai_user_center`（账号与权限域，5 表 + 1 预留）

```sql
-- ① 账号（⚠️ password 全库唯一密码落点，出参 DTO 永不包含）
CREATE TABLE IF NOT EXISTS sys_user (
  id           BIGINT       NOT NULL AUTO_INCREMENT,
  username     VARCHAR(64)  NOT NULL COMMENT '登录名，全局唯一',
  password     VARCHAR(100) NOT NULL COMMENT 'BCrypt（⚠️红线 1：全库唯一落点）',
  display_name VARCHAR(64)  NOT NULL DEFAULT '' COMMENT '显示名',
  enabled      TINYINT(1)   NOT NULL DEFAULT 1 COMMENT '0=停用（认证一律 verified:false）',
  created_at   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_sys_user_username (username),
  KEY idx_sys_user_enabled (enabled)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='账号（D17）';

-- ② 角色（RBAC1 继承 + RBAC2 约束留位）
CREATE TABLE IF NOT EXISTS sys_role (
  id           BIGINT       NOT NULL AUTO_INCREMENT,
  code         VARCHAR(64)  NOT NULL COMMENT '角色编码，全局唯一（如 ADMIN/USER）',
  name         VARCHAR(64)  NOT NULL COMMENT '角色名',
  description  VARCHAR(255) NOT NULL DEFAULT '',
  parent_id    BIGINT       NOT NULL DEFAULT 0 COMMENT '父角色 id（RBAC1 继承，0=根；禁止成环由服务层校验）',
  enabled      TINYINT(1)   NOT NULL DEFAULT 1,
  mutex_group  VARCHAR(64)  NULL COMMENT 'RBAC2 互斥角色组（同组至多持一，留位，运行时校验随 OA）',
  max_users    INT          NULL COMMENT 'RBAC2 基数约束（留位）',
  created_at   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_sys_role_code (code),
  KEY idx_sys_role_parent_id (parent_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='角色（D18）';

-- ③ 权限点（四型：1=DIR 2=MENU 3=BUTTON 4=API）
CREATE TABLE IF NOT EXISTS sys_permission (
  id         BIGINT       NOT NULL AUTO_INCREMENT,
  code       VARCHAR(100) NOT NULL COMMENT '权限标识（资源:操作，如 user:list）；DIR 型固定空串',
  type       TINYINT      NOT NULL COMMENT '1=DIR 2=MENU 3=BUTTON 4=API',
  name       VARCHAR(64)  NOT NULL,
  parent_id  BIGINT       NOT NULL DEFAULT 0 COMMENT '树形父节点（0=根）',
  sort       INT          NOT NULL DEFAULT 0 COMMENT '同级排序',
  path       VARCHAR(255) NOT NULL DEFAULT '' COMMENT 'MENU：前端路由（OA 菜单属性，本期并入）',
  component  VARCHAR(255) NOT NULL DEFAULT '' COMMENT 'MENU：前端组件路径',
  icon       VARCHAR(64)  NOT NULL DEFAULT '',
  enabled    TINYINT(1)   NOT NULL DEFAULT 1,
  created_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_sys_permission_code (code),
  KEY idx_sys_permission_parent_id (parent_id),
  KEY idx_sys_permission_type (type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='权限点（D18；字段膨胀拆 sys_permission_ext）';

-- ④ 用户-角色
CREATE TABLE IF NOT EXISTS sys_user_role (
  id         BIGINT   NOT NULL AUTO_INCREMENT,
  user_id    BIGINT   NOT NULL,
  role_id    BIGINT   NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_sys_user_role_user_id_role_id (user_id, role_id),
  KEY idx_sys_user_role_role_id (role_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='用户-角色（RBAC0）';

-- ⑤ 角色-权限
CREATE TABLE IF NOT EXISTS sys_role_permission (
  id            BIGINT   NOT NULL AUTO_INCREMENT,
  role_id       BIGINT   NOT NULL,
  permission_id BIGINT   NOT NULL,
  created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_sys_role_permission_role_id_permission_id (role_id, permission_id),
  KEY idx_sys_role_permission_permission_id (permission_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='角色-权限（RBAC0）';

-- ⑥ 预留：sys_permission_ext（权限点扩展：路由元信息/租户字段等，字段膨胀时从 sys_permission 拆出）
```

**外键说明**：关系表**不建物理外键**（`sys_user_role`/`sys_role_permission` 由服务层保证一致性 + 联合唯一索引兜底；分库分表友好）；删除角色/权限点前服务层校验关联存在性（有授权则拒绝，错误码 `600003`）。

### 15.4 索引与查询设计

| 查询场景 | 走的索引 | 说明 |
|---|---|---|
| 登录取数（verify） | `uk_sys_user_username` | 点查，唯一索引 |
| 角色展开（继承链） | `idx_sys_role_parent_id` | 递归 CTE/应用层循环（脚手架量级 <100 角色） |
| 用户列表过滤（username/enabled） | `uk_sys_user_username` 前缀 / `idx_sys_user_enabled` | ⚠️过滤条件**下推 SQL**（§4.7 硬约束），禁止全表捞 |
| 菜单树装配 | `idx_sys_permission_parent_id` | 按 ids 批查后内存建树（权限点 <1000） |
| 授权关系查询 | `uk_sys_user_role_user_id_role_id` / `uk_sys_role_permission_role_id_permission_id` / `idx_sys_user_role_role_id` / `idx_sys_role_permission_permission_id` | 双向查询各有索引 |

### 15.5 种子数据设计（`sql/seed-auth-center.sql` / `seed-user-center.sql`，幂等）

| 文件 | 内容 |
|---|---|
| `seed-auth-center.sql`（ai_auth_center） | `oauth2_registered_client` 种子：`user-center-web` 公开客户端（`authorization_code`+`refresh_token`、PKCE 必须、dev/prod 两套 redirect_uri、aud 与服务名一致）；红线 2 数据面——**新系统只在此加一行** |
| `seed-user-center.sql`（ai_user_center） | 角色：`ADMIN`（全权限）/`USER`（基础）；权限点基线：目录"系统管理"→ 菜单"用户管理/角色管理/权限管理"→ 按钮+API 点（`user:*`/`role:*`/`perm:*`，含 `role:assign-perm`、`user:assign-role`）；账号：`admin/admin123`（⚠️演示口令仅本地，README 显著标注）+ 绑定 ADMIN |

### 15.6 生命周期与变更规约

- **容量预期**：用户 <1000、角色 <100、权限点 <2000（OA 级）；无分表分库，`updated_at` 无审计表（OA 升级补操作日志表）。
- **重启不清库**（D6 持久化）；演示数据随种子可重建。
- **变更规约**：脚手架期直接改 `schema*.sql` + 重放（幂等）；进入业务期后**只加列不改列**、变更走增量脚本并在本册登记；SAS 官方两表**永不改列**（升级靠 SAS 版本迁移脚本）。
- **权限生效一致性**：`sys_role_permission`/`sys_user_role` 变更由各系统**内部解析**即时反映（不进 JWT、不出本系统）；`@RequiresPerm` 比对的是本系统内部权限源（§14.4）。

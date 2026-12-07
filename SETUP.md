# 关联操作手册（SETUP）

> 本仓是 `project_ai_v2` 的**专属资产库**（第二个 OpenSpec Store）。
> 通用双仓规范、架构原理、技能挂载全量命令见 `central-ai-assets/SETUP.md`；
> 本文件只解决一件事：**怎么把本仓和 v2 代码仓接起来**，让代码仓保持零污染。

---

## 1. 定位与分工

| 项 | central-ai-assets（主资产库） | 本仓（v2 专属） |
|---|---|---|
| Store id | `central-assets` | `project-ai-v2-assets` |
| specs / changes | 多项目共用（central-control-project 等） | **只放 project_ai_v2** |
| docs / script | `docs/<项目>/<模块>/` | 只有 `docs/project_ai_v2/`、`script/project_ai_v2/sql/` |
| 技能 `skills/`、`.agents/skills/` | **唯一权威**，用户级 junction 指向它 | **不含技能**，两仓共用主库那份 |
| 机器默认 Store | ❌ 本机已 `unset defaultStore`，无默认 | ❌ 同样不设默认，归属一律由代码仓指针声明 |

一句话：**规范归本仓，技能归主库**。技能若复制一份进来，两边 `git pull` 必然漂移。

---

## 2. 前置条件

| 依赖 | 要求 | 检查 |
|---|---|---|
| OpenSpec CLI | **≥ 2.0**（1.x 没有 `store` 子命令） | `openspec --version` |
| Node.js | ≥ 22.20 | `node -v` |
| git | 可访问远端 | `git --version` |
| 主资产库 clone | 仅为技能与通用规范，路径不限 | — |

```powershell
npm install -g @fission-ai/openspec@latest   # 只在版本不足时执行
```

---

## 3. 关联三步（每台机器一次）

设本仓克隆到 `<ASSET_V2>`（本机示例 `C:\CodeFile\project\project_ai_v2_assets`），
v2 代码仓 clones 到 `<CODE>`（本机示例 `C:\CodeFile\project\project_ai_v2`）。

### ① 注册本仓为 Store（机器级）

```powershell
openspec store register <ASSET_V2> --id project-ai-v2-assets
```

- 首次注册会问「是否把该目录变成 Store」——交互终端直接回车；脚本/非交互环境加 `--yes`；
- 会在本仓生成 `.openspec-store/store.yaml`（**入库**，是 Store 身份）；
- 机器注册表在 `%LOCALAPPDATA%\openspec\stores\registry.yaml`（**不入库**，换机器要重做这一步）；
- ⚠️ **不要** `openspec config set defaultStore <任一 Store>`：本机已执行 `openspec config unset defaultStore`，**机器上不再有默认 Store**。这样任何代码仓的归属都必须显式声明（指针文件或 `--store`），从根上杜绝"命令悄悄写到别的资产库"这类隐性回落。
- 代价：没有指针文件的目录会直接报 `root: null`（而不是像以前那样回落到某个默认仓），需先补指针文件。

### ② 代码仓放指针文件（3 行，唯一允许入库的 openspec 文件）

在 `<CODE>/openspec/config.yaml` 写：

```yaml
# OpenSpec Store 指针：specs/changes 落在独立资产库 <ASSET_V2>
store: project-ai-v2-assets
```

同时 `<CODE>/.gitignore` 必须用**通配 + 例外**，不能用 `openspec/`：

```gitignore
openspec/*
!openspec/config.yaml
```

> ⚠️ 坑位：写成 `openspec/` 会把整个目录排除，`!openspec/config.yaml` 例外**不生效**（Git 不会扫描被排除目录内的文件）。必须 `openspec/*`（忽略目录内容但保留目录本身）。

其余本地覆盖段照抄主库手册：

```gitignore
# ===== 本地覆盖（过程产物不入库）=====
CLAUDE.md
openspec/*
!openspec/config.yaml
*.sql
docs/
.dsh/
.agents/
.workbuddy/
.codebuddy/
.trae/
.claude/
.cursor/
.continue/
.aider*
```

### ③ 验证（全部通过才算接好）

在 `<CODE>` 目录执行：

```powershell
openspec list --json
```

期望：

```json
{
  "changes": [],
  "root": {
    "path": "<ASSET_V2 的绝对路径>",
    "source": "declared",
    "store_id": "project-ai-v2-assets"
  }
}
```

| 字段 | 期望值 | 说明 |
|---|---|---|
| `root.path` | 本仓路径 | 为 `null` 说明代码仓没有指针文件，且机器已无默认 Store 可回落 → 补指针 |
| `root.source` | `declared` | 证明是**指针文件**选中；`global_default` 说明该机器仍残留默认配置 |
| `store_id` | `project-ai-v2-assets` | — |

```powershell
openspec doctor --json    # healthy: true、metadata.valid: true、drift 不进不退
git -C <CODE> status --short   # 只允许出现 openspec/config.yaml，不该有 .agents/ 等噪音
```

---

## 4. 为什么不设机器默认 Store

三种选中方式（主库手册 §8.2）：

| 方式 | 命令/文件 | 适用 |
|---|---|---|
| **a) 指针文件**（本仓采用） | `<CODE>/openspec/config.yaml` | 长期固定归属，clone 下来即生效 |
| b) 每次带参数 | `openspec ... --store project-ai-v2-assets` | 临时、偶发；容易漏 |
| c) 切默认 | `openspec config set defaultStore ...` | **已弃用**：本机无默认 Store，避免隐性回落写错仓 |

a 的代价是代码仓多 1 个文件，换来的是"任何人在任何目录跑命令都不会写错仓"。

---

## 5. 技能（不在本仓）

`refactor-flow` 与 6 个 openspec 技能（`openspec`、`openspec-explore`、`openspec-propose`、
`openspec-apply-change`、`openspec-sync-specs`、`openspec-archive-change`）都从**主资产库**挂载。
机器上还没挂的话，按主库手册 §3 ④-A / ④-B 建 junction：

```powershell
$ASSET = '<central-ai-assets 路径>'
$WB    = "$env:USERPROFILE\.workbuddy\skills"
New-Item -ItemType Junction -Path "$WB\refactor-flow" -Target "$ASSET\skills\refactor-flow"
# 6 个 openspec 技能同理，目标为 $ASSET\.agents\skills\<名>
```

> junction 不需要管理员权限。挂完**重启会话**才会出现在技能列表。
> 若某机器策略禁用 junction：退路是在技能目录放薄 `SKILL.md`，正文写"读 `<ASSET>/skills/<名>/SKILL.md` 并遵循"。

---

## 6. 日常操作对照

| 场景 | 动作 | 落点 |
|---|---|---|
| 发起改造 | 在 `<CODE>` 会话里提需求，refactor-flow 接管（G1~G6 闸口逐级确认） | 分析稿/定稿 → 本仓 `docs/project_ai_v2/<模块>/` |
| 新建 change | `openspec new change project-ai-v2-<名>` | 本仓 `openspec/changes/` |
| 查变更状态 | `openspec status --change project-ai-v2-<名>` | 只读 |
| 校验 | `openspec validate project-ai-v2-<名>` | archive 前必须通过 |
| 归档 | `openspec archive project-ai-v2-<名> --yes` | 合入本仓 `openspec/specs/`，change 移入 `changes/archive/YYYY-MM-DD-<名>/` |
| 看规范基线 | `openspec list --specs`、`openspec show <能力名> --type spec` | 本仓 |
| 写 SQL | 手工编辑 | 本仓 `script/project_ai_v2/sql/` |

**命名约定**：change 名与 specs 能力名统一 `project-ai-v2-` 前缀（如 `project-ai-v2-scaffold`、
`project-ai-v2-order-sync`），为将来与主库合并/对照留余地。

**禁止**：
- 在代码仓跑 `openspec init` / `openspec update`（会生成工具目录，污染代码仓）；
- 手改 `openspec/specs/` 基线（只经 `archive` 合入）；
- 把 `docs/`、`*.sql`、`openspec/changes/` 提交进代码仓。

---

## 7. 排障

| 现象 | 原因与处理 |
|---|---|
| `source` 是 `global_default` 而非 `declared` | 该机器还残留默认 Store 配置 → `openspec config unset defaultStore`；并确认代码仓有 `openspec/config.yaml` |
| `root.path` 是 `null` | 代码仓没有指针文件，机器也没有默认可回落 → 补 `<CODE>/openspec/config.yaml` |
| `root.path` 指向另一个资产库 | 指针文件写错了 store id，或该目录残留旧的 `openspec/` → `openspec config get defaultStore` 应为空，并核对指针内容 |
| 代码仓 `git status` 看不到 `config.yaml` | `.gitignore` 写成了 `openspec/` → 改成 `openspec/*` + `!openspec/config.yaml` |
| 代码仓冒出 `.agents/`、`.trae/` 等目录 | 有人在代码仓跑了 `openspec init/update` → 删目录，命令只在资产库跑 |
| `openspec store register` 报已注册 | 注册表是机器级的，换机/重装后重跑 §3① 即可 |
| 报子命令 `store` 不存在 | CLI 是 1.x → 升级到 ≥2.0 |
| 归档跑完但没进本仓 | 命令执行目录缺少指针文件 → 用 `openspec list --json` 先确认 `root.path` |
| 改了技能不生效 / 找不到 7 个技能 | 技能不来自本仓 → 检查主库 junction（§5），改完重启会话 |

---

## 8. 变更记录

| 日期 | 变更 |
|---|---|
| 2026-12-07 | 初版：本仓建立（Store `project-ai-v2-assets`）、指针文件接线、验证清单、排障表 |
| 2026-12-07 | 剔除机器级默认 Store（`openspec config unset defaultStore`）：归属改为纯指针声明，无指针即报 `root: null`；同步修订 §1/§3/§4/§7 |

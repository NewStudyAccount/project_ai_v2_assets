# project_ai_v2_assets（project_ai_v2 专属资产库）

> **本仓如何与代码仓关联 → [SETUP.md](SETUP.md)**（注册 Store、指针文件、验证清单、排障表）。
> 双仓模式的**第二个 OpenSpec Store**，只服务 `project_ai_v2` 一个代码仓。
> 通用架构原理与技能挂载全量命令以 [central-ai-assets/SETUP.md](../central-ai-assets/SETUP.md) 为准；本文件只说明本仓的增量差异。

## 与 central-ai-assets 的分工

| 项 | central-ai-assets | 本仓 |
|---|---|---|
| OpenSpec Store id | `central-assets` | `project-ai-v2-assets`（**本机不设默认 Store**，靠代码仓指针声明） |
| specs / changes | 多项目共用（central-control-project 等） | **只放 project_ai_v2** |
| docs / script | `docs/<项目>/<模块>/`（多项目） | 同样分层，但只放 `project_ai_v2` |
| 技能 `skills/`、`.agents/skills/` | **权威所在**，用户级 junction 指向它 | **不放技能**，避免两份漂移 |

> 技能不随 Store 拆：`refactor-flow` 与 6 个 openspec 技能仍由 central-ai-assets 的 junction 提供，两仓共用。

## 目录

| 目录 | 内容 |
|---|---|
| `openspec/config.yaml` | 中文 context/rules（项目背景、命名前缀 `project-ai-v2-`、工作流约定） |
| `openspec/specs/<能力名>/spec.md` | 行为规范基线，**只经 `openspec archive` 合入**，不手改 |
| `openspec/changes/<change名>/` | 活动变更；归档进 `changes/archive/YYYY-MM-DD-<名>/` |
| `docs/project_ai_v2/<模块>/` | 分析稿（`-analysis.md`）与设计定稿（`-design.md`）、契约、接入、测试文档 |
| `script/project_ai_v2/sql/` | 数据库 DDL |

## 接入（每台机器一次）

```powershell
# 1. 注册本仓为第二个 Store
openspec store register <本仓路径> --id project-ai-v2-assets

# 2. 机器上不设默认 Store（如需清除残留：openspec config unset defaultStore）
#    让 project_ai_v2 代码仓用"指针文件"选中本 Store：
#    在代码仓放 openspec/config.yaml，内容一行：
#      store: project-ai-v2-assets
#    并在代码仓 .gitignore 用
#      openspec/*
#      !openspec/config.yaml
#    代替 openspec/（否则目录被整体忽略，例外不生效）

# 3. 验证（在代码仓目录执行，应解析到本仓）
openspec list --json
```

> 也可不改代码仓：每次命令带 `--store project-ai-v2-assets`。指针文件只影响该文件所在仓，是 SETUP.md §4 允许的唯一例外。

## 约定

- `openspec/specs/` 只经 `openspec archive` 合入，不手改基线；
- 文档与 SQL 只在本仓编辑，代码仓侧同名文件不入库（代码仓 `docs/`、`*.sql`、`openspec/` 均已忽略）；
- change 名与 specs 能力名统一带 `project-ai-v2-` 前缀；
- 提交信息带范围前缀：`docs(scaffold): …`、`openspec: …`。

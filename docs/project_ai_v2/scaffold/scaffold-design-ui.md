> 本文是 `scaffold-design.md`（设计定稿）**分册 5/8：前端风格设计**（2026-12-14 新增设计域，编 **§13**；其余分册章节号不变）。
> 章节号与全集一致（不重编），跨分册引用（§x.y / 红线 N / D N）按总纲「文档索引」跳转；全局红线见总纲 §3.3。

---

## 13. 前端风格设计（console / portal 共用令牌，布局各异）

> 2026-12-14 新增定案：组件方案 **Element Plus**、基调 **现代简洁·亮色**（暗色仅预留令牌位，本期不实现）。

### 13.1 设计原则

1. **一致**：设计令牌跨前端**逐字段一致**（前端的"§4.5 契约"），实现各前端自带（复制即得，系统自治 §4.4）。
2. **克制**：单一主色 + 灰阶承载层次；彩色只出现在状态与主操作上。
3. **信息密度**（console 优先）：紧凑间距、表格优先、少装饰。
4. **可复制**：新系统复制 `frontend/console-web` 即获得同风格（§4.6 六步）。

### 13.2 设计令牌（`src/styles/tokens.css`，CSS 变量）

**色彩（亮色；灰阶取 Slate 系）**：

| 令牌 | 值 | 用途 |
|---|---|---|
| `--color-primary` / `-hover` / `-active` / `-light-bg` | `#2563EB` / `#1D4ED8` / `#1E40AF` / `#EFF6FF` | 主操作、链接、选中态 |
| `--color-success` / `--color-warning` / `--color-danger` / `--color-info` | `#16A34A` / `#D97706` / `#DC2626` / `#0284C7` | 语义状态 |
| `--color-success-bg` / `-warning-bg` / `-danger-bg` / `-info-bg` | `#DCFCE7` / `#FEF3C7` / `#FEE2E2` / `#E0F2FE` | 语义浅底（状态胶囊、反馈条；2026-12-14 随风格图补登） |
| `--color-bg-page` / `--color-bg-card` / `--color-border` | `#F8FAFC` / `#FFFFFF` / `#E2E8F0` | 页面 / 卡片 / 描边 |
| `--color-text-primary` / `-secondary` / `-muted` | `#0F172A` / `#475569` / `#94A3B8` | 文本三级 |
| `--gray-50 … --gray-900` | `#F8FAFC … #0F172A` | 灰阶 10 档（50–900） |

- **字体**：UI `-apple-system, "Segoe UI", "Microsoft YaHei", sans-serif`；代码 `"JetBrains Mono", Consolas, monospace`。字号阶梯 `12 / 13 / 14（正文）/ 16 / 20 / 24 / 30`，行高 1.5。
- **间距**（4px 基准网格）：`4 / 8 / 12 / 16 / 24 / 32 / 48`。
- **圆角**：`sm 4 / md 8 / lg 12 / full 999`（按钮 6、卡片 8、弹窗 12）。
- **阴影**：sm `0 1 2 rgba(15,23,42,.06)`、md `0 4 12 rgba(15,23,42,.08)`、lg `0 12 32 rgba(15,23,42,.12)`（卡片 md、弹层 lg、按钮无阴影）。
- **动效**：`150ms` 微交互 / `250ms` 弹层，`cubic-bezier(.4,0,.2,1)`；只动 opacity/transform。
- **断点**：`sm 640 / md 768 / lg 1024 / xl 1280`。
- **暗色预留**：`[data-theme="dark"]` 令牌覆盖块以注释占位，**本期不实现切换**。

### 13.3 布局系统

| 系统 | 布局 | 规格 |
|---|---|---|
| console（管理端） | 三段式：侧边栏 + 顶栏 + 内容区 | 侧边栏 240px（折叠 64px，logo + 导航树）；顶栏 48px（面包屑 + 用户下拉）；内容区内边距 24px，卡片承载、栅格 24 列 |
| portal（门户端） | 顶栏 + 内容/hero + 页脚 | 顶栏 64px（logo + 导航 + 登录态）；内容最大宽 1200px 居中；hero 大留白、单主色点缀 |

### 13.4 组件风格基线（Element Plus 主题映射）

- **主题桥接**：`element-override.css` 把 `--el-color-primary` 等映射到自有令牌（如 `--el-color-primary: var(--color-primary)`）——组件库只做行为，**视觉由令牌裁决**；**禁止**在页面里散写色值。
- **按钮**：主按钮 primary 实心 / 次按钮描边 / 文字按钮；高 32（默认）、36（页面主操作）；圆角 6。
- **表单**：label 左置 96px（弹窗内上置）；输入高 32；校验失败行内即时提示（danger 色）。
- **表格**：无斑马纹、行 hover 用 `--color-primary-light-bg`、表头底 `--gray-50` 加粗、分页右下、操作列固定右。
- **卡片/弹窗**：卡片白底 + 1px 边框 + md 阴影 + 圆角 8；Dialog 圆角 12 + lg 阴影，遮罩 `rgba(15,23,42,.45)`。
- **反馈**：Message 顶部居中 2.4s；错误文案一行讲清"发生了什么 + 怎么办"。
- **空状态/加载**：图标 + 一句话 + 可选主按钮；列表加载优先骨架屏。
- **图标**：`@element-plus/icons-vue`，尺寸 16/20；**不得**用 emoji 当图标。

### 13.5 页面风格

| 页面 | 风格 |
|---|---|
| `LoginView.vue`（跳转授权入口页，凭证表单只在 auth-center） | 居中卡片 360px：logo + 系统名 + 一句说明 + 主按钮"登录"（跳授权端点）；页面底色 `--color-bg-page` |
| `HomeView.vue` | console：统计卡片行 + 最近列表（演示 hello 调用结果）；portal：hero + 功能卡片栅格 |
| auth-center `static/login.html` | 沿用**同一套令牌**（内联 CSS 变量拷贝，逐字段一致）：同款居中卡片 / 输入 / 按钮，保证跳转无视觉断层 |

### 13.6 响应式与可访问性

- **console**：`<1024` 侧边栏自动折叠为图标栏；表格横向滚动；不做移动端深度适配。
- **portal**：栅格 24 → 12 → 1 列；`<768` 顶栏折叠为汉堡菜单。
- **可访问性基线**：文本对比度 ≥ 4.5:1；焦点可见（primary 2px 外描边）；按钮可键盘触发。

### 13.7 契约口径与落点

- **设计令牌 = 前端的 §4.5 契约**：`tokens.css` 跨前端**逐字段一致**、实现各前端自带（复制即得），**不得**跨前端共享代码（§4.4 系统自治口径）；改令牌 = 契约变更，console/portal **同步改**。
- **落点**（§4.6 树）：`src/styles/{tokens.css, base.css, element-override.css}`；组件库依赖登记见 §3.2（arch 分册）；**风格对照页 = 资产仓 `scaffold/style-guide.html`**（设计资产，不入代码仓；令牌实况 + Element Plus 映射 + console/portal/组件基线图，与本文逐字段同源）。
- **工程检查项**（S4 review）：页面/组件内**不得**散写色值与魔法间距（一律走令牌）；`element-override.css` 是唯一允许出现 `--el-*` 覆盖的地方。

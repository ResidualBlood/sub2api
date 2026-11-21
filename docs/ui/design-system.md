# Sub2API 设计系统

> 人读规范，不是构建产物。Token 与样式事实来自 `frontend/tailwind.config.js`、`frontend/src/style.css`。页面清单见 [README.md](README.md)。

## 1 定位与范围

- 框架：Tailwind CSS，dark mode 用 `class` 策略（`darkMode: 'class'`，tailwind.config.js）。
- 管什么：色彩、字体、阴影/动效、圆角等 Token。
- 不管什么：页面布局、业务文案。

## 2 色彩

主色为 Teal/Cyan 青色系，辅助色与深色背景为 slate 系（`frontend/tailwind.config.js:8-52`）。

| Token | 值（500 档） | 用途 |
|---|---|---|
| `primary.*` | `#14b8a6`（50–950 十档） | 主色（按钮、强调、渐变） |
| `accent.*` | `#64748b` | 辅助色（次级文字、边框） |
| `dark.*` | `#64748b`（深色模式背景阶） | 深色模式背景/前景 |

渐变：`gradient-primary` = `linear-gradient(135deg, #14b8a6 0%, #0d9488 100%)`，`gradient-dark` = `#1e293b → #0f172a`（tailwind.config.js:76-81）。未实测 WCAG 对比度，此处只登记色值来源，不声称达标。

## 3 字体

`fontFamily.sans` = `system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif`；`fontFamily.mono` = `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`（tailwind.config.js:52-63）。

## 4 阴影与圆角

| Token | 值 |
|---|---|
| `glass` | `0 8px 32px rgba(0,0,0,0.08)` |
| `glass-sm` | `0 4px 16px rgba(0,0,0,0.06)` |
| `glow` / `glow-lg` | `0 0 20px/40px rgba(20,184,166,0.25/0.35)` |
| `card` / `card-hover` | `0 1px 3px …` / `0 10px 40px rgba(0,0,0,0.08)` |
| `borderRadius.4xl` | `2rem` |

来源 `frontend/tailwind.config.js:64-74,96-98`。

## 5 动效

`animation` 与 `keyframes`（tailwind.config.js:82-94）：`fade-in`、`slide-up`、`slide-down`、`slide-in-right`、`scale-in`、`pulse-slow`、`shimmer`、`glow`。

## 6 状态语义

状态颜色通过 Tailwind 语义色（如 `text-red-*`/`bg-green-*` 等）表达，由 `StatusBadge.vue`、`GroupBadge.vue`、`PlatformTypeBadge.vue` 等通用组件统一（`frontend/src/components/common/`）。未核实有独立的语义 Token 表，实际色值以组件实现为准。

## 7 Token 表

命名沿用 Tailwind 约定（`类别-色阶`，如 `primary-500`、`dark-700`），未引入独立 design-token 层。新增颜色只扩 `tailwind.config.js` 的 `theme.extend.colors`，不散落在组件内联样式。

## 8 组件规矩

- 通用组件（对话框、表格、分页、状态徽章、Toast、LoadingSpinner 等）在 `frontend/src/components/common/`，页面优先复用，不在页面内复制。
- 图标统一走 `frontend/src/components/icons/Icon.vue`（按名渲染），支付商标在 `frontend/src/assets/icons/`。
- 破坏性操作复用 `ConfirmDialog.vue`，保留一次「确定/取消」。

## 9 无障碍与已知限制

- 键盘可达与焦点、非文本对比度均未系统实测，此处标「未核实」，不写成已达标。
- 深色模式由 `.dark` 类切换（`frontend/src/style.css`），`color-scheme` 随主题切换。

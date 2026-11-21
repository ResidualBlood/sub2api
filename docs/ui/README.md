# Sub2API 页面清单

> 回答「有哪些页面、从哪进、谁能看」。视觉与 Token 见 [design-system.md](design-system.md)。页面源码在 `frontend/src/views/`（87 个 `.vue`），路由在 `frontend/src/router/`。

## 1 页面分区

| 分区 | 目录 | 数量（`.vue`） | 谁能看 |
|---|---|---|---|
| 管理端 | `frontend/src/views/admin/` | 49（含 `affiliates/`、`ops/`、`orders/`、`settings/` 子目录） | 管理员 |
| 认证 | `frontend/src/views/auth/` | 12 | 未登录 / 登录流程 |
| 用户端 | `frontend/src/views/user/` | 20 | 已登录用户 |
| 公开页 | `frontend/src/views/public/` | 1（LegalDocumentView） | 公开 |
| 初始化向导 | `frontend/src/views/setup/` | 1（SetupWizardView） | 首次部署 |

## 2 管理端页面（`views/admin/`）

主要页面（顶层 `.vue`）：

| 页面 | 文件 | 用途 |
|---|---|---|
| 仪表盘 | `DashboardView.vue` | 总览指标 |
| 账号 | `AccountsView.vue` | 上游账号/渠道管理 |
| 分组 | `GroupsView.vue` | 分组与模型路由 |
| 用户 | `UsersView.vue` | 用户管理 |
| 密钥 | —（见 `views/admin/` 相关） | API Key 管理 |
| 渠道 | `ChannelsView.vue` | 渠道管理 |
| 渠道监控 | `ChannelMonitorView.vue` | 渠道监控 V1 |
| 代理 | `ProxiesView.vue` | 代理管理 |
| 卡密 | `RedeemView.vue` | 卡密管理 |
| 优惠码 | `PromoCodesView.vue` | 优惠码管理 |
| 订阅 | `SubscriptionsView.vue` | 订阅管理 |
| 用量 | `UsageView.vue` | 用量记录 |
| 公告 | `AnnouncementsView.vue` | 公告管理 |
| 审计日志 | `AuditLogView.vue` | 操作审计 |
| 备份 | `BackupView.vue` | 备份恢复 |
| 插件 | `PluginsView.vue` | 本地进程插件 |
| 风控 | `RiskControlView.vue` | 风控中心 |
| 设置 | `SettingsView.vue` | 系统设置 |

子目录：`orders/`（支付订单）、`ops/`（运维监控）、`settings/`（设置子页）、`affiliates/`（邀请返利）。

## 3 用户端页面（`views/user/`）

| 页面 | 文件 | 用途 |
|---|---|---|
| 用户仪表盘 | `DashboardView.vue` | 个人用量/概览 |
| 密钥 | `KeysView.vue` | API Key 自助管理 |
| 用量 | `UsageView.vue` | 用量记录 |
| 订阅 | `SubscriptionsView.vue` | 我的订阅 |
| 卡密兑换 | `RedeemView.vue` | 兑换 |
| 渠道状态 | `ChannelStatusView.vue` / `ChannelStatusV1View.vue` / `ChannelStatusV2View.vue` | 渠道可用状态 |
| 可用渠道 | `AvailableChannelsView.vue` | 可用渠道列表 |
| 支付 | `PaymentView.vue` / `PaymentQRCodeView.vue` / `PaymentResultView.vue` / `AirwallexPaymentView.vue` / `StripePaymentView.vue` / `StripePopupView.vue` / `UserOrdersView.vue` | 支付与订单 |
| 返利 | `AffiliateView.vue` | 邀请返利 |
| 个人资料 | `ProfileView.vue` | 资料与身份绑定 |
| 批量生图指引 | `BatchImageGuideView.vue` | 批量生图引导 |

## 4 认证页面（`views/auth/`）

登录/注册（`LoginView.vue`、`RegisterView.vue`）、2FA/邮箱验证（`EmailVerifyView.vue`）、找回/重置密码（`ForgotPasswordView.vue`、`ResetPasswordView.vue`）、各 OAuth 回调（`LinuxDoCallbackView.vue`、`WechatCallbackView.vue`、`WechatPaymentCallbackView.vue`、`OidcCallbackView.vue`、`DingTalkCallbackView.vue`、`OAuthCallbackView.vue`、`DingTalkEmailCompletionView.vue`）。

## 5 共用组件与导航

| 组件/区域 | 位置 | 说明 |
|---|---|---|
| 布局 | `frontend/src/components/layout/` | 顶栏/侧栏等布局 |
| 通用组件 | `frontend/src/components/common/` | 对话框（BaseDialog/ConfirmDialog）、数据表（DataTable）、分页、状态徽章（StatusBadge）、Toast、LoadingSpinner 等 |
| 账号组件 | `frontend/src/components/account/` | 账号表单/测试/用量 |
| 密钥组件 | `frontend/src/components/keys/` | 密钥编辑/批量 |
| 图标 | `frontend/src/components/icons/`（`Icon.vue` + `index.ts`）+ `frontend/src/assets/icons/`（支付图标 svg） | 图标与支付商标 |

## 6 设计系统

Token、色彩、字体、密度、状态语义统一写在 [design-system.md](design-system.md)。本文件只写「哪个页面用了什么」，不写具体色值。

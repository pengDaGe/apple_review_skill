# 报告样例

预审输出照这个结构。条款号保留，证据写路径。没有证据的项放进「需人工确认」或「未覆盖」，不要写成通过。

```markdown
# App Store 预审报告

- 工程：ios/Runner（Flutter）
- 技术栈：Flutter，iOS 最低版本见 ios/Podfile
- 产品面：自有账号 + 微信登录、自动续期订阅、无 UGC、无儿童类别、无健康数据
- 指南基准：2026-10-16
- 结论：阻断 2 / 高风险 1 / 需人工确认 4

## 阻断

### 4.8 第三方主登录缺少 Sign in with Apple
- 证据：`lib/pages/login_page.dart` 只有微信登录按钮；全仓库无 `ASAuthorizationAppleIDProvider` 或 `sign_in_with_apple`。
- 原因：微信被用作创建主账号的登录方式，指南要求同时提供同等登录选项。
- 建议：在同一登录屏增加同等权重的 Sign in with Apple。

### 5.1.1(v) 可以注册，但不能在 App 内删除账号
- 证据：`lib/pages/register_page.dart` 有注册；`lib/pages/settings_page.dart` 只有「退出登录」，无删除账号入口或接口。
- 原因：支持创建账号就必须在 App 内提供删除功能。退出登录不算删除。
- 建议：在设置中提供删除账号，并调用会删除或发起删除的后端接口。

## 高风险

### 3.1.2(c) 订阅页没有写明如何取消
- 证据：`lib/pages/paywall_page.dart` 展示了 `displayPrice` 和「按月自动续费」，没有取消方式说明。
- 原因：订阅前需要说清权益、周期、价格、自动续费和取消方式。
- 建议：在购买按钮上方补充「可在系统设置的订阅中取消」。

## 需人工确认

- 2.1(a) 仓库不能证明没有崩溃。提交前用真机走通注册、购买和恢复购买。
- 2.1(a) 未找到演示账号说明。在 App Store Connect 审核备注填写可用账号，或提供全功能演示模式。
- 2.3.3 仓库没有商店截图。截图需展示使用中的界面，不能只有启动页或登录页。
- 5.1.1(i) `lib/pages/about_page.dart` 有隐私政策 URL。页面是否写清收集项、微信 SDK 和删除方式，需要打开该链接核对。

## 通过

- 5.1.1(ii) `ios/Runner/Info.plist` 的相机、相册用途字符串说明了具体场景。
- 3.1.1 订阅购买走 `in_app_purchase`，未见数字商品的自建支付。
- 3.1.1 `lib/pages/paywall_page.dart` 有「恢复购买」，并调用 `restorePurchases`。
- 2.5.19 Release 路径未发现审核专用开关；调试入口包在 `kDebugMode` 中。

## 不适用

- 1.2 用户生成内容：没有发帖、评论或公开上传。
- 1.3 / 5.1.4 儿童类别：未见儿童向定位。
- 5.4 VPN、5.1.3 HealthKit：未集成。

## 未覆盖

- 未运行 App，未查看 App Store Connect 的年龄分级、关键词和审核备注。
- 未逐条核对隐私政策正文。
```

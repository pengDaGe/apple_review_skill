# 取证位置

先认技术栈，再搜。命中 Android 目录时不要把它当成 iOS 证据。共享文案（例如 `lib/`、`src/`、`assets/`）要确认会打进 Apple 包。

## 认工程

| 信号 | 技术栈 |
| --- | --- |
| `*.xcodeproj` 且业务是 Swift/ObjC，无 `pubspec.yaml` / `package.json` 的 RN 依赖 | 原生 iOS |
| `pubspec.yaml` 且存在 `ios/Runner` | Flutter |
| `package.json` 且存在 `ios/` 与 `react-native` | React Native |
| `ProjectSettings/ProjectVersion.txt` 或 `Assets/` + `ios/` 导出工程 | Unity |
| 以上同时存在 | 混合，分别取证 |

Apple 平台重点目录：`ios/`、`macos/`、`*.xcworkspace`、`*.xcodeproj`。

## 各栈落点

原生：

- 权限与展示名：`Info.plist`、`*.xcconfig`、target 的 Build Settings、`InfoPlist.strings`
- 隐私清单：`PrivacyInfo.xcprivacy`
- 能力：`*.entitlements`
- 依赖：`Podfile`、`Package.resolved`、`Cartfile`

Flutter：

- `ios/Runner/Info.plist`、`ios/Runner/PrivacyInfo.xcprivacy`、`ios/Runner/*.entitlements`
- `pubspec.yaml`、`ios/Podfile.lock`
- 业务多在 `lib/`。插件可能只在 iOS 原生侧申请权限，plist 仍以 `ios/Runner` 为准

React Native：

- `ios/<AppName>/Info.plist`、隐私清单、entitlements
- `package.json`、`ios/Podfile.lock`
- 业务在 `src/` 或 `app/`。`app.json` / `Info.plist` 插件（如 `react-native-permissions`）会生成用途字符串，两处都要看

Unity：

- 导出后的 `Info.plist`，以及 `ProjectSettings` 里的 iOS usage description
- 插件清单、`Assets/Plugins/iOS`

## 搜什么

权限与隐私：

- `NSCameraUsageDescription`、`NSMicrophoneUsageDescription`、`NSPhotoLibraryUsageDescription`、`NSPhotoLibraryAddUsageDescription`
- `NSLocationWhenInUseUsageDescription`、`NSLocationAlwaysAndWhenInUseUsageDescription`
- `NSUserTrackingUsageDescription`、`NSBluetoothAlwaysUsageDescription`、`NSContactsUsageDescription`
- `NSFaceIDUsageDescription`、`NSMotionUsageDescription`、`NSHealthShareUsageDescription`、`NSHealthUpdateUsageDescription`
- `PrivacyInfo.xcprivacy`、`NSPrivacyTracking`、`NSPrivacyAccessedAPITypes`
- `ATTrackingManager`、`AppTrackingTransparency`、`ASIdentifierManager`

账号与登录：

- `ASAuthorizationAppleIDProvider`、`AuthenticationServices`、`SignInWithApple`
- `GIDSignIn`、`FBSDKLogin`、`微信`、`WechatOpenSDK`、`GoogleSignIn`
- 删除账号：`deleteAccount`、`注销`、`删除账号`、`deactivate`

支付：

- `StoreKit`、`Product.purchase`、`restoreCompletedTransactions`、`AppStore.sync`、`restorePurchases`
- `in_app_purchase`、`react-native-iap`、`UnityPurchasing`
- 非 IAP：`Stripe`、`Alipay`、`WeChatPay`、`PayPal`、`license`、`激活码`、`兑换码`
- 外链：`ExternalPurchase`、`itms-apps`、网页收银台 URL

审核高发：

- `SKStoreReviewController`、`requestReview`、`itms-apps://`
- `UIBackgroundModes`、`WKWebView`、`webview_flutter`、`react-native-webview`
- `NSAllowsArbitraryLoads`
- `TODO`、`FIXME`、`Lorem`、`Coming soon`、`敬请期待`、`Beta`
- `isReview`、`hiddenFeature`、`#if DEBUG`
- `NEVPNManager`、`HealthKit`、`HomeKit`

搜完后打开命中文件，确认该代码会进入 Release / App Store 配置，而不是测试 target。

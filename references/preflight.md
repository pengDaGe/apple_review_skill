# 提交前必查

每次预审都跑完本文件。专项细节在 safety / performance / business / design / legal。这里只保留会因为疏忽直接打回、且多半能在仓库里看到的项。

指南「提交之前」里这些项代码看不全，一律标 **需人工确认**，不要标通过：

- 真机崩溃与明显 bug（2.1(a)）
- App Store Connect 元数据、截图、预览、副标题、关键词、年龄分级（2.3）
- 开发者联系信息是否最新（1.5，Connect 侧）
- 演示账号或全功能演示模式，以及审核所需硬件/二维码（2.1(a)）
- 审核期间后台服务是否在线（提交之前）
- 非显而易见功能与内购的审核备注（2.3.1(a)）
- 需要监管审批的附件

## 占位与未完成内容

- 条款：2.1(a)、2.2
- 拒审后果：占位文本、空白页、临时内容、Beta/演示版会被拒。Beta 应走 TestFlight。
- 仓库里看什么：用户可见字符串、本地化文件、启动页、商店描述草稿。搜索 `TODO`、`FIXME`、`Lorem`、`Coming soon`、`敬请期待`、`测试`、`TestFlight`、`Beta`、`placeholder`、`xxx`、明显测试价格。
- 通过条件：用户可见路径没有占位文案；Beta 字样只出现在内部注释或不参与编译的脚本。
- 常见误报：注释、测试目标、CHANGELOG、内部调试面板（若该面板会打进正式包，则不是误报，转 2.5.19）。

## 权限用途字符串

- 条款：5.1.1(ii)、5.1.5
- 拒审后果：调用受保护 API 却没有用途说明，或说明空泛、与功能不符，会被拒。
- 仓库里看什么：所有会打进包的 `Info.plist` / `InfoPlist.strings`，以及生成 plist 的配置（Flutter `Info.plist`、RN `Info.plist`、Unity `Info.plist`）。对照实际调用的权限 API。常见键：`NSCameraUsageDescription`、`NSMicrophoneUsageDescription`、`NSPhotoLibraryUsageDescription`、`NSPhotoLibraryAddUsageDescription`、`NSLocationWhenInUseUsageDescription`、`NSLocationAlwaysAndWhenInUseUsageDescription`、`NSUserTrackingUsageDescription`、`NSBluetoothAlwaysUsageDescription`、`NSContactsUsageDescription`、`NSCalendarsUsageDescription`、`NSFaceIDUsageDescription`、`NSMotionUsageDescription`、`NSSpeechRecognitionUsageDescription`、`NSHealthShareUsageDescription`、`NSHealthUpdateUsageDescription`。
- 通过条件：每处实际使用的受保护能力都有对应键；文案说明具体用途，不是「需要使用相机」这类空话；有本地化时各语言都有。
- 常见误报：SDK 在原生层调用但 Dart/JS 没写 API。以最终 iOS 工程的 plist 和原生依赖为准。只在 macOS 不用的 iOS 键不必报。

## 隐私清单

- 条款：5.1（隐私清单是隐私披露的配套要求）
- 拒审后果：缺少 `PrivacyInfo.xcprivacy`，或 Required Reason API、追踪域名与实际 SDK 不符，审核或上传会失败。
- 仓库里看什么：`PrivacyInfo.xcprivacy`、Podfile/Package.resolved/pubspec/package.json 里的统计、广告、崩溃 SDK。对照 `NSPrivacyAccessedAPITypes`、`NSPrivacyTracking`、`NSPrivacyTrackingDomains`、`NSPrivacyCollectedDataTypes`。
- 通过条件：主 App 有隐私清单；声明的追踪与收集项能对上依赖；使用了 UserDefaults、文件时间戳、磁盘空间、系统启动时间等 Required Reason API 时写了原因。
- 常见误报：第三方 pod 自带隐私清单，主工程没有汇总声明不等于自动失败。主工程自己调用了 Required Reason API 却没有任何清单，才是问题。

## 账户与注销

- 条款：5.1.1(v)
- 拒审后果：支持创建账号却不能在 App 内发起删除，会被拒。没有基于账号的重要功能却强制登录，也会被拒。
- 仓库里看什么：注册、登录、设置、账号页。搜索注销、删除账号、delete account、deactivate、close account。
- 通过条件：创建账号的路径旁边，App 内能发起删除（可以是提交申请后异步完成，但入口必须在 App 内）。仅浏览内容时可以不登录。
- 常见误报：只读「退出登录」。退出不是删除。企业/教育强制使用现有机构账号时，删除义务可能在机构侧，标需人工确认并说明依据。

## 第三方登录

- 条款：4.8
- 拒审后果：用第三方或社交登录建立主账号，却没有同等的其他登录选项（实务中为 Sign in with Apple），会被拒。
- 仓库里看什么：Google、Facebook、微信、微博、X、LinkedIn、Amazon 登录 SDK，以及 `AuthenticationServices` / `ASAuthorizationAppleIDProvider`。按钮是否同一屏、同一权重。
- 通过条件：存在第三方主登录时，同一账号流程提供 Sign in with Apple，且不是更小或更隐藏。或者命中例外：仅公司自有账号、教育/企业现有账号、政府电子证件、特定第三方服务的客户端。
- 常见误报：微信仅用于分享，不是主账号登录。登录只是绑定已有自有账号。例外必须在报告里写明看到的证据，不能默认套用。

## 数字内容与 IAP

- 条款：3.1.1、3.1.3
- 拒审后果：解锁功能、订阅、虚拟货币、关卡、去广告等数字商品，不用 App 内购买，会被拒。许可证密钥、二维码、加密货币解锁数字功能同样不行。
- 仓库里看什么：StoreKit / `Product.purchase` / `in_app_purchase` / `react-native-iap`，以及 Stripe、支付宝、微信支付、PayPal、自建订单、license、兑换码、激活码。
- 通过条件：数字解锁走 IAP。实体商品或 App 外服务走 Apple Pay 或外部支付，且没有把外部支付用于数字内容。阅读器、多平台已购内容、企业服务、一对一实时服务等例外只在看到对应产品形态时引用，并标需人工确认店面与授权。
- 常见误报：实体电商使用微信支付。多平台账号同步「已在其他端购买」的内容，同时 iOS 也提供 IAP（3.1.3(b)）。美国店面外链不是其他店面的通行证。

## 订阅披露

- 条款：3.1.2(c)、4.9
- 拒审后果：订阅前没有说清权益、周期、价格、自动续费和取消方式，会被拒或要求改。
- 仓库里看什么：付费墙、订阅页文案与本地化。至少应能找到周期、价格或价格占位（来自 StoreKit 商品）、权益、自动续订说明、如何取消。
- 通过条件：购买按钮前这些信息在界面上，而不是只在隐私政策里。试用要写明时长和结束后的费用。
- 常见误报：价格完全由 StoreKit 商品本地化展示，代码里没有写死金额。此时确认界面会展示商品 `displayPrice` 即可，不要因为没有硬编码价格而报阻断。

## 恢复购买

- 条款：3.1.1
- 拒审后果：可恢复的内购（非消耗型、自动续期订阅）没有恢复机制，会被拒。
- 仓库里看什么：`restoreCompletedTransactions`、`AppStore.sync`、`restorePurchases`，以及设置或付费墙上的「恢复购买」。
- 通过条件：非消耗型或订阅存在时，App 内有恢复入口，并且调用了恢复 API。
- 常见误报：仅消耗型商品。消耗型不要求恢复，但报告里要说明只看到消耗型。

## 追踪

- 条款：5.1.2(i)
- 拒审后果：跟踪用户或访问 IDFA，却没有通过 ATT 获得许可，会被拒。不得用奖励强迫用户打开跟踪。
- 仓库里看什么：广告/归因 SDK（AdSupport、AppTrackingTransparency、Adjust、AppsFlyer、Firebase Analytics 的广告标识、广点通、穿山甲等），`ATTrackingManager` 或 `AppTrackingTransparency`，plist 的 `NSUserTrackingUsageDescription`。
- 通过条件：有追踪就有用途字符串和授权请求，且授权前不读取 IDFA。拒绝后仍可使用 App。
- 常见误报：崩溃统计本身不等于追踪。SDK 文档写明会取 IDFA 时按追踪处理。

## 权限要挟

- 条款：5.1.1(iv)、5.1.2(i)、4.5.4
- 拒审后果：不授权定位、通知、追踪或通讯录就无法使用核心功能，会被拒。
- 仓库里看什么：权限被拒后的分支。是否 `exit`、清空页面、或循环弹窗。定位被拒时是否允许手动输入。
- 通过条件：拒绝后核心浏览或主流程仍可用；授权只用于对应功能。
- 常见误报：地图、导航、打卡类 App 的核心功能就是定位。仍应提供说明，并检查是不是连无关页面也被锁死。标高风险而不是自动阻断，除非看到拒绝后直接不可用。

## 评分弹窗

- 条款：5.6.1、3.2.2(x)
- 拒审后果：自定义评分弹窗会被拒。不得强迫评分后才能使用功能。
- 仓库里看什么：`SKStoreReviewController` / `requestReview`，以及自建「去 App Store 评分」弹窗、`itms-apps://` 评价链接在启动时强制出现。
- 通过条件：邀请评分使用系统 API；没有「评分才能继续」。设置里的「给我们评分」链接可以存在，但不能阻断功能。
- 常见误报：设置页一个评分入口。这通常允许。阻断的是自定义弹窗和功能门禁。

## 推送营销

- 条款：4.5.4
- 拒审后果：把推送当必需；用推送发促销但没有明确同意和关闭方式，会被拒。推送不得承载敏感个人数据。
- 仓库里看什么：推送注册是否挡住主流程；营销/活动通知的开关文案；是否把验证码、密码、病历放进通知 payload 的客户端假设。
- 通过条件：拒绝通知后 App 仍可用；营销类有单独同意和关闭。
- 常见误报：订单状态、聊天消息等事务通知。仍确认没有把通知设为使用前提。

## 后台与敏感框架

- 条款：2.5.1、2.5.4
- 拒审后果：后台模式或 HomeKit、HealthKit 等与描述用途不符，会被拒。
- 仓库里看什么：`UIBackgroundModes`（audio、location、voip、fetch、remote-notification、processing）、HealthKit、HomeKit entitlement 与实际功能。
- 通过条件：每项后台模式都能对应到可见功能。没有音频播放却开 audio，标阻断。
- 常见误报：remote-notification 仅用于普通推送。这是常见且合理的。location 常驻后台需要看到持续定位功能，否则高风险。

## 隐藏功能

- 条款：2.5.19、2.3.1(a)
- 拒审后果：隐藏、休眠、未文档化功能，或审核时开关不同行为，会导致下架甚至封号。
- 仓库里看什么：`#if DEBUG` 以外仍会进 Release 的调试菜单、摇一摇、特殊手势、`isReview`、`hiddenFeature`、远程配置打开的未公开付费或内容开关。
- 通过条件：Release 配置不包含未在界面或审核备注中说明的功能入口。远程开关只关已公开功能，不投放另一套 App。
- 常见误报：`#if DEBUG` 且 Release 编译排除。日志开关。需要确认没有 `DEBUG` 在 Release 仍为 1。

## 网页壳

- 条款：4.2、4.2.2、2.5.6
- 拒审后果：只是重新包装的网站、目录、链接合集，会被拒。浏览网页应使用 WebKit。
- 仓库里看什么：根界面是否只有 `WKWebView`、Flutter `webview_flutter`、RN `react-native-webview`。是否有原生账号、列表、播放、编辑等功能。搜索非 WebKit 浏览器引擎。
- 通过条件：网页只是功能的一部分，主任务由原生界面完成。
- 常见误报：帮助中心、单篇协议用 WebView。这不够成网页壳。

## 其他平台名称

- 条款：2.3.10
- 拒审后果：App 或元数据出现其他手机平台或替代商店的名称、图标，会被拒。
- 仓库里看什么：本地化文案、关于页、截图源文件、应用名。搜索 Android、Google Play、安卓、华为应用市场等。
- 通过条件：用户可见 Apple 平台文案不比较、不引导其他手机商店。
- 常见误报：开源许可证里的 Android 字样、代码注释、仅 Android 工程里的字符串。报告时限定「会打进 iOS 包或商店素材」。

## 隐私政策入口

- 条款：5.1.1(i)
- 拒审后果：App 内和 Connect 都要有可访问的隐私政策链接。
- 仓库里看什么：设置、注册、关于页是否有隐私政策 URL 或内嵌政策。链接不是 example.com、localhost、空字符串。
- 通过条件：不登录也能到达该入口；URL 看起来是正式页面。政策正文是否写清收集项，标需人工确认。
- 常见误报：只有 Connect 草稿、仓库里没有。仓库没有就标高风险，不要假设 Connect 已填。

## 联系方式

- 条款：1.5
- 拒审后果：App 和支持 URL 缺少可联系的信息，会被拒。
- 仓库里看什么：关于、设置、帮助里的邮箱、电话或支持页。
- 通过条件：App 内能找到有效联系方式。
- 常见误报：只有登录后才能看到。课堂类 App 更严格，未登录也应能找到。

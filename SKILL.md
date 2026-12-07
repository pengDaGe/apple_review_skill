---
name: app-store-precheck
description: >-
  在提交 App Store 之前预审 iOS/iPadOS/macOS App 工程，对照苹果《App 审核指南》抓住会直接拒审的低级问题（占位文案、权限用途字符串、隐私清单、账户注销、Sign in with Apple、内购与订阅、ATT、UGC、评分弹窗、隐藏功能、网页壳）。Use when the user mentions 上架、预审、提审、App Store 审核、被拒、审核指南、隐私清单、内购、订阅、登录、Guideline、App Review, or asks to check an app before release.
---

# App Store 上架前预审

对照 [App 审核指南](https://developer.apple.com/cn/app-store/review/guidelines/) 做提交前预审。本 skill 的基准日期是 **2026-10-16**。预审不保证过审，不代替律师，也不代替 App Store Connect 里的元数据核对。

不修改被审工程，除非用户在看到报告后明确要求修改。

## 何时深入读参考

默认只读 [references/preflight.md](references/preflight.md) 和 [references/probes.md](references/probes.md)。先判断产品面，命中才打开对应文件：

| 产品面 | 再读 |
| --- | --- |
| 用户生成内容、儿童向、医疗健康、人身伤害、联系方式缺失 | [references/safety.md](references/safety.md) |
| 占位内容、元数据、后台模式、隐藏功能、网页壳、公开 API | [references/performance.md](references/performance.md) |
| 内购、订阅、外链支付、抽卡、加密货币、恢复购买 | [references/business.md](references/business.md) |
| 第三方登录、最小功能、评分、推送营销、键盘/Safari 扩展、Apple Pay | [references/design.md](references/design.md) |
| 隐私政策、账户删除、ATT、定位、HealthKit、VPN、MDM、赌博 | [references/legal.md](references/legal.md) |

输出格式见 [examples/report.md](examples/report.md)。

外链支付、美国店面例外、公证与替代分发如果和基准日期可能不一致，先打开官网核对「最后更新日期」，再下结论。不要把店面例外写成全局放行。

## 流程

1. **认工程。** 判断原生 iOS、Flutter、React Native、Unity 或混合。只查 Apple 平台目录：`ios/`、`macos/`、`*.xcodeproj`、`*.xcworkspace`、Info.plist、entitlements、`PrivacyInfo.xcprivacy`，以及支付、登录、权限相关代码。Android、Web、后端目录默认跳过，除非同一份文案或支付逻辑被多端共享。
2. **判断产品面。** 记录：账号、第三方登录、内购/订阅、用户内容、广告/追踪、儿童向、健康数据、定位、推送、网页壳、VPN/MDM。未命中的专项标为不适用，不展开。
3. **取证。** 按 [references/probes.md](references/probes.md) 搜索。每条结论要有文件路径、符号或文案。仓库里看不到的，写成「未能从仓库验证」，并写明要去 App Store Connect、真机或隐私政策页核对什么。没有证据不得写「通过」或「应该能过」。
4. **对照条款。** 先跑 preflight 全部必查项。产品面命中的专项再逐条给结论。
5. **出报告。** 用下方模板，使用中文。只报告有结论的项，不适用的合并成一行。

## 严重级别

- **阻断**：指南明文会拒，且仓库里已有证据。
- **高风险**：很大概率被问或被拒，但还差截图、后台或文案确认。
- **需人工确认**：元数据、年龄分级、资质、隐私政策正文、崩溃和演示账号，代码看不全。
- **通过**：该项有正向证据。
- **不适用**：产品面未命中。

## 报告模板

```markdown
# App Store 预审报告

- 工程：
- 技术栈：
- 产品面：
- 指南基准：2026-10-16（若已核对官网，写实际最后更新日期）
- 结论：阻断 N / 高风险 N / 需人工确认 N

## 阻断
### [条款号] 标题
- 证据：
- 原因：
- 建议：

## 高风险
### [条款号] 标题
- 证据：
- 原因：
- 建议：

## 需人工确认
- [条款号] 要核对的内容，以及为什么代码看不全

## 通过
- [条款号] 一句话 + 证据路径

## 不适用
- 未命中的产品面

## 未覆盖
- 本次没查的范围（例如未跑真机、未看 Connect 截图）
```

## 默认必查

细节、通过条件和误报在 [references/preflight.md](references/preflight.md)。下面这些项每次都要给结论：

- 用户可见占位文案：`TODO`、`Lorem`、`Coming soon`、测试价、Beta（2.1、2.2）
- 权限用途字符串缺失或空泛（5.1.1(ii)）
- `PrivacyInfo.xcprivacy` 与 SDK / Required Reason API 不一致（5.1）
- 有注册无 App 内注销（5.1.1(v)）
- 第三方主登录缺少同等 Sign in with Apple（4.8）
- 数字内容绕过 IAP（3.1.1）；外链支付只按店面例外判断
- 订阅披露不完整（3.1.2(c)）
- 可恢复购买没有恢复入口（3.1.1）
- 有追踪 SDK 但没有 ATT（5.1.2(i)）
- 拒绝定位、通知或追踪就不能用核心功能（5.1.1(iv)、5.1.2(i)）
- UGC 缺少过滤、举报、拉黑或联系方式（1.2）
- 自定义评分弹窗（5.6.1）
- 推送促销缺少同意和关闭（4.5.4）
- 后台模式、HomeKit、HealthKit 与功能不符（2.5.1、2.5.4）
- 调试菜单、隐藏开关、审核专用分支（2.5.19）
- 几乎只有网页视图（4.2）
- 文案出现其他手机平台名称（2.3.10）
- App 内没有可到达的隐私政策入口（5.1.1(i)）

支持 URL、演示账号、审核备注、截图、年龄分级、崩溃，一律放入「需人工确认」，不要假装已从代码验证。

## 边界

- 内容尺度、抄袭、元数据是否诚实：没有素材就标需人工确认。
- 赌博牌照、医疗器械、儿童隐私、金融牌照：只提示需要资质或律师，不下法律结论。
- 儿童类别、VPN、MDM、真实货币游戏、加密货币，命中后必须读对应 reference，不可只跑 preflight 就收尾。

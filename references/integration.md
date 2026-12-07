# 接入前核对与集成约束

## 1. 先确认接入条件，不要直接写初始化

逐项区分“已提供 / 待提供 / 不适用”，优先从宿主工程读取，缺失项集中询问：

- ToBid 平台已经开通应用，取得 **ToBid AppID**；确认平台记录的 Bundle ID 与当前 target 一致。
- 每种待接入广告已有对应 **ToBid placementId**，广告位类型正确，且平台已配置可用的广告源、瀑布流/竞价策略。只有 AppID 不能完成出广告验证。
- 明确国内/海外发行区域、SDK 发布版本、宿主 iOS 最低版本、Xcode、依赖管理方式、设备和网络条件。
- 每个渠道已开通应用，取得渠道 AppID、渠道广告位 ID，以及该渠道实际要求的 AppKey / SDK Key / AppToken / Universal Link 等。渠道凭据与 ToBid 后台配置必须一致。
- AppID、ToBid placementId、渠道 AppID、渠道广告位 ID、媒体 userId 是不同概念；禁止互换。代码请求用聚合 placementId，不用渠道广告位 ID。
- 明确所需广告类型、展示页面、开屏冷/热启动、激励发奖方案（客户端/服务端验证）、原生模板/自渲染、分组及过滤规则。
- 已有隐私政策和合法授权流程；确认 ATT、个性化广告、GDPR/CCPA/COPPA、设备信息与定位的实际授权。**不得替用户默认授权，不得把 ATT 拒绝当作不能使用整个 App。**
- 可先用明确占位符编写代码，但缺少真实 AppID/广告位/后台策略时，必须标注“未完成真实广告验证”；不要复用 Demo 账号、密钥、设备信息或监控地址。

### 无本地 README 时

Pod 集成不要求宿主自带 SDK 文档。先确认 SDK 版本、发行区域、所需渠道及广告类型，再优先访问 [官方入门总览](https://doc.sigmob.com/tobid/200/)，依赖和工程配置直接参考 [iOS SDK 接入配置](https://doc.sigmob.com/tobid/2100/)，初始化参考 [iOS SDK 初始化说明](https://doc.sigmob.com/tobid/2101/)，并核对版本适用性。无法访问或缺少目标版本说明时，按 [资料获取流程](sources.md) 请求用户提供相关文档或链接；不要一开始就要求导入整个 SDK 仓库。版本和渠道未确认前不擅自安装依赖。

## 2. SDK 与渠道依赖

首选公开发布版本的 CocoaPods 适配器依赖，让适配器声明匹配的渠道 SDK。下方 `YOUR_RELEASE_VERSION` 必须替换为已经确认存在的同一发布版本；不能复制仓库发布模板里的 `_SDK_VERSION_` 等标记。

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '13.0' # 仅示例：最终取宿主、核心 SDK、所选渠道的最高要求
use_frameworks!
target 'YourApp' do
  pod 'ToBid-iOS', 'YOUR_RELEASE_VERSION'
  pod 'ToBid-iOS/CSJAdapter', 'YOUR_RELEASE_VERSION'
  pod 'ToBid-iOS/GDTAdapter', 'YOUR_RELEASE_VERSION'
  # 只加后台实际使用的渠道；不要全量复制 Demo 的测试依赖
end
```

- 安装后从 `.xcworkspace` 打开工程；首次执行 `pod install`，仅在索引需要更新时使用 `--repo-update`，不要随意执行全量 `pod update`。
- 精确核对发布 spec 中的 subspec 名称。本仓库国内模板含 `GromoreAdapter`、`AdScopeAdapter`、`MintegralAdapter`、`MSAdAdapter` 等；不能根据渠道展示名称猜测 `GroMoreAdapter`、`BeiZiAdapter`、`MTGAdapter` 或 `SigmobAdapter`。
- 国内 Sigmob 随 `ToBidSDK` 核心包的 Core xcframework 提供，没有独立 `SigmobAdapter` subspec；前置配置使用 Sigmob 不意味着需要额外添加该 pod。
- 国内 `ToBid-iOS` 与海外 `ToBid-iOS-Global` 不要同时导入。海外版本使用对应发布 spec 的渠道集合与版本，不假定国内外完全一致。
- 当前仓库核心 spec 最低 iOS 11，但部分渠道要求更高；旧说明中的 iOS 12/Xcode 14、Demo 的 iOS 14 或模拟器架构排除项均不是通用要求。以所选发布包和渠道为准；对外配置文档当前写明 SDK 编译环境 Xcode 16+。
- Demo 为源码研发工程，直接依赖众多渠道、调试工具及内部源，不是对外 Podfile 模板。不要带入 DoraemonKit、Sentry DSN、内部源、源码 target 或 `EXCLUDED_ARCHS=arm64`。
- 手动集成：对照同一版本发布包引入 `WindFoundation.xcframework`、`WindSDK.xcframework`、`WindMillSDK.xcframework`，以及所选渠道 SDK、对应 Adapter、资源 bundle 与系统依赖；不要混用版本或重复引入二进制。按静态/动态产物性质配置链接和嵌入。
- 保留 `$(inherited)` 并核对宿主 `Other Linker Flags` 的 `-ObjC`；适配器通过运行时发现，缺失链接可能导致找不到适配器。
- 按所选渠道文档配置 SKAdNetwork、URL Scheme、Universal Link、资源、AdMob 应用标识等；不要将某个渠道专用配置泛化到所有渠道。
- ATT 如需请求则添加真实用途的 `NSUserTrackingUsageDescription` 并使用系统授权流程；定位不是聚合 SDK 的强制权限，不能为了出广告主动索要所有权限。
- ATS 默认保留安全配置；对外文档提供全局 HTTP 放行示例，但应先确认渠道非 HTTPS 素材需求及最小例外范围，说明放宽的影响，不静默扩大网络权限。

## 3. 初始化时序及生命周期

1. 先按宿主隐私流程取得/读取实际授权。自定义设备控制器 `AWMDeviceProtocol` 按需使用，未设置时 SDK 使用自身设备信息；一旦使用，必须在初始化前设置并由宿主长期持有。
2. 按实际状态设置隐私与年龄选项；设置调试开关、渠道初始化监听器、应用级/广告位级分组、所需过滤器及可选预置策略 bundle。
3. 只选择一种初始化路径：基础初始化或携带 `AWMSDKConfigure` 的前置初始化。正常进程生命周期只做一次；不要用切换 AppID/反复 setup 实现重新初始化。
4. SDK 初始化返回后按广告加载回调推进状态；UI 操作回主线程。聚合初始化回调 **不等于所有渠道初始化完成**，也不保证已有广告可展示。
5. 当前源码 `setupSDK` 调用 `_setupSDK` 后直接回调 `(true, nil)`，重复调用还可能直接返回而不回调；不能将此解释为网络/全部渠道均已成功。渠道状态通过 `AWMAdNetworkInitDelegate`，广告状态通过广告自己的 delegate 观察。
6. 广告对象与独立 listener 由宿主保持强引用。若设置了设备控制器或初始化监听器，同样由宿主强持有；SDK 中多处 delegate 为弱引用。展示控制器必须仍在可见层级，避免已释放对象及重复 present。

### 前置初始化不是直接初始化第三方 SDK

- 用 **ToBid AppID** 调用 `setupSDK`；`AWMSDKConfigure` 内填 **渠道 AppID** 和该渠道所需凭据。
- 当前 Swift 构造器 `adnId` 为 `Int32`，使用 `Int32(WindMillAdn.<渠道>.rawValue)`；枚举 rawValue 为 `UInt32`，不能直接传入。OC 构造器参数见目标发布包生成头；Swift 默认参数不会自动生成 OC 短构造器。
- 本地已有渠道策略参数时优先使用缓存；没有缓存时才使用传入的前置配置。前置参数必须与后台一致，不能承诺“覆盖全部缓存”。
- 前置初始化仅是首启优化；不会代替 Adapter/渠道依赖、后台广告源配置、隐私授权或广告加载。
- `appToken`、`universalLink` 等按渠道要求提供，不把 Demo 中单一渠道的解释推广到其他渠道。不要在日志输出 AppKey 等凭据；不要清理 SDK 私有缓存 key 作为生产方案。

## 4. 分组、预置策略与场景

### 三层流量分组

- 应用级：`WindMillAds.initCustomGroup`，值类型为字符串。标准 key 为 `user_source`、`channel`、`sub_channel`，不能擅自改名；支持后台约定的自定义 key/value。
- 聚合广告位级：同方法加 `forPlacementId`。当前实现对同一 placementId **整表替换**，不是 merge：先设置 `["a": "1"]` 再设置 `["b": "2"]` 后只剩 `b`。需要保留的键必须由宿主合并成完整字典后一次传入。不同广告位独立设置。
- 广告对象/Load 级：在广告对象或 Banner 上调用 `setLoadCustomGroup`，在对应 load 前设置；不要错写到 `WindMillAdRequest`。
- 后台必须预先配置对应分组规则和瀑布流；客户端传参不创建后台分组，也不保证绕过策略缓存或立即清除已缓存广告。
- 文档称应用级生命周期内只生效一次；当前源码却调用字典 merge。采用兼容做法：应用级尽早一次设置，动态需求优先广告位/Load 级；不得承诺跨版本可反复覆盖或用空字典清空应用级。
- 当前请求构造逻辑将 Load 级合入广告位级，同 key 取 Load 级；应用级单独上报。不要臆断三层统一覆盖顺序。
- 对外文档“多条规则同时满足”与“并集不是交集”表述矛盾；让接入方确认后台匹配规则并实测，不照搬矛盾结论。

### SDK 预置策略（不是自定义流量分组）

旧目录名叫“预置分组”，实际功能是 **后台导出的广告位 `.pb` 策略文件**。将文件加入宿主 target 资源，确认 Copy Bundle Resources，在首次 load 前设置所在 bundle。只调用 bundle API 而不放入文件不会产生策略。

对外说明：用于安装首启、广告位首次加载，线上策略成功后使用线上策略；建议避免把某个 AB 实验组策略直接内置，以免干扰实验。不是离线永久兜底，也不是渠道前置凭据。

### 场景与排障

实际进入业务场景时按业务约定调用 `sceneExpose`；展示参数通过公开 `WindMillConstant.SceneId` / `SceneDesc`，不要把场景曝光当广告真实曝光或重复上报。

排障记录：SDK/Adapter/渠道版本、聚合 placementId、渠道、错误 domain/code/message、`loadId`、发生时间、授权/网络状态、所命中过滤/分组。不要输出密钥和完整用户标识。发布前关闭调试日志。

## 5. 验收清单

- 依赖解析并编译宿主 target；检查核心与渠道适配器是否真实链接、资源是否进入应用包。
- 真机逐类验证加载、展示、点击、关闭、失败与重试；验证前后台、冷/热启动和页面离开后的对象释放。
- 激励验证成功/未达条件/跳过/奖励失败/重复回调/服务端验签失败；关闭或播放结束不得直接发奖。
- 原生模板与自渲染分别验证渲染成功/失败、曝光、点击、尺寸变化与列表复用；Banner 验证布局及页面退出。
- 过滤验证命中排除、AND/OR、不命中、全过滤失败与两种作用域删除；分组验证不同 key/value 对应的真实后台策略。
- 前置初始化覆盖无缓存首启与已有缓存；预置策略覆盖文件存在/缺失与线上替换。
- 验证 ATT 允许/拒绝/未决定、实际区域合规及无定位权限等路径；不依靠强制全授权换取出广告。
- 无法运行时如实写明“已完成静态核对，未完成构建/真机广告验证”，不要把示例可读性当作集成成功。

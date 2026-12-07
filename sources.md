# 来源与冲突处理

本 skill 基于仓库 `ReadMe/iOS` 对外文档及当前 Demo 编写；不把内部 SDK 实现改造当作宿主接入流程。

在 SDK 仓库内，从仓库根目录定位下列路径；分发到宿主工程后，这些路径只是来源线索，不要求宿主拥有 SDK 源码。没有源码时使用目标版本公开头、官方版本文档和对应 Demo，切勿为读取这些路径扫描整个磁盘。

## 媒体工程与 CocoaPods 接入的文档获取

按任务选择官方页面，不把单个功能页当作接入总入口：

- [开始您的变现](https://doc.sigmob.com/tobid/200/)：平台开通、创建/绑定应用、聚合广告位、渠道配置与测试等整体流程；接入前置条件从这里核对。
- [iOS SDK 接入配置](https://doc.sigmob.com/tobid/2100/)：SDK 与渠道依赖、工程配置；Pod 接入的技术入口。
- [iOS SDK 初始化说明](https://doc.sigmob.com/tobid/2101/)：初始化接口及使用说明。
- [AdInfo 回调信息说明](https://doc.sigmob.com/tobid/21052/)：广告信息字段的专题参考，不是 SDK 接入总入口。

以上页面标题与用途已实际读取核对；后续使用仍须确认可访问性及目标版本适用性。

1. 先从 Podfile、Podfile.lock 或用户说明确认国内/海外发行区域、SDK 目标版本、所需渠道和广告类型；信息缺失时集中询问，已有信息不重复问。未确认前，不自行选择“最新版”、示例渠道或修改/安装实际依赖；可以先给带占位符的方案。
2. CocoaPods 工程通常没有 SDK 的 `ReadMe/iOS` 目录，这是正常情况。优先使用可用的网页工具按任务访问上述总览和 iOS 技术入口，定位所选渠道、广告类型及版本说明；不能要求媒体先克隆 SDK 源码或复制整个 ReadMe 才能继续。
3. 核对文档是否适用于目标版本；在线文档可能跟随最新版本更新，不能因链接相同就认为覆盖全部历史版本。依赖发布 spec、已安装公开头和对应版本文档共同确定可调用接口与支持范围。
4. 如无法联网、页面不可访问、缺少所需章节或不能确认版本适用性，明确说明缺失信息，请用户提供对应版本文档/可访问链接/相关章节导出，或放到工程 `docs/tobid/` 并告知位置。无需强制文件名为 README；只索取当前任务相关资料。
5. 资料暂缺时仍可盘点工程、整理参数和编写占位方案；对未核实的版本兼容、渠道配置和 API 明确标注待核对，不猜测或宣称已完成集成。没有实际读取页面时，不声称已查阅官方文档。

## 对外资料（按需读取）

- `ReadMe/iOS/SDK接入配置/README.md`
- `ReadMe/iOS/第三方广告网络配置说明/README.md`
- `ReadMe/iOS/初始化说明/README.md`
- `ReadMe/iOS/iOS14支持说明/README.md`
- `ReadMe/iOS/高级设置/隐私设置/README.md`
- `ReadMe/iOS/高级设置/前置初始化/README.md`
- `ReadMe/iOS/高级设置/广告过滤/README.md`
- `ReadMe/iOS/高级设置/自定义分组规则说明/README.md`
- `ReadMe/iOS/高级设置/预置分组/README.md`
- `ReadMe/iOS/高级设置/广告对象/README.md`
- `ReadMe/iOS/广告类型/{激励视频,插屏广告,开屏广告,原生广告,横幅广告}/README.md`
- `ReadMe/iOS/常见问题/README.md`、`ReadMe/iOS/错误码/README.md`
- `docs/integration-guide.md` 仅作为补充，不作为 API 名称及合规默认值的唯一依据。

## 公共接口校验来源

- `ToBid-iOS.podspec`、`ToBid-iOS-Global.podspec`：当前文件是发布模板，版本与依赖含占位符，实际版本看已发布 spec。
- `WindMillSDK/WindMillSDK/Core/Ads/Initialized/WindMillAds.swift`
- `WindMillSDK/WindMillSDK/Core/Waterfall/Models/AWMSDKConfigure.swift`
- `WindMillSDK/WindMillSDK/Core/Models/WindMillAdRequest.swift`
- `WindMillSDK/WindMillSDK/Core/Models/WindMillRewardInfo.swift`
- `WindMillSDK/WindMillSDK/Core/Models/FilterModel.swift`
- `WindMillSDK/WindMillSDK/Core/Ads/Initialized/WindMillFilter.swift`
- `WindMillSDK/WindMillSDK/Core/Ads/Initialized/WindMillWaterfallFilter.swift`
- `WindMillSDK/WindMillSDK/Core/Ads/AdCommon/{WindMillAd,WindMillAdView}.swift`
- `WindMillSDK/WindMillSDK/Helpers/Network/TBRequestParamFactory.swift`

## 已确认的文档差异

- Swift `WindMillAdn` 的 rawValue 为 `UInt32`，前置配置 `AWMSDKConfigure.adnId` 接受 `Int32`，须显式转换。
- OC 返回 block 的无参方法可用点语法取出 block 后调用：`filter.equalTo(key, value)`、`filter.orFilter()`；不能额外叠加一层 `()`。
- 过滤 bidType 的 0/1/2 是映射值，不是 `WindMillBidType` 的 0/1 枚举值。映射来源为 `WindMillSDK/WindMillSDK/Core/Waterfall/Models/TBStrategy+Extension.swift`。
- 广告位级自定义分组对相同 placementId 整表替换；应用级 merge，Load 级合入广告位级时同 key 取 Load 级。

- 当前插屏类拼写为 **`WindMillIntersititialAd`**，不是 `WindMillInterstitialAd`。
- 当前原生加载公开类为 **`WindMillNativeAdsManager`**，不是 `WindMillNativeAdLoader`。
- Banner 的 `adSize` 是只读实际尺寸；设置期望尺寸使用 `expectSize` 构造器，不能直接赋值。
- 原生判断使用 `nativeAd.feedADMode == .NativeExpress`（OC 对应枚举），不能以素材字段为空或 `networkOptions["renderType"]` 猜测。
- 自渲染按对外原生文档与 Demo：设置控制器及 delegate、`refreshData(nativeAd)` 后注册点击视图。不要照抄补充文档的无参 `refreshData()` 或相反顺序。
- 激励字段真实拼写是 **`isCompeltedView`**；不要“纠正”为另一个不存在的属性。
- `setupSDK` 完成回调、分组更新能力、版本环境和渠道 subspec 也存在新旧差异，详见接入约束。
- 不接受补充文档“海外必须把授权状态全部设为 Accepted”的示例；状态必须来自真实授权。也不要无证据地为所有工程添加 `-ld_classic`。

## 维护与验证原则

发布版本的公开接口决定可调用签名；对外文档决定业务语义与支持约束；当前 Demo 用于确认接入顺序与生命周期。当前分支不是所有历史发布版本。冲突时注明目标版本并核对，不能默默任选。对当前源码发现的问题，不把内部类、私有字段、反射强关广告等测试手段带进宿主。

## Objective-C Demo 定位

- `Demo_OC/Demo_OC/AppDelegate.m`
- `Demo_OC/Demo_OC/Ads/RewardVideoAd/`、`Ads/InterstitialAd/`、`Ads/SplashAd/`、`Ads/NativeAd/`、`Ads/BannerAd/` 内的 ViewModel、Listener 与原生 Views；按所需类型读取，不要复制整套 Demo UI。
- `Demo_OC/Demo_OC/Ads/RewardVideoAd/RewardVideoAdListener.m`：奖励及失败回调。
- OC Demo 没覆盖的前置初始化、分组和过滤，用对外文档的 OC 示例核对，再检查已安装 `WindMillSDK-Swift.h`。不要用字符串替换把 Swift 方法名“翻译”为 OC selector。
- 当前源码 AWMSDKConfigure 有五参数 Swift 构造器；OC 应核对完整 `initWithAdnId:appid:appKey:appToken:universalLink:`，旧文档三参数构造器不保证可用。

## Swift Demo 定位

- `Demo_Swift/Demo_Swift/AppDelegate.swift`
- `Demo_Swift/Demo_Swift/Ads/RewardVideoAd/`、`Ads/InterstitialAd/`、`Ads/SplashAd/`、`Ads/NativeAd/`、`Ads/BannerAd/` 内的 ViewModel、Listener 与原生 Views；按所需类型读取，不要复制整套 Demo UI。
- `Demo_Swift/Demo_Swift/Ads/initialize/SDKInitialize.swift`、`CustomDevice.swift`：初始化时序及设备控制器强引用。
- `Demo_Swift/Demo_Swift/ViewModels/AdViewModel.swift`：广告对象保存、`setLoadCustomGroup` 和对象级过滤。
- `Demo_Swift/Demo_Swift/ViewControllers/Tool/{PreInitToolViewController,FilterViewController,FilterInstanceViewController,AppGroupToolViewController,SlotGroupToolViewController,LoadGroupToolViewController}.swift`：配置界面仅供语义参考，不作为宿主 UI 依赖。

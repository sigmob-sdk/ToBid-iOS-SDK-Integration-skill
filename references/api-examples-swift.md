# Swift 接口片段与广告类型

片段使用 `import UIKit`、`import WindMillSDK`。`hostVC` 是当前可见控制器，`listener` 是由宿主强持有并实现对应协议的对象；`YOUR_...` 必须替换。示例中的局部广告变量必须存为 owner 属性或按广告位保存到字典，不能 load 后就释放。完整 delegate 实现参考对应 Demo Listener 或目标版本公开协议。

## 1. 基础初始化与前置初始化（二选一）

```swift
// 需要的隐私、分组、日志等设置完成之后，只执行一种路径。未设置设备控制器时 SDK 使用自身设备信息。
WindMillAds.setupSDK(appId: "YOUR_TOBID_APP_ID") { success, error in
    // 记录结果；不是全部渠道就绪/广告已就绪的信号。
    if !success { print(error?.localizedDescription ?? "SDK setup failed") }
}
```

```swift
let configs = [
    AWMSDKConfigure(adnId: Int32(WindMillAdn.CSJ.rawValue),
                    appid: "YOUR_CSJ_APP_ID"),
    AWMSDKConfigure(adnId: Int32(WindMillAdn.Sigmob.rawValue),
                    appid: "YOUR_SIGMOB_APP_ID", appKey: "YOUR_SIGMOB_APP_KEY")
]
WindMillAds.setupSDK(appId: "YOUR_TOBID_APP_ID", sdkConfigures: configs) { success, error in
    // 按目标版本协议另行观察渠道初始化与广告加载。
}
```

仅为实际需要前置的渠道创建配置；不一定所有渠道都需要 AppKey。当前构造器还支持 `appToken`、`universalLink`。

按需、初始化前设置。使用设备控制器或初始化监听器时，对象必须为 owner 的强引用属性；未设置设备控制器时 SDK 使用自身设备信息：

```swift
WindMillAds.setCustomDeviceController(deviceController) // AWMDeviceProtocol
WindMillAds.setAdNetworkInitListener(initListener)       // AWMAdNetworkInitDelegate
WindMillAds.setDebugEnable(isDebugBuild)
WindMillAds.setPresetPlacementConfigPathBundle(Bundle.main) // 资源中确有 .pb 时
// consent、ccpaState 等来自宿主真实授权，不要硬编码 Accepted。
WindMillAds.setUserGDPRConsentStatus(consent)
WindMillAds.setCCPAStatus(ccpaState)
WindMillAds.setIsAgeRestrictedUser(ageRestrictedState)
WindMillAds.setPersonalizedAdvertising(personalizedState)
```

`setAdult`、`setUserAge`、`setProgrammaticRecommend`、`setUserId` 按业务和合规需要配置；不得把此片段中的状态变量视为 SDK 自动提供的授权结果。

## 2. 公共请求与状态机

```swift
let request = WindMillAdRequest.request()
request.placementId = "YOUR_TOBID_PLACEMENT_ID"
request.userId = "YOUR_MEDIA_USER_ID" // 可选，激励服务端验证按业务传入
request.options = ["business_id": "YOUR_BUSINESS_ID"] // 服务端激励透传，非分组
```

每种类型都维护 idle/loading/loaded/showing/closed-or-failed 等业务状态，避免并发重复 load 和重复展示。SDK 自动加载开关/后台配置因广告类型和版本而异；只有对应回调已证实可用时才消费，不假定全部类型都会自动补缓存，也不为每次关闭再额外发一遍无条件 load。

## 3. 激励视频

```swift
let ad = WindMillRewardVideoAd(request: request)
ad.delegate = rewardListener // WindMillRewardVideoAdDelegate，owner 强持有
// owner.rewardAd = ad
ad.loadAdData()
// 加载成功后，在业务确实需要展示时：
if ad.isAdReady() {
    ad.showAdFromRootViewController(hostVC, options: [:])
}
```

就绪检查和展示代码在后续事件执行，不能紧接异步 load 就认为成功。实现并记录加载失败、展示失败、可见、点击、跳过、关闭、自动加载等所需回调。

关键奖励回调：

```swift
func rewardVideoAd(_ rewardVideoAd: WindMillRewardVideoAd, reward: WindMillRewardInfo) {
    guard reward.isCompeltedView else { return }
    // 客户端奖励：按业务订单/本次展示 ID 幂等发放。
    // 服务端奖励：提交业务服务校验/等待可信验证结果，不以客户端回调替代验签。
    // transId / thirdTransId 可能为空；不要把“空值”用作所有奖励的相同幂等键。
}
```

目标版本如有 `rewardFailWithError` 则处理失败；`rewardAction`、`extraInfo` 是按渠道/版本提供的附加信息，不等于跨渠道保证可用的奖励凭据。不要从关闭、跳过或播放完成回调兜底发奖；不要复制 Demo 的反射强关/悬浮关闭测试工具。

## 4. 插屏

```swift
let ad = WindMillIntersititialAd(request: request) // 历史拼写必须保留
ad.delegate = interstitialListener // WindMillIntersititialAdDelegate
// owner.interstitialAd = ad
ad.loadAdData()
// 加载完成后的业务展示事件：
if ad.isAdReady() {
    ad.showAdFromRootViewController(hostVC, options: [:])
}
```

验证加载/展示失败、曝光、点击、关闭；不要与激励同时展示或使用已经 dismiss 的控制器。单条广告消耗后应重新根据就绪状态和业务节奏加载，不承诺无限复用同一物料。

## 5. 开屏

```swift
let extra: [String: Any] = [WindMillConstant.AdSize: NSValue(cgSize: availableSize)]
let ad = WindMillSplashAd(request: request, extra: extra)
ad.rootViewController = hostVC
ad.delegate = splashListener // WindMillSplashAdDelegate
// owner.splashAd = ad
ad.loadAd()
// 后续加载成功，且尚未业务超时/离开启动页时：
if ad.isAdReady(), let window = hostVC.view.window {
    ad.showAdInWindow(window, withBottomView: nil)
}
// loadAdAndShow() 是另一条路径，不要与上面 load/show 对同一请求同时调用。
```

- 使用当前 `UIWindowScene` 的 window，不使用全局取首个 window 的旧模式；实际可用尺寸来自当前窗口与安全区，不盲用 `UIScreen.main.bounds`。
- 设置 rootViewController、delegate 后再调用一步式 API；底部品牌区涉及 `WindMillConstant.BottomViewSize` / `BottomView` 时按文档设置真实尺寸，避免遮挡素材及点击区。
- 宿主维护一次性的启动状态/超时标记。加载失败、展示失败、关闭、业务超时都只进入主页一次；超时后到达的加载回调不能再强制展示。UI 更新在主线程，退出时取消定时器。

## 6. 原生：模板、自渲染、Draw

```swift
let manager = WindMillNativeAdsManager(request: request)
manager.adSize = CGSize(width: containerWidth, height: 0)
manager.delegate = nativeListener // WindMillNativeAdsManagerDelegate
// owner.nativeManager = manager
manager.loadAdData(count: 1)
// 在 nativeAdsManagerSuccessToLoad 回调后获取，不是在 load 后立即读：
let ads = manager.getAllNativeAds() ?? []
```

`adSize` 由场景决定，模板高度/Draw 尺寸服从渠道要求，不保证所有渠道支持批量返回相同条数。每条 `WindMillNativeAd` 单独 `isAdReady()`；不要调用 manager 的就绪判断来代替每条物料。

```swift
// 在成功回调内选定一条 ready 的 nativeAd 后：
let adView = WindMillNativeAdView()
adView.viewController = hostVC
adView.delegate = nativeViewListener // WindMillNativeAdViewDelegate
if nativeAd.feedADMode == .NativeExpress {
    adView.refreshData(nativeAd)
    // 处理渲染成功/失败与返回尺寸；布局 SDK 模板，不自行拼素材。
} else {
    // 在 adView 内构建标题、CTA、图片/视频等合法子视图并先完成布局。
    // 标识、关闭/不喜欢、隐私与视频组件遵循渠道要求，不覆盖 SDK 交互区。
    adView.refreshData(nativeAd)
    adView.setClickableViews(clickableViews) // refreshData 后注册；视图已加入 adView
}
// 宿主保留 adView/nativeAd，并按模板渲染结果设置有效布局后放入容器。
```

- `feedADMode` 是模板/自渲染的公开判定依据，素材字段为空不能代替枚举判断。
- `refreshData` 绑定实际 nativeAd；视频按公开 media 组件与协议接入，不自造播放器曝光/点击上报。Draw 是原生场景能力，先核对平台广告位及所选渠道支持。
- 处理 `WindMillNativeAdViewDelegate` 的渲染完成/失败、曝光、点击、关闭及尺寸变化；列表复用时解除旧物料、清理旧子视图和 listener 关系，不同 cell 不复用同一广告视图。
- `getLossHighestNativeAds`、原转模板、摇一摇、三方收益回传等属于按需扩展，只有对应版本公开支持、后台配置且用户有需求时才接入，不作为基础原生集成的必需步骤。

## 7. Banner

```swift
let banner = WindMillBannerView(request: request, expectSize: CGSize(width: 320, height: 50))
banner.viewController = hostVC
banner.delegate = bannerListener // WindMillBannerViewDelegate
// owner.banner = banner
banner.loadAdData()
// 在加载成功后添加到可见容器，并使用 banner.adSize / 渠道返回尺寸布局。
```

当前 `banner.adSize` 只读，不要直接赋值。期望尺寸按渠道支持和实际容器选择，不将 320×50 视为所有渠道唯一尺寸。自动轮播以平台配置和当前版本为准，不叠加高频手动定时刷新；页面退出时移除视图并释放持有关系。Banner 使用加载/展示回调与公开 `isAdValid`，不要套用视频的 show API。

## 8. 过滤：聚合广告位级与对象级

```swift
let filter = WindMillWaterfallFilter(placementId: request.placementId)
filter.equalTo("channelId", WindMillAdn.GDT.rawValue)
      .equalTo("adnId", "YOUR_GDT_PLACEMENT_ID")
      .or()
      .equalTo("channelId", WindMillAdn.CSJ.rawValue)
WindMillAds.addFilter(filter) // 注册至全局，按该聚合广告位匹配
// 或仅对此广告对象：ad.addFilter(filter)，不要无意在两个作用域重复注册。
```

含义为 **排除** `(GDT 且指定渠道广告位) 或 CSJ`，不是仅保留这些渠道。

- 字段：`channelId` 是渠道枚举数值，`adnId` 是渠道广告位字符串，`bidType` 是 0 普通/1 S2S/2 C2S，`ecpm` 单位为分。
- **不要传 `WindMillBidType` 的枚举值作为过滤 `bidType`**：枚举 s2s=0、c2s=1，但过滤字段是非竞价=0、竞价=`element.bidType + 1`，即 S2S=1、C2S=2。直接传 s2s 的 rawValue/OC 枚举值 0 会误过滤普通源。
- `.in(key, values)` 是集合包含；价格比较有 `greaterThan`、`greaterThanOrEqualTo`、`lessThan`、`lessThanOrEqualTo`。组内连续条件是 AND，`.or()` 开新组。
- 当前实现对 ecpm=0 视为不匹配，不能承诺“过滤低价一定滤掉未知价格”；未知报价与判断阶段按目标版本核对。
- 当前 Demo 还有 `subAdType`、`renderType`，只有目标版本对外确认支持时使用。不要把过滤 renderType 直接用来判定原生模板。
- 在发起 load 前配置；不要承诺清空已缓存广告。避免把所有广告源过滤完而当成 SDK 无填充故障。

```swift
WindMillAds.removeFilter(placementId: request.placementId) // 指定聚合广告位的全局规则
WindMillAds.removeFilter()                               // 全局所有规则
ad.removeFilter()                                        // 当前对象规则，独立作用域
```

对象 API 适用于 `WindMillAd` / `WindMillAdView` 支持的广告实例；原生配到 manager，Banner 配到 banner。替换配置前先在相应作用域删除旧规则，避免累积。

## 9. 分组与场景

```swift
WindMillAds.initCustomGroup(["user_source": "App Store", "channel": "YOUR_ACQUISITION_CHANNEL"])
WindMillAds.initCustomGroup(["cohort": "returning"], forPlacementId: request.placementId)
ad.setLoadCustomGroup(["experiment": "A"]) // load 前，后台已有匹配规则
// Banner: banner.setLoadCustomGroup(...); 原生: manager.setLoadCustomGroup(...)
WindMillAds.sceneExpose(sceneId: "YOUR_SCENE_ID", sceneName: "YOUR_SCENE_NAME")
let options = [WindMillConstant.SceneId: "YOUR_SCENE_ID",
               WindMillConstant.SceneDesc: "YOUR_SCENE_NAME"]
// 视频/插屏展示时将 options 传入各自 showAdFromRootViewController。
```

分组的生效时机、标准字段、缓存限制及 `.pb` 预置策略见 [接入约束](integration.md)。不要用 `request.options` 替代分组 API。

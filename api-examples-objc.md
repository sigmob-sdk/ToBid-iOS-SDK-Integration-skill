# Objective-C 接口片段与广告类型

统一 `#import <WindMillSDK/WindMillSDK.h>`。纯 OC 宿主调用 framework 不需要额外创建 Bridging Header；混编时仅按宿主已有配置处理。实际 OC selector 以已安装发布包导出的公开头 / `WindMillSDK-Swift.h` 为准，不按 Swift 默认参数猜测重载。

以下是接入片段：`hostVC`、`listener`、`availableSize`、`YOUR_...` 等由宿主提供。广告对象、独立 listener 必须存为 `strong` 属性（或字典）。使用自定义设备控制器时，该控制器也必须存为 `strong` 属性；未设置时 SDK 使用自身设备信息。控制器引用避免循环；SDK delegate 多为 weak，局部创建后不保存将收不到回调。各 delegate 全量必需方法按公开头补齐。

## 1. 基础初始化与前置初始化（二选一）

```objective-c
[WindMillAds setupSDKWithAppId:@"YOUR_TOBID_APP_ID"
           completionHandler:^(BOOL success, NSError * _Nullable error) {
    // 不是全渠道初始化完成/广告已就绪的信号。
    if (!success) { NSLog(@"SDK setup failed: %@", error.localizedDescription); }
}];
```

当前源码的前置构造器包含五个参数；以下以该接口为基准，若目标发布版不同，应按其公开头调整，不省略 Objective-C 的 nil 参数：

```objective-c
AWMSDKConfigure *csj = [[AWMSDKConfigure alloc]
    initWithAdnId:WindMillAdnCSJ
    appid:@"YOUR_CSJ_APP_ID"
    appKey:nil appToken:nil universalLink:nil];
AWMSDKConfigure *sigmob = [[AWMSDKConfigure alloc]
    initWithAdnId:WindMillAdnSigmob
    appid:@"YOUR_SIGMOB_APP_ID"
    appKey:@"YOUR_SIGMOB_APP_KEY" appToken:nil universalLink:nil];
[WindMillAds setupSDKWithAppId:@"YOUR_TOBID_APP_ID"
               sdkConfigures:@[csj, sigmob]
           completionHandler:^(BOOL success, NSError * _Nullable error) {
    // 渠道初始化另行观察 AWMAdNetworkInitDelegate。
}];
```

仅对需要前置的渠道创建配置；按渠道要求使用 AppKey / AppToken / Universal Link，不能把 ToBid AppID 放进渠道配置。

初始化之前，按需设置。未设置自定义设备控制器时，SDK 使用自身设备信息：

```objective-c
[WindMillAds setCustomDeviceController:self.deviceController]; // AWMDeviceProtocol，strong
[WindMillAds setAdNetworkInitListener:self.initListener];       // AWMAdNetworkInitDelegate，strong
[WindMillAds setDebugEnable:isDebugBuild];
[WindMillAds setPresetPlacementConfigPathBundle:[NSBundle mainBundle]]; // 确有 .pb
// 状态变量必须来自宿主真实授权结果，不能统一设为 Accepted。
[WindMillAds setUserGDPRConsentStatus:consent];
[WindMillAds setCCPAStatus:ccpaState];
[WindMillAds setIsAgeRestrictedUser:ageRestrictedState];
[WindMillAds setPersonalizedAdvertising:personalizedState];
```

`setAdult:`、`setUserAge:`、`setProgrammaticRecommend:`、`setUserId:` 按实际业务选择，不假设这些 API 会自行弹出授权。监听器协议的完整 selector 从公开头读取。

## 2. 公共请求与状态机

```objective-c
WindMillAdRequest *request = [WindMillAdRequest request];
request.placementId = @"YOUR_TOBID_PLACEMENT_ID";
request.userId = @"YOUR_MEDIA_USER_ID"; // 可选，按激励服务端验证约定
request.options = @{@"business_id": @"YOUR_BUSINESS_ID"}; // 激励透传，不是分组
```

宿主维护 idle/loading/loaded/showing/closed-or-failed 等状态；异步 load 后不能立刻假定成功。避免重复并发请求和重复 present；SDK 自动补缓存随类型/后台配置/版本变化，不假设所有类型都能自动加载，不在关闭回调无条件叠加请求。

## 3. 激励视频

```objective-c
self.rewardAd = [[WindMillRewardVideoAd alloc] initWithRequest:request];
self.rewardAd.delegate = self.rewardListener; // WindMillRewardVideoAdDelegate，strong listener
[self.rewardAd loadAdData];
// 后续成功回调之后，在业务展示事件中：
if ([self.rewardAd isAdReady]) {
    [self.rewardAd showAdFromRootViewController:hostVC options:@{}];
}
```

关键回调（这是 delegate 实现的一部分，不是完整 listener）：

```objective-c
- (void)rewardVideoAdDidLoad:(WindMillRewardVideoAd *)ad {
    // 标记加载成功；按业务时机展示，不无条件重复 show。
}
- (void)rewardVideoAdDidLoad:(WindMillRewardVideoAd *)ad didFailWithError:(NSError *)error {
    // 退出 loading，记录错误并使用有界重试/业务兜底。
}
- (void)rewardVideoAd:(WindMillRewardVideoAd *)ad reward:(WindMillRewardInfo *)reward {
    if (!reward.isCompeltedView) { return; }
    // 根据业务订单/本次展示 ID 幂等发奖。
    // 服务端验证模式以服务端可信验证结果为准，不能用此回调绕过验签。
}
```

处理展示失败、可见、点击、跳过、关闭，以及目标版本支持的 `rewardFailWithError:`、自动加载回调。`transId` / `thirdTransId` 可空，不把所有空 ID 作为同一奖励的幂等键；`rewardAction` / `extraInfo` 需按渠道理解。关闭/播放完成/跳过绝不直接发奖。不要复制 Demo 的反射强关工具或悬浮测试按钮。

## 4. 插屏

```objective-c
self.interstitialAd = [[WindMillIntersititialAd alloc] initWithRequest:request];
self.interstitialAd.delegate = self.interstitialListener; // WindMillIntersititialAdDelegate
[self.interstitialAd loadAdData];
// 后续成功回调后的业务展示事件：
if ([self.interstitialAd isAdReady]) {
    [self.interstitialAd showAdFromRootViewController:hostVC options:@{}];
}
```

类名中的 `Intersititial` 是真实历史拼写。验证加载失败、展示失败、曝光、点击、关闭；使用仍可见的控制器，不与激励并发展示，不承诺重复消费已展示物料。

## 5. 开屏

```objective-c
NSDictionary *extra = @{
    WindMillConstant.AdSize: [NSValue valueWithCGSize:availableSize]
};
self.splashAd = [[WindMillSplashAd alloc] initWithRequest:request extra:extra];
self.splashAd.rootViewController = hostVC;
self.splashAd.delegate = self.splashListener; // WindMillSplashAdDelegate
[self.splashAd loadAd];
// 后续成功回调，且尚未超时/离开启动页：
UIWindow *window = hostVC.view.window;
if ([self.splashAd isAdReady] && window != nil) {
    [self.splashAd showAdInWindow:window withBottomView:nil];
}
// 另一种模式：[self.splashAd loadAdAndShow]，不要与分步加载同时执行。
```

使用当前场景 window 和实际可用尺寸。底部品牌区按 `WindMillConstant.BottomViewSize` / `BottomView` 设置实际布局，不遮挡广告和点击区。业务超时/失败/关闭进入首页只触发一次；超时后的迟到加载回调不能再弹广告，退出时取消定时器。所有展示、导航和视图更新在主线程。

## 6. 原生：模板、自渲染、Draw

```objective-c
self.nativeManager = [[WindMillNativeAdsManager alloc] initWithRequest:request];
self.nativeManager.adSize = CGSizeMake(containerWidth, 0);
self.nativeManager.delegate = self.nativeListener; // WindMillNativeAdsManagerDelegate
[self.nativeManager loadAdDataWithCount:1];
// nativeAdsManagerSuccessToLoad: 成功回调后：
NSArray<WindMillNativeAd *> *ads = [self.nativeManager getAllNativeAds];
```

不能将 `WindMillNativeAdLoader` 内部类当公共入口。尺寸按模板/Draw/渠道要求设置，批量请求不保证每渠道返回相同条数。每条物料用 `[nativeAd isAdReady]` 判定，不对 manager 做统一就绪假设。

```objective-c
// 成功回调选取一条 ready 的 nativeAd 后：
WindMillNativeAdView *adView = [[WindMillNativeAdView alloc] init];
adView.viewController = hostVC;
adView.delegate = self.nativeViewListener; // WindMillNativeAdViewDelegate
if (nativeAd.feedADMode == WindMillFeedADModeNativeExpress) {
    [adView refreshData:nativeAd];
    // 根据模板渲染结果与返回尺寸布局，不自拼素材。
} else {
    // 先在 adView 内创建/布局标题、CTA、图片、视频等合法子视图。
    [adView refreshData:nativeAd];
    [adView setClickableViews:clickableViews]; // 绑定物料后再注册点击视图
}
// owner 保留 adView / nativeAd，按有效渲染尺寸加入可见容器。
```

- 使用公开 `feedADMode` 判断模板；不要以素材空值或内部 renderType 推断。
- 当前签名为 `refreshData:`，不是无参刷新；视频使用 SDK 公开组件，不自行替代广告播放/曝光链路。
- 处理视图渲染完成/失败、曝光、点击、关闭、尺寸变化；保留广告标识、CTA、媒体及隐私/不喜欢组件的合规交互。
- 列表复用时清理旧子视图和物料绑定，不让多个 cell 共享同一广告 view；页面离开后释放对应对象。
- Draw 是原生场景能力，先核对平台和渠道支持。次高价队列、原转模板、摇一摇、三方收益回传等仅在版本公开支持且有需求时增加，不是基础集成必需项。

## 7. Banner

```objective-c
self.banner = [[WindMillBannerView alloc] initWithRequest:request
                                              expectSize:CGSizeMake(320, 50)];
self.banner.viewController = hostVC;
self.banner.delegate = self.bannerListener; // WindMillBannerViewDelegate
[self.banner loadAdData];
// 加载成功后添加到容器，用 self.banner.adSize / 返回尺寸设置布局。
```

`adSize` 只读，不能 `self.banner.adSize = ...`。期望尺寸必须符合所选渠道，不将 320×50 当唯一值。使用加载/展示回调与公开 `isAdValid`，不要给 Banner 套视频的 show 方法。自动刷新按平台配置/版本工作，不再叠加高频定时器；页面退出移除视图并释放强引用。

## 8. 过滤：聚合广告位级与对象级

```objective-c
WindMillWaterfallFilter *filter = [[WindMillWaterfallFilter alloc]
    initWithPlacementId:request.placementId];
// Objective-C 使用公开协议导出的 block 风格接口。
filter.equalTo(@"channelId", @(WindMillAdnGDT));
filter.equalTo(@"adnId", @"YOUR_GDT_PLACEMENT_ID");
filter.orFilter();
filter.equalTo(@"channelId", @(WindMillAdnCSJ));
[WindMillAds addFilter:filter]; // 全局注册，按聚合广告位匹配
// 另一作用域：[self.rewardAd addFilter:filter]，不要无意重复注册两处。
```

OC 点语法 `filter.equalTo` 等价于 `[filter equalTo]`，已经取出返回的 block，所以 `filter.equalTo(key, value)` 等价于 `[filter equalTo](key, value)`。`filter.orFilter()` 等价于 `[filter orFilter]()`。**不要写 `filter.equalTo()(key, value)` 或 `filter.orFilter()()`**：前者少传 block 参数，后者把 block 返回的对象再次当函数调用，均无法编译。当前实现取出 `orFilter` block 时就已开启新组，block 本身只返回 self；这里统一显式调用一次 block，不依赖旧文档的省略链式写法。

含义为 **排除** `(GDT 且指定渠道广告位) 或 CSJ`，不是仅保留这些广告源。

- `channelId` 是渠道枚举数值（`NSNumber`），`adnId` 是渠道广告位 `NSString`；`bidType` 为 0 普通/1 S2S/2 C2S，`ecpm` 以分计价。
- **不要传 `WindMillBidType` 的枚举值作为过滤 `bidType`**：枚举 s2s=0、c2s=1，但过滤字段是非竞价=0、竞价=`element.bidType + 1`，即 S2S=1、C2S=2。直接传 s2s 的 rawValue/OC 枚举值 0 会误过滤普通源。
- 连续条件组内 AND，执行 `orFilter()` 新开一组；集合用 `inFilter`，比较用 `greaterThan` / `greaterThanOrEqualTo` / `lessThan` / `lessThanOrEqualTo` 的 block 接口。
- ecpm=0 在当前实现不匹配，不保证低价过滤会排除未知报价。过滤阶段与价格口径核对目标版本。
- Demo 中 `subAdType` / `renderType` 只在目标公开支持时使用，不把 renderType 当原生模板的替代判据。
- 在 load 前配置，不承诺清理已缓存广告；全过滤导致无广告是预期排除结果，应有业务兜底。

```objective-c
[WindMillAds removeFilterWithPlacementId:request.placementId]; // 广告位的全局规则
[WindMillAds removeFilter];                                  // 全局所有规则
[self.rewardAd removeFilter];                               // 对象规则，独立作用域
```

对象 API 适用于公开 `WindMillAd` / `WindMillAdView`；原生放到 manager，Banner 放到 banner。替换规则先清理对应作用域，避免累积过滤。不要使用不存在的 `WindMillAdFilter` 构造器。

## 9. 分组与场景

```objective-c
[WindMillAds initCustomGroup:@{@"user_source": @"App Store",
                              @"channel": @"YOUR_ACQUISITION_CHANNEL"}];
[WindMillAds initCustomGroup:@{@"cohort": @"returning"}
             forPlacementId:request.placementId];
[self.rewardAd setLoadCustomGroup:@{@"experiment": @"A"}]; // load 前
// 原生对 nativeManager，Banner 对 banner 调用同名 Load 级 API。
[WindMillAds sceneExposeWithSceneId:@"YOUR_SCENE_ID" sceneName:@"YOUR_SCENE_NAME"];
NSDictionary *options = @{WindMillConstant.SceneId: @"YOUR_SCENE_ID",
                          WindMillConstant.SceneDesc: @"YOUR_SCENE_NAME"};
// 视频/插屏展示时把 options 传入各自 showAdFromRootViewController:options:。
```

分组 value 统一为 `NSString`。后台必须已配置匹配规则；应用级/广告位级/Load 级语义和缓存限制见 [接入约束](integration.md)。`request.options` 是激励透传，不等同自定义分组。`.pb` 预置策略与三层流量分组是不同能力。

# MiAuto 0.1.4 — 2026-12-07

## 安装不再与 DiAuto 派生包冲突（#4）

`AndroidManifest.xml` 原先声明了 `signature` 级的
`com.andrerinas.openheadunit.permission.NAVIGATION_UPDATE`。contract 模块里的
`HeadUnit.packageName` 却是 `com.andrerinas.headunitrevived`
（`contract/.../HeadUnitIntent.kt:15`），所以车上已装该应用时，MiAuto 会报
`INSTALL_FAILED_DUPLICATE_PERMISSION` 装不上（#4 有 logcat）。现已移除这条自定义 `<permission>`，
`AapNavigationHelper` 在所有构建类型下只用同一个权限常量。发布包的 `aapt dump permissions` 已确认无自定义权限。

## 可选 5 GHz 信道，不再强推 36（#46/#55/#45）

采纳 PR #59：连接设置页新增 ICCOA 卡片，可改手机看到的车机名，并选择 5 GHz P2P 信道
（自动 / 149 / 153 / 157 / 161 / 165）。自动模式排除 36/5180 —— 部分车机 P2P 驱动拒绝把它当
GO 信道，表现为 SDK 错误码 10003。自己 `stopAdvertise()` 触发的 10008 在 1.5 秒内忽略，
不再被计成一次新的无线失败。改动后重建 SDK 配置。

## Surface 尺寸变化会重配解码器（#62/#19/#53）

摘取 zslgod/MiAuto（AGPL-3.0）的这部分：`surfaceCreated` 不再绑定尚未布局的 Surface；
`surfaceChanged` 把真实像素尺寸传给 `setSurface(surface, w, h)`。同一块 Surface 尺寸真变时会
先 pause 再重绑，而不是被「同一个 Surface」分支吞掉；`startCast` 改用带
`IAppSurfaceStateListener` 的四参重载，诊断里能区分「链路通了」和「首帧真的出来」。
该 fork 的显示比例 / 黑边部分**没有**采纳。

## 已验证 / 未验证

已验证：727 个单测全绿；本地化检查（966 条 × 4 语言）；`assembleGithubRelease` 通过；
`aapt dump permissions` 无自定义权限；versionCode 5 / versionName 0.1.4；签名证书 SHA-256
`2dbd314e…c3373` 与 0.1.0–0.1.3 一致。

未验证：**没有真机 / 真手机端到端**。5 GHz 信道、车机名反射、会话中旋转仍需实车回归。
PR #59 作者称在自己的测试机上用信道 153 跑到 100%，这是作者的证据，不是本项目的验证。

# MiAuto 0.1.3 — 2026-11-03

## 协商画布在非 1920x720 的屏幕上一直是错的

`MainActivity` 无条件按「长边在前」上报，`IccoaManager` 又兜底写死 `1920x720`。协商画布在
`init()` 那一刻定死，之后没有任何 API 能改 —— 于是竖屏车机或平板拿到的是横屏画布：画面被拉伸，
而 UIBC 触控是按 Surface **实际**尺寸映射的，于是点哪儿都不对。

- 画布改为运行时向系统要（`DeviceDisplay`：API 30+ 取窗口边界，更低版本取 `getRealMetrics()`，
  最后才退回 `Resources`），**拿不到就说拿不到**。量不到时等 400 ms 重试，最多六次 ——
  编一个常见值报上去会被静默写进协商结果，之后再没有环节纠正它。
- 上报顺序跟随屏幕方向设置（`ScreenSizePolicy`）：竖屏档短边在前、横屏档长边在前，
  系统缺省 / 自动档原样透传窗口此刻的方向。
- 如果量到的画布和灌进 `UCarConfig` 的那份不一致（旋转、换屏、改显示大小），
  现在会先拆掉 SDK 再重新 init 才重连。以前是拿着作废的旧 config 一直重播。

## 重播不再硬撞一个正在回收的射频

异常断连后手机的 Wi-Fi P2P 组还在 teardown，车机却固定 1.2 秒就重播一次，连续撞
`10003` / `10006` / `10008`，每次都把共用射频推得更乱。现在连续无线建链失败按指数退避
（`1.2 s → 2.4 s → 4.8 s`，封顶 8 秒）；连接成功、投屏通道就绪、以及任何非无线类错误都会把计数清零
（`ReconnectBackoff`）。

## 鸣谢

以上两项都取自 [guo-zhc/MiAuto](https://gitee.com/guo-zhc/MiAuto)（AGPL-3.0）—— 本仓库 0.1.1 的
独立二开分支，它已经把这两处解决掉并写清了理由。

## 已验证 / 未验证

已验证：**723 个单测全绿，其中 15 个是新增的**（`ScreenSizePolicyTest`、`ReconnectBackoffTest`），
钉住上报顺序、重谈判定与每一档退避；Release APK 构建通过，签名与 0.1.0–0.1.2 一致，可原地覆盖升级。

未验证：真实车机。构建期间测试设备的无线 ADB 被关闭，所以这些都**没有上过硬件** ——
包括 `deInit()` + 重新 init 这条路径，它也是本版唯一有值得关注的失效模式的地方。
如果旋转之后重连开始失败，先查这里。

# MiAuto 0.1.2 — 2026-11-03


这一版只做一件事：**手机连上了，车机就真的能到投屏画面。** 下面每一条都追到了代码，不是照症状猜的。

- **修复：车机把每一次「连上了」都当成没连上。** `onConnectStateChanged` 的签名是
  `(deviceID, state, parameter)`，0.1.1 把第三个参数当状态用，于是所有回调（包括连接成功）
  都被映射成「广播中」：投屏页从不打开，车机还会在一个已经建立的会话底下继续重播。
  现在按 SDK 自身的状态码分发（`1` 断开、`2` 设备已连接、`3` 失败、`4` 投屏通道就绪、
  `5` 通道停止、`6`/`7` 手机侧前后台切换）。
- **修复：车机宣称了一个它永远拿不到的热点能力。** 侧载 APK 拿不到 `TETHER_PRIVILEGED`，
  热点根本起不来；可一旦宣称支持，手机就会优先走这条路，协商精确地死在 10%。现在只声明 Wi-Fi Direct。
- **修复：配对码看门狗会打断进行中的会话。** 它用错了参数判断「会话是否进行中」，于是 30 秒后
  在配对过程中重播，把用户正在输入的配对码换掉。现在状态 2/4/5 都算会话进行中。
- **修复：退出投屏再进来，画面回不来。** 起投标志从不清零，重建后的 Surface 永远交不到 SDK 手里，
  SDK 继续往废弃的缓冲区解码（`-19`）——黑屏但有声音。现在换 Surface 前先 `pauseCast()`。
- **新增：触控回传。** 车机屏幕上的点击与滑动会按 ICCOA 的 UIBC 通道回传给手机
  （原始 action、逐指针对应的 id）。
- **修复：32 位与 x86 车机启动即崩**（`UnsatisfiedLinkError: libusbio.so`）。这些 ABI 根本没有协议库，
  现在启动前先检查，缺失时首页直接说明原因并显示 CPU 架构，而不是崩溃。
- 连接失败时首页会显示 SDK 错误码；车机身份不再使用 `02:00:00:00:00:00` 这个蓝牙占位地址。

本次已验证：构建通过、708 个单测全绿（含 9 个新增用例，钉住状态映射与原生库检查）、
Release APK 可安装可启动。**本次未验证：** 真实手机的完整配对链路 —— 构建期间没有可用手机，
所以映射是对着 SDK 自己的回调验证的，不是对着一次真实会话。


# MiAuto 0.1.1 — 2026-10-13

- 仅文案修正，行为与 0.1.0 完全一致。ICCOA CarLink 是小米、OPPO、vivo 联合发起的标准，因此首页、「关于」「支持」页面、法务声明与文档统一改为并列书写「小米 CarWith / OPPO Car+ 车联 / vivo Jovi InCar」，不再只提小米。
- 首页法务声明补充了 ICCOA CarLink 的说明：它是由三家联合发起的车内互联标准，手机侧前端分别是 CarWith、Car+ 与 Jovi InCar。
- 新增繁体中文首页文案。此前该语言下没有对应文案，会显示英文。

# MiAuto 0.1.0 — 2026-10-13

- MiAuto 首个版本：把小米 CarWith、OPPO Car+ 车联与 vivo Jovi InCar 带上车的车机端应用，以 DiAuto Pro 与 Open Headunit 为基座。
- 手机侧协议改用 ICCOA CarLink，不再依赖 Android Auto。车机通过蓝牙与 Wi-Fi（Wi-Fi Direct 或本地热点）与手机配对，也支持 USB。
- 以独立包名 com.miauto.app 安装，可与 DiAuto 在同一台车机上共存。
- 全面采用 MiAuto 品牌：毛玻璃风格 MA 启动图标与开屏、自有应用名、自有「关于」与「支持」页面。
- 面向车机的首页会显示 CarLink 配对码，并提供连接、诊断、自动连接、显示与性能、权限等设置。
- 支持诊断报告导出与自动重连；沿用 DiAuto 与 Open Headunit 的界面与主题。
- 继承全部多语言支持，含简体中文与繁体中文。

其他车机与持续性能不作保证。

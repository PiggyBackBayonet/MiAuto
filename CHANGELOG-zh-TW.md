# MiAuto 0.1.4 — 2026-12-07

## 安裝不再與 DiAuto 衍生包衝突（#4）

`AndroidManifest.xml` 原先宣告 `signature` 級的
`com.andrerinas.openheadunit.permission.NAVIGATION_UPDATE`；contract 模組的
`HeadUnit.packageName` 卻是 `com.andrerinas.headunitrevived`，因此車上已安裝該應用時，
MiAuto 會以 `INSTALL_FAILED_DUPLICATE_PERMISSION` 安裝失敗（#4 有 logcat）。现已移除該自訂
`<permission>`，`AapNavigationHelper` 在所有建置類型下只用同一個權限常數。

## 可選 5 GHz 頻道，不再強推 36（#46/#55/#45）

採納 PR #59：連線設定頁新增 ICCOA 卡片，可改手機看到的車機名稱，並選擇 5 GHz P2P 頻道
（自動 / 149 / 153 / 157 / 161 / 165）。自動模式排除 36/5180 —— 部分車機 P2P 驅動拒絕將其作為
GO 頻道，表現為 SDK 錯誤碼 10003。自己 `stopAdvertise()` 觸發的 10008 在 1.5 秒內忽略。

## Surface 尺寸變化會重新設定解碼器（#62/#19/#53）

摘取 zslgod/MiAuto（AGPL-3.0）的這部分：`surfaceCreated` 不再綁定尚未配置的 Surface；
`surfaceChanged` 把真實像素尺寸傳給 `setSurface(surface, w, h)`；`startCast` 改用帶
`IAppSurfaceStateListener` 的四參數重載。該 fork 的顯示比例 / 黑邊部分**未**採納。

## 已驗證 / 未驗證

已驗證：727 個單元測試通過；本地化檢查（966 條 × 4 語言）；`assembleGithubRelease` 通過；
`aapt dump permissions` 無自訂權限；versionCode 5 / versionName 0.1.4；簽章指紋與 0.1.0–0.1.3 一致。

未驗證：沒有真車 / 真手機端到端。5 GHz 頻道、車機名稱反射、工作階段中旋轉仍需實車回歸。
# MiAuto 0.1.3 — 2026-11-03

這一版兩項改進都來自 [guo-zhc/MiAuto](https://gitee.com/guo-zhc/MiAuto)（本專案 0.1.1 的獨立二開分支）。

## 協商畫布在非 1920x720 的螢幕上一直是錯的

`MainActivity` 無條件按「長邊在前」上報，`IccoaManager` 又寫死 `1920x720` 兜底。協商畫布在
`init()` 那一刻定死，之後沒有任何 API 能改 —— 豎屏車機或平板因此拿到橫屏畫布：畫面被拉伸，
而 UIBC 觸控是按 Surface **實際**尺寸映射的，于是點哪兒都不對。

- 畫布改為執行時向系統要（`DeviceDisplay`），量不到時等 400 ms 重試，最多六次；絕不編一個值頂替。
- 上報順序跟隨螢幕方向設定（`ScreenSizePolicy`）：豎屏檔短邊在前、橫屏檔長邊在前，
  系統預設 / 自動檔原樣透傳。
- 畫布與灌進 `UCarConfig` 的那份不一致時，先拆掉 SDK 再重新 init 才重連。

## 重播不再硬撞正在回收的射頻

異常斷連後手機的 Wi-Fi P2P 組還在 teardown，車機卻固定 1.2 秒重播一次，連續撞
`10003` / `10006` / `10008`。現在按指數退避（`1.2 s → 2.4 s → 4.8 s`，上限 8 秒）。

# MiAuto 0.1.2 — 2026-11-03

手機連上了，車機就真的會到投屏畫面。0.1.1 把 SDK 的 `parameter` 參數當成連接狀態，
於是每一次「連上了」都被當作「還在廣播」。

- 狀態碼改為按 SDK 自身語意分派；連上就開啟投屏頁，30 秒重播看門狗不再打斷進行中的會話。
- 不再宣稱側載 APK 永遠拿不到的「車機熱點」能力 —— 那正是手機卡在協商 10% 的原因。
- 退出再進投屏不再黑屏（更換 Surface 前先讓 SDK 停手，再綁定新 Surface）。
- 車機螢幕上的觸控會回傳給手機（ICCOA UIBC）。
- 32 位元 / x86 車機不再啟動即閃退，首頁直接說明 CPU 架構不支援。

# MiAuto 0.1.1 — 2026-10-13

- 僅文案修正，行為與 0.1.0 完全一致。ICCOA CarLink 是小米、OPPO、vivo 聯合發起的標準，因此首頁、「關於」「支援」頁面、法務聲明與文件統一改為並列書寫「小米 CarWith / OPPO Car+ 車聯 / vivo Jovi InCar」，不再只提小米。
- 首頁法務聲明補充了 ICCOA CarLink 的說明：它是由三家聯合發起的車內互聯標準，手機側前端分別是 CarWith、Car+ 與 Jovi InCar。
- 新增繁體中文首頁文案（此前該語言下會顯示英文）。

# MiAuto 0.1.0 — 2026-10-13

- MiAuto 首個版本：把小米 CarWith、OPPO Car+ 車聯與 vivo Jovi InCar 帶上車的車機端應用，以 DiAuto Pro 與 Open Headunit 為基座。
- 手機側協定改用 ICCOA CarLink，不再依賴 Android Auto。車機透過藍牙與 Wi-Fi（Wi-Fi Direct 或本機熱點）與手機配對，也支援 USB。
- 以獨立套件名稱 com.miauto.app 安裝，可與 DiAuto 在同一台車機上共存。
- 全面採用 MiAuto 品牌：毛玻璃風格 MA 啟動圖示與開屏、自有應用程式名稱、自有「關於」與「支援」頁面。
- 面向車機的首頁會顯示 CarLink 配對碼，並提供連線、診斷、自動連線、顯示與效能、權限等設定。
- 支援診斷報告匯出與自動重連；沿用 DiAuto 與 Open Headunit 的介面與主題。
- 繼承全部多語言支援，含簡體中文與繁體中文。

其他車機與持續效能不作保證。

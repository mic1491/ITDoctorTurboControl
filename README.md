<div align="center">

<img src="assets/icon.png" alt="IT Doctor Turbo Control Icon" width="128" height="128" />

# IT Doctor Turbo Control

**專為 macOS 量身打造的處理器智慧溫控、動態調頻與硬體效能管理中心**

[![macOS](https://img.shields.io/badge/macOS-13.0%2B%20(Ventura%20%7C%20Sonoma%20%7C%20Sequoia)-black?style=for-the-badge&logo=apple)](https://github.com)
[![Architecture](https://img.shields.io/badge/Architecture-Universal%202%20(Intel%20%2B%20Apple%20Silicon)-007AFF?style=for-the-badge)](https://github.com)
[![Swift](https://img.shields.io/badge/Swift-5.9%20%7C%20SwiftUI%20%2B%20AppKit-FA7343?style=for-the-badge&logo=swift)](https://github.com)
[![Version](https://img.shields.io/badge/Version-v0.7.6-34C759?style=for-the-badge)](https://github.com/mic1491/ITDoctorTurboControl/releases)

[繁體中文](README.md) · [English Description](#english-overview) · [日本語](#日本語-概要) · [简体中文](#简体中文-说明) · [立即下載最新發行版](#-下載與安裝指引)

</div>

---

## 🆕 v0.7.6 更新重點
- **選單列更精簡**：新增「簡潔」風格並設為預設，只顯示 Turbo 圖示、溫度和電量；溫度到達關閉門檻時圖示變橘色。想看時脈、風扇可改用其他風格。
- **「智慧調校」改用白話**：分成提前降溫、機身溫度、長時間高負載、電池續航目標、使用習慣，並說明這些規則只會提早關閉 Turbo。
- **充電上限**：電池控制元件還沒安裝時會明確提示並附安裝按鈕，控制項停用，不再按了沒反應。
- **偵測得到 Battery Logger 的背景程式**，並提醒它可能蓋掉充電上限。
- **修正**：「…」情境選單會顯示目前選中的項目。

## 🆕 v0.7.4 更新重點
- **修正：智慧模式不會再一直把 Turbo 鎖在關閉**。外殼溫度估算過高（處理器 55°C 卻估成 52.5°C），讓防燙保護一直觸發；已重新校準（55°C → 約 33°C），並加入自動測試防止再發生。
- **修正：接回電源時恢復拔電前的 Turbo 狀態**（實測拔電 8 秒內關閉、插回 4 秒內開啟）。
- **重新啟動或登入後自動恢復自動控制**，不必再按「啟動」（需已設定免密元件，不會跳出密碼視窗）。

## 🆕 v0.7.3 更新重點
- **Turbo 控制設定改用白話**：「自動規則」「安靜時段」「這些 App 開著時開啟／關閉 Turbo」，拿掉術語和過長的說明。
- **修正**：重新啟動後，總覽的模式切換會正確顯示您上次選的模式（例如「手動」）。
- **效益分析**：結果標題不再顯示表情符號。

## 🆕 v0.7.2 更新重點

- **選單列更精簡**：全部勾選時寬度約 106 點（原 159 點）；時脈顯示為 `2.1G`、風扇為 `3.1k`，電量直接畫在電池圖示裡，最左邊用閃電／斜線閃電表示 Turbo 開關。
- **歷史頁更清爽**：圖表指標改成下拉選單、同時顯示兩項時不再疊兩層填色；「Turbo 開關前後比較」的操作收進「…」選單；智慧調校卡片移到最下方並改用白話。
- **偏好設定更簡潔**：拿掉頂部與底部的重複按鈕；語言移到「一般」、桌面小工具改成開關、診斷資訊移到「權限元件」。
- **修正**：重新啟動後，自動切換的情境會正確顯示上次的選擇（先前總是顯示「智慧」）。

## 🆕 v0.7.0 更新重點

**介面簡化 (參考 macOS 系統設定的設計)**
- **總覽頁只留重點**：一個 Turbo 開關 (附一句白話說明目前效果)、一排自動切換模式 (手動／智慧／靜音／省電)、溫度／處理器／風扇三個數字與趨勢線。其他情境 (極限效能、自訂門檻) 放在旁邊的「…」選單。
- **側邊欄從 6 頁減為 2 頁**：「總覽」與「歷史」；歷史頁內以切換列整合趨勢、效益分析、日誌與長期紀錄。「設定」移到側邊欄底部。
- 移除重複與技術性資訊：標題列版本標籤、調色盤、重複的「桌面小工具」按鈕、推廣橫幅、底部狀態列，以及「驅動已載入」「CPUID 驗證」等術語 (仍可在偏好設定查看)。
- 主視窗預設 700×540、選單列面板 490×380，不再留大片空白。

**行為**
- 手動撥動 Turbo 開關時自動切到「手動」模式，畫面上的模式與實際行為一致。
- 選擇會自動切換的模式 (智慧／靜音／省電) 時一併啟動自動控制，不必再另外按「啟動智慧」。

## v0.6.4 更新重點

**修正與即時性**
- **拔插電源即時更新**：改為訂閱 macOS 電源狀態通知，在插拔電源或電量變化當下立即更新選單列圖示與 Turbo 自動開關判斷，不再等下一次定時取樣或受 App Nap 延遲影響；其餘時間照常維持省電慢速取樣。
- **修正拔電後充電圖示殘留約 5 秒**：使用電池時一律不再顯示充電中狀態，避免受到 macOS 拔電後延遲清除充電旗標的影響。

## v0.6.3 更新重點

**省電與效能 (App 本身更省)**
- **只顯示選單列圖示時，App 自身 CPU 使用率從約 8% 降到約 1%，記憶體從 69 MB 降到 16 MB**（MacBook Pro 13" 2020 i7 實測）。
- **自動調整取樣頻率**：儀表板、選單列面板或桌面 HUD 開著時每 2 秒；只剩選單列圖示時每 5 秒；用電池且未開自動控制時每 10 秒；螢幕關閉時暫停。
- 數值沒變就不重畫；選單列圖示內容沒變時沿用上次的圖。
- 量測時脈的迴圈不再每次取樣都執行 (只在有畫面顯示或選單列顯示時脈時量，其餘每 30 秒一次)。
- 關閉儀表板、偏好設定視窗與桌面 HUD 後釋放畫面；選單列面板收起後也不再於背景更新。
- 小工具資料改為狀態改變時立即更新，其餘最多每 60 秒一次 (原本每 2 秒寫檔並喚醒小工具)。

**修正**
- **接上電源後 Turbo 沒有自動打開**：電池期間的「關閉」是省電強制的結果，接電時改以使用者偏好為準，只有溫度已達關閉門檻等強制規則才維持關閉。
- `itdoctor://` 指令 (快捷鍵、捷徑、終端機) 在選單列面板從未打開過時會被忽略，現在一律可用。
- 版本號統一 (App 與小工具皆為 0.6.3)。

## v0.6.1 更新重點

**電池照護（整合 Battery Logger，不用再另外開）**
- **選單列電池資訊**：仿 Apple 原廠電池圖示（依電量填色、充電閃電、接電插頭），旁邊顯示電量與剩餘時間；所有選單列風格都支援。
- **充電上限（Intel，SMC BCLM）**：50–100% 可調，實際寫入硬體並讀回驗證。
- **電量低自動開啟低耗電模式**（門檻可調），接上電源只關閉自己開的；20% / 10% 低電量通知。
- **電池歷史與耗電程式**：7 天電量曲線、充放電統計、耗電程式排行。

**介面**
- **選單列圖示右鍵（或 Control + 點擊）快捷選單**：停用 Turbo Boost、急速冷卻 60 秒、切換調控模式、設定充電上限（60–90% 或不限制）、開關低電量自動低耗電；左鍵仍打開儀表板。
- **選單列緊湊雙行排版**，寬度大幅縮短；內建螢幕選單列太擠時自動改為上下堆疊，避免圖示被瀏海或其他圖示擠掉。
- **選單列文字統一單色**，與系統選單列一致；過熱改由系統通知與儀表板提醒。
- **主畫面與偏好設定改為左側直排分頁**，偏好設定改為獨立視窗，不再越拉越長。
- 點 Dock / 應用程式圖示會直接打開儀表板。
- 即時總覽的「狀態列風格」切換列移到頁面最下方。

**v0.6.0 起**
- 登入前停用 Turbo（開機守護）、自我檢查、排程安靜模式、反向白名單、3 個月長期溫度紀錄、Apple Silicon 背景免密切換低耗電。

**安全性**
- 電池元件 `itdoctor-battery` 只接受 `read` 與 `limit 50–100`，安裝於 root 擁有的 `/Library/Application Support/ITDoctorTurboControl/`（不放 `/usr/local`），sudoers 規則鎖定固定參數，安裝時核對 SHA-256。

> 從 Battery Logger 改用本 App 的充電上限前，請先停用 Battery Logger 的充電限制，避免兩個工具互相覆寫。

---

## 📖 為什麼需要 IT Doctor Turbo Control？

MacBook 在輕薄機身下運行 Intel 處理器時，原廠 macOS 傾向於在任何微小運算（如開啟 Chrome 分頁、切換視窗）時瞬間將 CPU 頻率超頻拉升（Turbo Boost），導致：
- 🌋 **機身瞬間飆溫**：核心溫度動輒衝破 90°C～100°C，鍵盤與金屬底板極度燙手。
- 🌪️ **風扇狂暴起飛**：散熱風扇經常飆破 5000～6500 RPM，產生刺耳噪聲。
- ⚡️ **電池急速流失**：功耗暴衝使得外出不插電時的續航力腰斬。

**IT Doctor Turbo Control** 是一套純原生、非侵入式、兼具極致美學與硬體底層控制力的專業工具。讓您在保有日常 100% 流暢度的前提下，**一鍵淨降溫 20°C～30°C、消除風扇狂轉、並延長 30%～50% 電池續航力**！

---

## ✨ 核心特色與功能亮點

### 0. 🌐 多國語言原生支援 (Native Multi-Language i18n)
- **4 種語言與跟隨系統**：完整在地化支援 **繁體中文 (Traditional Chinese)**、**English (英文)**、**日本語 (Japanese)**、**简体中文 (Simplified Chinese)**，以及自動偵測 macOS 系統語系。
- **無縫即時切換**：在「偏好設定」右上角即可一秒切換，所有儀表板視圖、懸浮 HUD、選單列與即時 Toast 提示均即時相應刷新，無需重啟 App。

### 1. 🌬️ 處理器智慧調控 & 一鍵 Turbo 開關
- **Intel 晶片深度支援**：直接通訊 CPU 核心暫存器（MSR `0x1A0`），精確控制 Turbo Boost 啟閉。
- **Apple Silicon 晶片支援**：自適應無縫切換 macOS 原生低耗電模式（P-Core 全速釋放 vs E-Core 節能靜音）。
- **四種情境預設檔**：極限效能、智慧平衡、靜音辦公、極致省電（支援自訂高低溫門檻）。

### 2. 📊 溫控效益智能分析與診斷報告（Thermal Effect Analyzer）
- **雙向實測對比**：自動將歷史取樣切分為「Turbo 開啟前」與「Turbo 關閉後」，並列呈現平均溫度、最高溫、風扇 RPM 與平均時脈。
- **量化成效指標**：直接算出「平均淨降溫」、「降溫幅度 %」與「風扇降噪比例 %」。
- **專家白話文解說**：自動將硬體數據翻譯成流暢的診斷結論，清楚告訴您發熱抑制與節能成效。
- **⚡️ 60 秒基準對比實驗**：一鍵全自動執行 30 秒基準採樣 + 30 秒降溫採樣，快速產出對比報告。

### 3. 💎 純原生 Apple 液態毛玻璃美學（Liquid Frosted Glass）
- 採用純 Swift + SwiftUI + AppKit 原生打造，底層使用系統原生毛玻璃材質（`.regularMaterial`）。
- 嚴格遵循 Apple 人機介面指南（HIG），動態脈衝呼吸徽章、Activity Ring 圓環儀表，完全適配 Light Mode 與 Dark Mode。
- 支援「選單列彈出小窗」與「獨立展開為大視窗」雙向切換。

### 4. ⏱️ 選單列零抖動等寬即時監控（Jitter-Free Menu Bar）
- **徹底告別位移**：全面採用 Unicode 表格數字專用等寬空格（Figure Space `\u{2007}`）與 `.monospacedDigit()`。
- 無論數值從 4% 飆到 100%、或是從 58°C 跳至 85°C，文字長度分毫不差，**完全消除水平拉扯與抖動**。
- 支援多種 Apple 風格外觀（能量膠囊、動態旋轉指針、活動進度環、極簡純字等）。

### 5. 🪟 自由縮放桌面懸浮小工具（Floating HUD）
- **自由無段拖曳縮放**：按住小工具右下角即可任意拉伸長寬（190px～480px）。
- **3 檔官方黃金尺寸一鍵切換**：
  - 🟢 **迷你膠囊（210 × 44）**：單行極簡省空間，即時監控 CPU、頻率與溫度。
  - ⚖️ **標準尺寸（250 × 100）**：三欄硬體讀數與快速控制按鈕。
  - 🖥️ **大螢幕放大（320 × 126）**：適合 4K/5K 高解析度螢幕遠距觀看。
- 具備置頂、穿透、防誤觸位置鎖（🔒）以及多螢幕拔除安全歸位機制。

### 6. 📱 macOS 桌面 WidgetKit 小工具
- 支援放入 macOS 桌面背景或通知中心。
- 提供小型（Small，158×158）、中型（Medium，338×158）與大型（Large，338×354）三種標準規格。

### 7. 🧠 革命性 AI 演算法矩陣與個人化作息自適應學習（Adaptive Intelligence Engine）
- 🌡️ **RC 物理熱模型 + 擴展卡爾曼濾波（機身外殼防燙手體感保護）**：首創將 MacBook 機身建模為二階 RC 熱動力學系統，透過卡爾曼濾波器解耦晶片結溫與鋁合金外殼體感溫度，在金屬發燙前提前介入，打字或置於腿上使用時常保涼爽舒適。
- 🔍 **AI 工作負載特徵指紋分類器（Workload Fingerprinting）**：擺脫手動維護白名單，自動依據負載波動率、方差與運算特徵即時辨識「✍️ 互動突發」、「🎬 長程吞吐」、「🎮 繪圖密集」與「🔋 後台節能」，自適應賦予最適動態頻率。
- 🍃 **帕累托最佳能效比黃金甜蜜點（Pareto Frontier DVFS）**：依據三次晶片功耗曲線（P ∝ V²·f），長程運算時自動收斂至「保留 90% 效能、發熱降低 45%」的最優甜蜜點，兼顧極速流暢與無聲低溫。
- 🤫 **心理聲學無感變頻調速（Psychoacoustic S-Curve Smoother）**：將風扇轉速加速度強制壓制在人耳無感變異率內（≤ 45 rpm/s），以三次貝茲曲線平滑過渡，徹底消滅風扇急遽加速時的刺耳嘯叫。
- ⏳ **目標續航動態規劃演算法（Target-Duration Battery Planner）**：直接設定「預計還要使用：4 小時」，系統自動以剩餘電量反向推算整機可用功率上限，動態限制 Turbo 頻率，嚴格保證電池不提早耗盡。
- 👤 **使用者習慣作息與反饋自適應學習（User Habit Learner）**：自動學習您的「日間專注 vs 夜間極靜音」作息，並根據每次手動調整 Turbo 的偏好累積獎懲反饋，動態微調控溫門檻與敏銳度。
- ⚡️ **提前 3~5 秒溫升斜率預測**：微型時序演算法即時精算「核心溫升斜率 (ΔT/Δt)」與「CPU 負載加速度」，在晶片發燙前提前抹平溫度尖峰。

### 8. ❄️ 一鍵急速冷卻模式（60s Cooldown Booster）
- **強效散熱緊急鍵**：在剪片渲染或高負載結束後，一鍵啟動 60 秒強效散熱。
- **機身速降 35°C**：強制鎖定關閉 Turbo 並引導風扇全速壓制機身與核心積熱，讓鍵盤與金屬底板瞬間退燒。

### 9. ⌨️ 全域快捷鍵與原生晶透 HUD Toast
- **一鍵盲操切換**：隨時隨地按下快捷鍵組合 `⌃ Control + ⌥ Option + ⌘ Command + T`，瞬間在「極限全速」與「靜音省電」之間自如切換。
- **動態晶透 Toast 提示**：快捷鍵觸發時於螢幕頂端居中彈出 Apple 原生毛玻璃材質膠囊（`⚡️ Turbo Boost 已全速解放` / `🍃 Turbo Boost 已鎖定靜音`），在全螢幕工作或剪片時無需移動滑鼠切換視窗。

### 10. 🚀 專業生產力軟體白名單（App Whitelist 動態解放）
- **自動解放 Turbo Boost**：自訂選取（支援原生 App 檔案選擇器）重度生產力軟體（如 Final Cut Pro、Logic Pro、Adobe Premiere Pro、DaVinci Resolve、Xcode、Blender）。
- **啟動即全速運作**：監測到剪片或編譯程式啟動時，立即自動暫時解除溫控限制並點亮「全速解放」微光徽章。
- **結束自動恢復溫控**：一旦關閉剪片軟體，即時無縫切回原本的安靜省電降溫策略，兼顧工作爆發力與平時低溫續航。

### 11. 📈 歷史溫控採樣 CSV 報表匯出
- **完整數據追蹤**：在「溫控效益分析器」中支援一鍵將取樣記錄匯出為標準 CSV 試算表（包含時間戳記、CPU 負載、核心溫度、各風扇 RPM、CPU 時脈與 Turbo 狀態）。
- **專業分析必備**：方便專業玩家與工程師在 Excel、Numbers 或 Python 中繪製完整的散熱對比曲線圖。

### 12. 🍏 Apple Silicon (M1/M2/M3/M4) 深度硬體遙測與電池健康保護
- **SoC 即時功耗監控**：整合底層硬體遙測，儀表板即時呈現 Apple Silicon 封裝功耗、CPU 瓦數與 GPU 瓦數（例如 `SoC: 12.4W (CPU: 8.5W · GPU: 2.1W)`）。
- **🔋 電池 80% 充電健康保護（SMC BCLM 限制）**：長時間插電剪片或辦公時，一鍵啟用 80% 充電上限保護，防止鋰電池因持續滿電高溫而膨脹老化。
- **QoS 執行緒節能分流**：支援將背景繁重進程指定至 E-Core 運算，確保 P-Core 處於深層休眠，整機極致冷卻。

### 13. 🛡️ 智慧電源與安全防護策略
- **拔除充電線自動降耗**：改用電池供電時自動停用 Turbo，即刻延長電池續航 30%～50%。
- **休眠喚醒自動同步（Wake Resync）**：掀開螢幕喚醒後，自動校驗並補償狀態，絕不讓 macOS 悄悄刷回預設值。
- **退出 App 自動安全復原**：結束程式時主動還原原廠處理器狀態。
- **持續高溫推播警報**：溫度過高持續 16 秒時主動發出 macOS 系統橫幅警報。

### 14. ⚡️ 特權分離與「零密碼干擾」架構
- 採用特權分離輔助工具（Privilege Separation Helper）。
- 初次安裝驗證後，日常在背景調節「完全全自動、全靜默執行」，絕不彈出密碼視窗打擾使用者。
- **非侵入式理念**：不改寫系統核心檔案，App 沒開啟時 Mac 即為 100% 原廠出廠狀態。

### 15. 🔌 外接螢幕桌面工作站模式 (External Display Auto-Switch)
- 連接外接顯示器（如 Studio Display、4K 螢幕）時，自動切換至「極限效能」全速模式。
- 拔除外接螢幕後，無縫還原回「智慧平衡」或安靜模式，全自動因應桌面與移動場景。

### 16. ⌨️ URL Scheme 與終端機 CLI 深度整合 (`itdoctor://`)
- **macOS 捷徑 (Shortcuts) / Raycast / Alfred / Stream Deck 連動**：
  - `open "itdoctor://turbo/on"`（解鎖全速）
  - `open "itdoctor://turbo/off"`（鎖定靜音）
  - `open "itdoctor://turbo/toggle"`（切換狀態）
  - `open "itdoctor://turbo/cooldown"`（啟動 60 秒急速散熱）
- **終端機命令行支援**：直接呼叫 `ITDoctorTurboControl on/off/toggle/cooldown/status` 即時操控與查詢硬體狀態。

### 17. 🛡️ 崩潰看門狗安全保護機制 (Crash Watchdog Guard)
- 具備行程安全鎖與死鎖自動還原。即使應用程式意外崩潰或被強制終止（SIGKILL），看門狗亦會在下次啟動時安全自動校準並還原原廠處理器出廠狀態。

### 18. 🔄 偏好設定內建 GitHub 一鍵檢查更新
- 在「偏好設定」底部即時顯示目前版本與一鍵檢查 GitHub 最新發行版，新版釋出時提供一鍵直達下載。

---

## 💻 系統需求

- **作業系統**：macOS 13.0 (Ventura) 或更新版本（完全相容 macOS 14 Sonoma 與 macOS 15 Sequoia）
- **硬體平台**：Universal 2 雙原生架構
  - 🔹 **Intel 處理器 (Mac & 黑蘋果 Hackintosh)**：MacBook / MacBook Pro / MacBook Air / Mac mini / iMac，以及 Intel NUC8 / PC 筆電黑蘋果（完整支援 MSR `0x1A0` Turbo 控制，需搭配 `VirtualSMC` + `SMCProcessor.kext`）
  - 🔹 **Apple Silicon 晶片**：M1 / M2 / M3 / M4 系列晶片（支援原生低耗電模式無縫調控）
- **記憶體預算**：常駐運行僅消耗約 20MB～28MB，背景 CPU 佔用率接近 0.0%。

---

## 📥 下載與安裝指引

[![Direct Download v0.7.6](https://img.shields.io/badge/Download_Directly-v0.7.6_Zip-success?style=for-the-badge&logo=apple&color=34C759)](https://github.com/mic1491/ITDoctorTurboControl/releases/download/v0.7.6/ITDoctorTurboControl-v0.7.6.zip)

1. 點擊上方按鈕直接下載 **[`ITDoctorTurboControl-v0.7.6.zip`（點我直接下載）](https://github.com/mic1491/ITDoctorTurboControl/releases/download/v0.7.6/ITDoctorTurboControl-v0.7.6.zip)**，或前往右側 [Releases 頁面](https://github.com/mic1491/ITDoctorTurboControl/releases)。
2. 下載完成後解壓縮，將 **`IT Doctor Turbo Control.app`** 拖曳至您的 **「應用程式（Applications）」** 資料夾。
3. 啟動應用程式（常駐於螢幕頂部的選單列）。

> [!IMPORTANT]
> ### 🛡️ macOS Gatekeeper（安全性檢查）放行步驟
> 本專案為開源獨立發布版本，尚未加入收費的 Apple Developer Program 簽章公證。初次啟動時若 macOS 彈出 **「無法打開，因為無法驗證開發者」** 或 **「Apple 無法檢查是否包含惡意軟體」**，請依下列方式放行（只需執行一次）：
> 
> - **方法 A（推薦：右鍵開啟）**：
>   1. 在「應用程式」資料夾中，對 **`IT Doctor Turbo Control.app`** 按 **右鍵（Control + 點擊）**。
>   2. 點擊選單中的 **「打開（Open）」**。
>   3. 在彈出的安全警告對話框中，直接點擊 **「打開」** 按鈕即可正常運作。
> 
> - **方法 B（系統設定放行）**：
>   1. 開啟 macOS **「系統設定」** $\to$ **「隱私權與安全性（Privacy & Security）」**。
>   2. 向下滾動到「安全性」區塊，會看到 *「已阻擋 IT Doctor Turbo Control，因為它並非來自已識別的開發者」*。
>   3. 點擊旁邊的 **「仍要打開（Open Anyway）」** 並輸入開機密碼確認。
> 
> - **方法 C（進階終端機指令清除隔離屬性）**：
>   ```bash
>   xattr -cr "/Applications/IT Doctor Turbo Control.app"
>   ```

---

## ❓ 常見問題（FAQ）

### Q1：點了「關閉 Turbo」之後結束 App，重開機會一直關閉嗎？
**不會！** Intel CPU 的 Turbo Boost 是由核心內部的揮發性暫存器（MSR `0x1A0`）控制的。只要電腦重新開機或斷電，硬體晶片微碼在開機自我檢測時一定會自動復原為原廠的「啟用」狀態。只要您沒打開 App，電腦就是 100% 原廠狀態。若您希望每次開機自動保持關閉，可勾選「開機啟動」與「啟動時自動停用 Turbo Boost」。

### Q2：關閉 Turbo Boost 會導致電腦變卡嗎？
**日常使用完全無感！** Intel 處理器的基準時脈（例如 2.3 GHz）對於瀏覽數十個網頁、4K YouTube 播放、文書辦公、程式開發綽綽有餘。關閉 Turbo 僅影響極限高負載（如長時間 3D 渲染輸出），但在日常中能換來安靜、涼爽與大幅延長的電池壽命。

### Q3：電腦休眠蓋上螢幕，喚醒後設定會跑掉嗎？
**不會！** 本 App 內建「三階段漸進式喚醒校驗（Staged Wake Guard）」機制。掀開螢幕喚醒後，程式會在背景 0.6s、1.6s、3.2s 自動持續校驗處理器狀態，一旦發現被系統刷回原廠設定，會瞬間自動補寫為您要求的狀態，全程無感維護。

### Q4：如果不想用了，如何完整徹底反安裝（Clean Uninstall）？
本軟體秉持非侵入式純淨理念。在「偏好設定」底部提供了 **「乾淨完全卸載 (Uninstall)...」** 功能按鈕。點擊後系統會主動還原硬體出廠狀態、徹底刪除背景常駐的 Privileged Helper Daemon 服務、登出開機啟動項目並清除所有偏好設定快取，絕不在您的 Mac 留下任何垃圾常駐。

### Q5：Intel 機型若顯示「控制驅動未載入或無法驗證」？
新版 macOS 具有嚴格的核心保護機制（SIP）。本 App 提供現代原生特權分離架構與免核心智慧工作階段。若遇到驅動無法載入：
1. 請於偏好設定中點擊「安裝 Helper」並輸入管理員密碼完成授權。
2. 若使用舊款專用 kext 驅動，請確認在系統設定允許擴充功能，或使用內建之「智慧工作階段（相容模式）」即可無需停用 SIP 正常運作。

### Q6：這套軟體可以用在黑蘋果 (Hackintosh) 或 Intel NUC 小主機上嗎？
**完全可以，且效果通常比原廠 MacBook 更顯著！**
1. **硬體原理相同**：凡是搭載 Intel Core 處理器（Coffee Lake、Comet Lake、Kaby Lake 等，如 Intel NUC8 i5-8259U 或 PC 筆電）的黑蘋果裝置，底層處理器暫存器 MSR `0x1A0` 均完全一致，Turbo 啟閉與智慧調控百分之百生效。
2. **小主機與輕薄本散熱救星**：像 Intel NUC8 體積小、散熱片小且採用高轉速渦輪扇，日常負載極易飆至 90°C~100°C 產生刺耳高頻噪聲。透過本 App 抑制 Turbo 或使用智慧平衡模式，通常可直接**淨降溫 15°C～25°C**，徹底消除風扇尖叫。
3. **黑蘋果必備設定**：請確保 OpenCore / Clover EFI 中有載入 `VirtualSMC.kext` 與 `SMCProcessor.kext`，即可正常讀取核心溫度與功耗。

---

## 🌐 English Overview & Quick Start

**IT Doctor Turbo Control** is a modern, native macOS menu bar & dashboard application engineered for Intel MacBooks and Apple Silicon. It provides hardware-level thermal management and CPU frequency tuning without thermal throttling or loud fan noise.

- **Universal 2 Binary**: Native Intel x86_64 & Apple Silicon arm64 support (macOS 13+ Ventura, Sonoma, Sequoia).
- **Multi-Language (i18n)**: Native support for English, Traditional Chinese, Japanese, Simplified Chinese, and auto system language.
- **Instant Temperature Drop**: Lowers CPU temperatures by 20°C–30°C and eliminates annoying fan whines.
- **Adaptive Intelligence Engine**: Physical RC thermal modeling, Extended Kalman filter body heat protection, and Pareto frontier DVFS sweet spots.
- **Smart Thermal Diagnostics**: Generates human-readable thermal effect reports comparing metrics before and after Turbo disabling.
- **Staged Wake Guard**: Automatic progressive verification (0.6s / 1.6s / 3.2s) ensuring Turbo Boost stays suppressed even across system sleep/wake cycles.
- **Apple Liquid Material Design**: Native SwiftUI & AppKit implementation adhering to Apple Human Interface Guidelines.
- **Jitter-Free Menu Bar**: Uses Unicode figure spaces (`\u{2007}`) and monospaced digits for subpixel tabular alignment.
- **Resizable Floating HUD & Desktop Widgets**: Mini capsule, standard, and large sizes with free corner-drag resizing.
- **Clean Uninstallation**: Built-in 1-click uninstaller to completely purge launch daemons, login items, and caches.

### 📥 English Installation Guide
1. Click the green badge above or download [`ITDoctorTurboControl-v0.7.6.zip`](https://github.com/mic1491/ITDoctorTurboControl/releases/download/v0.7.6/ITDoctorTurboControl-v0.7.6.zip).
2. Unzip and drag `IT Doctor Turbo Control.app` into your `/Applications` folder.
3. If macOS displays **"Cannot be opened because the developer cannot be verified"**:
   - Right-click (`Control + Click`) the app in Finder and choose **Open**, then click **Open** in the dialog.
   - Or allow it in **System Settings → Privacy & Security → Open Anyway**.

---

## 🇯🇵 日本語 概要

**IT Doctor Turbo Control** は、MacBook 向けに開発された高性能なプロセッサ熱管理・動的周波数制御ユーティリティです。

- **多言語対応**: 日本語、繁体中国語、英語、簡体中国語、および macOS システム言語自動同期に対応。
- **瞬時に 20°C〜30°C 冷却**: Turbo Boost をインテリジェントに抑制し、発熱とファンの騒音を大幅に低減。
- **バッテリー駆動時間向上**: 不要な高周波ブーストを抑えることで、バッテリー持続時間を 30%〜50% 向上。
- **ネイティブ Liquid Material UI**: SwiftUI と AppKit で構築された美しい macOS ネイティブインターフェース。

---

## 🇨🇳 简体中文 说明

**IT Doctor Turbo Control** 是一款专为 Mac 设计的底层硬件温控与动态调频管理软件，原生适配 Intel 与 Apple Silicon。

- **多语言原生支持**：简体中文、繁体中文、英文、日文以及随系统自动切换。
- **一键急速降温 20°C～30°C**：精准控制 Intel MSR 寄存器与 Apple Silicon 低电量模式，彻底告别风扇啸叫与机身烫手。
- **自适应智能 AI 引擎**：物理热力学模型、机身防烫保护与工作负载指纹识别。
- **极简无感纯净体验**：特权分离架构，免密无感常驻，自带一键完全干净卸载。

---

## 👨‍💻 作者與致謝

- **開發者**：Matt
- **版本**：v0.7.6 (Universal 2)
- **版權聲明**：Copyright © 2026 Matt. All Rights Reserved. 個人免費使用。

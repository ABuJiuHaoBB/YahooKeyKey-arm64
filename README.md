# Yahoo! KeyKey（Apple Silicon / arm64 原生版）

本專案將 Yahoo! 開源的「Yahoo! KeyKey」輸入法由 **Intel 版轉譯為 Apple Silicon（arm64）原生版**，
在 Apple Silicon 上原生執行，不再依賴 Rosetta。支援 macOS 15.0（Sequoia）以上。

> **穩定版聲明**：本版（**v0.1.9**，2026-12-16）為修復「安裝／升級後自建 DataTables 被清空」、殘留舊版 LaunchServices 註冊，並移除 legacy DotMacKit.framework 後、本機測試通過的穩定版。
> 歡迎大家安裝使用；若遇到任何問題，請回報到本專案的 **GitHub Issues**。

## 安裝

1. 下載 `YahooKeyKey-arm64.pkg`（雙擊安裝，需管理員密碼；安裝到 `/Library/Input Methods`），
   或 `.dmg`（拖曳 `Yahoo! KeyKey.app` 到 `~/Library/Input Methods`）。
2. **登出再登入**（輸入法需重載才會生效）。
3. 系統設定 → 鍵盤 → 文字輸入 → 編輯 → 啟用 Yahoo! KeyKey。

> **首次開啟提示**：本版為 adhoc 簽署（未公證）。若 macOS 跳出「unidentified developer」，
> 在 Finder 對 App 按右鍵 →「打開」，或先執行 `xattr -cr "Yahoo! KeyKey.app"`。

## 本版（v0.1.9，2026-12-16）

- **移除 legacy DotMacKit.framework**：
  - `Preferences.app` 內原本還帶著 `DotMacKit.framework`（i386/ppc，arm64 不相容），但 `Preferences` 並未在 runtime 載入；本版直接移除整個 framework 與內部的 `.MacMessageManager.app`。
  - 偏好設定仍使用 arm64 stub（`Stubs/DotMacKit`），`Preferences`／`PhraseEditor` 仍是 arm64，啟動正常。
  - 少了 `.MacMessageManager.app` 後，LaunchServices 不會再註冊這個巢狀 helper；搭配 v0.1.8 的 stale LS 清理，LS 只剩主 App、`Preferences.app`、`PhraseEditor.app` 三筆。
- Issue #14 的倉頡選字順序仍待處理。

## 本版（v0.1.8，2026-12-16）

- **修正 Issue #14 的重複 input source（安裝後 Yahoo! KeyKey 出現多個）**：
  - 安裝器 `preinstall` 會用登入使用者的 LaunchServices database，取消所有舊版 `Yahoo! KeyKey` 路徑註冊（archive/build/test 副本、舊 `~/Library/Input Methods` 等），只保留 `/Library/Input Methods` 新 App。
  - 只取消註冊、不刪檔；升級後不會因舊註冊而出現多個 KeyKey。
  - 仍保留 Issue #16 的 DataTables 備份／還原邏輯。
- 倉頡選字順序與原版差異仍在 Issue #14 追蹤中（本版尚未處理）。

## 本版（v0.1.7，2026-12-15）

- **修正 Issue #16：升級後自建的模組（DataTables）被清空**：
  - 安裝／升級前，安裝器會先備份 `Contents/Resources/DataTables`（含使用者自建的 `.cin`，例如 `Generic/liu3.cin`）。
  - 安裝後只補回「新版 App 沒有的」檔案，不覆蓋新版內建 `.cin`；備份暫存於 `/tmp/ykk-datatables-backup`，還原後自動清除。
  - 使用者也可把自建 `.cin` 放在 `~/Library/Application Support/Yahoo! KeyKey/DataTables`（輸入法原生支援的使用者資料目錄），升級時不受影響。

## 本版（v0.1.6，2026-10-09）

- 修復「軟體更新」背景下載：按下「下載更新」後，即使關閉「偏好設定」視窗，下載也會在背景下繼續；重新開啟「偏好設定」時會顯示目前的下載進度，不會重頭下載。

## 本版（v0.1.5，2026-10-07）

- 修復倉頡「標點符號樣式」：補上混寬／半形標點表，選項現在會生效。
- 動態字頻調製已驗證。

## 本版（v0.1.4，2026-10-04）

- 改善智慧注音（好打注音）選字準確度。
- 語料庫大幅擴充。
- 依使用者回報的 124 筆常用詞，提升選字機率。
- 修正「偏好設定」開啟問題（Preferences.app 可正常開啟）。
- 手動選字後的詞彙會自動學習並加權（後續優先選出）。
- **最低 macOS 15.0（Sequoia）以上**（已重新編譯設定部署版本，相容 macOS 15/26/27）。

## 本版（v0.1.3，2026-09-26）

### 軟體更新（自動檢查版本）

- 還原「軟體更新」介面：顯示「立刻檢查」按鈕、「啟動時檢查」勾選框、檢查時間與版本資訊欄位。
- 版本檢查改用 GitHub：讀取 `version.json`，取代失效的 Yahoo 舊伺服器。
- 檢查到新版時，出現「下載更新」按鈕：
  - 按下即直接下載最新 `.pkg` 到 `~/Downloads`，並自動開啟安裝器（免再自行雙擊）。
  - 下載失敗時，自動開啟 GitHub 發布頁（fallback）。
- 支援「啟動時檢查」（勾選後啟動即自動檢查）。

### 版本資訊與安裝畫面

- 「您目前使用的版本」顯示 `1.1.2535-arm64(0.1.3)`。
- 安裝器第一畫面顯示「安裝「Yahoo! KeyKey 0.1.3」」；pkg 版本識別為 `0.1.3`。
- 「上次檢查更新的時間」完整顯示（含時、分、秒）。

## 本版（v0.1.2，2026-09-24）

- 修正「好打注音（智慧注音）」連續打字卡頓：組字引擎改為「前向 beam 剪枝」，
  限制候選路徑探索量，避免同音字 × 多字組合造成指數爆炸（卡頓/彩球）。
- 提升「好打注音」選字準確度：
  - 放寬組字區間（考量更長的詞/句子，長詞優先）。
  - 調整自動組字（autocommit）門檻為滿 4 字，長詞優先、避免過早斷字。
- 偏好設定「軟體更新」的「您目前使用的版本」顯示為 `1.1.2535-arm64(0.1.2)`。

## 本版（v0.1.0，2026-09-22）

- 已轉譯為 **arm64 原生**：主程式、Preferences.app、PhraseEditor.app 均為 arm64（不再依賴 Rosetta）。
- 修正「偏好設定打不開」：補上 Preferences.app / PhraseEditor.app 的 MainMenu.nib（ibtool 改用完整 Xcode）。
- 移除 DownloadUpdate.app、InstallerHelp.app（已從選單移除、無程式碼啟動）。
- 新增「安裝後提醒」：pkg 安裝完成後跳出提醒，告知需重新啟動（或登出再登入）輸入法才會生效。
- 修正「傳統注音」選字框不出現、選單反白不能選（2026-09-18）。

## 已知限制

- 智慧注音（好打注音）的語言模型由開源「小麥注音（McBopomofo）」詞庫重建
  （原始 KeyKey.db 為 CEROD/SEE 加密，商用 codec 不在倉庫）。
- 傳統注音、倉頡、簡易/速成、Canton 可用。
- 本版為 adhoc 簽署（未公證），macOS 可能提示「unidentified developer」（見上）。

## 授權

BSD 3-clause（見 `LICENSE`）。第三方元件授權見 `THIRD_PARTY_NOTICES.txt`。

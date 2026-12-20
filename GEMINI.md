---
description: 開發協作守則與精簡約束規則：修改程式碼前先確認需求並預告後果，禁止全檔掃描與誤改大型資料及核心防呆邏輯。
---

# Antigravity 工作區精簡約束規則（smart-garbage-system）

## 1. 讀取與檢索邊界（省用量核心）
- **禁止全檔掃描**：修改 `index.html` 時，嚴禁從頭讀取或輸出整份檔案；僅允許用關鍵字／行號定位目標函式或 CSS 選擇器，讀取上下 30 行內的局部上下文。
- **唯讀資料鎖定**：未經使用者明確點名，禁止讀取、格式化或修改以下大型常數區塊：
  - `SVG_PATHS`
  - `CITIES`
  - `AREA_DIRECTORY`
  - `ROUTES`（含 `buildAllRoutes()`）
- **核心防呆鎖定**：除非本輪任務明確要求調整，不得改動 `patchKeyedList`、`uiPressing` 節流、`osrmThrottle` 與 `trafficSignalEngine`。

## 2. 修改與協作流程
1. **先確認、先預告再動手**：修改任何檔案或執行 `git push`（目標分支 `test-update`，禁止直接推向 `main`）前，必須先簡短列出：
   - 本輪預計修改的**檔案／函式／CSS 選擇器名稱**
   - 修改後的**預期結果與潛在副作用**
   - 任何需使用者先拍板的細節（禁止自行猜測）
   取得明確同意後才寫入檔案。
2. **最小必要修改（Minimal Diff）**：
   - 只修改與需求直接相關的程式碼區段，禁止順手重排縮排、重命名既有變數或重構無關邏輯。
   - 回覆時僅提供變更摘要與 `git diff` 範圍，嚴禁貼出未修改的完整程式碼。
3. **視覺與架構紅線**：
   - 維持單檔免建置架構、Apple 克制視覺（Teal `#0f766e`＋中性灰、`tabular-nums`、零 `backdrop-filter`）。
   - 禁止加入手機震動（`navigator.vibrate`）功能。

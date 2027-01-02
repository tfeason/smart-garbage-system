# 問題排查與修正紀錄（smart-garbage-system）

## 2027-01-02｜iPad Safari 頂部標題捲動卡頓、跳動與不跟手（v19.4 – v19.10）

### 現象
- 在 iPad Safari 往下／往上捲動首頁（「班次搜尋」）時，左上角大標題與頂欄小標題在臨界區間反覆跳動、大標題被捲動區頂緣裁切。
- 手指貼在螢幕上來回拖動時容易卡頓或不跟手。

### 根本原因
1. **二元門檻切換＋CSS `transition` 與捲動事件互扯**
   - `syncHeaderOnScroll()` 原先以單一門檻（`scrollTop >= 30`）切換 `.topbar.scrolled`，並搭配 `.large-header`、`.topbar`、`.topbar-title` 的 CSS `transition`。在臨界點或 iPad 頂部橡皮筋回彈時，會反覆觸發開關動畫。
   - 曾改為雙門檻遲滯（`>= 50px` 收合、`<= 15px` 展開），雖消除跳動，卻在 `16–49px` 形成 35px 死區，造成手指拖動時標題不跟手。
2. **大標題淡出區間過長導致被頂緣裁切**
   - 大標題原本在 `0–46px` 淡出；捲到 `15–40px` 時大標題上半部已撞到 `.content`（`overflow-y: auto`）頂緣而被裁切，卻仍未完全透明。
3. **捲動中途開關 `backdrop-filter`**
   - `.topbar.scrolled` 切換瞬間會啟停 `backdrop-filter: saturate(180%) blur(20px)`，在 iPad Safari 捲動中途容易引起合成層頓挫。

### 排查過程中的反例（日後避免重犯）
- **勿用 JS 自動回彈接管捲動**（v19.4 `scheduleHeaderSnap`）：會與 iOS／iPadOS 原生慣性捲動打架，導致往上滑卡一半。
- **勿在問題未定位前層層疊加捲動補丁**（如延遲 DOM 重建、頻繁改動 `initPageSwipe` 監聽模式）：容易讓問題更複雜且偏離真因。
- **僅靠單一門檻或寬死區雙門檻無法兼顧「不跳動」與「1:1 跟手」**。

### 最終解法（v19.10｜`test-update: ca80168` / `main: fd81b80`）
1. **連續 1:1 捲動驅動（`syncHeaderOnScroll`）**
   - 取消二元切換門檻與 CSS `transition`，改由 `scrollTop` 逐幀輸出連續進度：
     - 大標題 `#homeLargeHeader`：於 `0–32px` 內 1:1 淡出並微上移 `-4px`（撞到頂緣前即完全淡出）。
     - 頂欄底色與小標題：透過 CSS 變數 `--tb-p` 於 `16–42px` 內 1:1 平滑浮現（`opacity: var(--tb-p)`、`translateY(calc((1 - var(--tb-p)) * 4px))`）。
   - `detail` 與 `map` 分頁固定 `--tb-p: 1`。
2. **獨立 GPU 合成層與移除頂欄 `backdrop-filter`**
   - 頂欄背景、底線與深淺色高光緣改放於 `.topbar::before`，僅以 `opacity: var(--tb-p)` 控制顯隱，避免捲動時觸發重排或動態開關毛玻璃。
   - 將 `.topbar.scrolled` 移出 `backdrop-filter: blur(20px)` 群組，改以 `rgba(..., 0.96)` 近不透明純色底板呈現。

### 驗收結果
- iPad 實機上下慢滑、快速滑動與臨界點來回拖動皆 1:1 跟手，無跳動、無裁切、無卡頓。

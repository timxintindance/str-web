# PROGRESS.md · 專案架構與工作進度日誌

本檔案記錄本專案的系統現有架構、核心檔案清單，以及各 Agent 的接力開發日誌。每次工作完成後，請將新日誌新增於最上方。

---

## 系統現有架構與核心檔案盤點

本專案為 **THE STR SPA 男士專屬線上預約官方網站**，採靜態無後端架構（GitHub Pages 託管，自訂網域 `str.ohbaspa.com.tw`），與 LINE 官方帳號無縫串接。

### 核心檔案與目錄：
* `index.html`：預約官網核心前端頁面。
  * 包含全站 RWD 排版、Hero 視覺、品牌理念、服務項目與師傅形象牆（含全螢幕 Lightbox）。
  * 師傅動態清單展示、分區切換（台北/桃園/台中/高雄）、即時時段選擇與防呆計算（全區改為外出到府服務，已移除工作室區段與選項）。
  * 7 行標準 LINE 預約代碼自動組裝與一鍵跳轉官方 LINE。
* `data/masters_profile.json`：全體按摩師傅資料庫。
  * 記錄師傅 ID、姓名、服務分區（`regions`）、身高、體重、年齡、專長、個人簡介、評分、標籤與相片路徑。
  * 目前前台正式上架 **33 位師傅**（台北 19 位、桃園 3 位、台中 8 位、高雄 3 位）。
* `static/masters/`：師傅個人寫真照目錄。
  * `taipei/`：台北師傅照片（共 19 位，含 UN、Wayne、KD、KE、Kenneth、RL、Tree 等）。
  * `taoyuan/`：桃園師傅照片（AE、PA、RN 共 3 位）。
  * `taichung/`：台中師傅照片（A、ACE、AK、J、L、N、LC、Sun 共 8 位）。
  * `kaohsiung/`：高雄師傅照片（Cheng、Q、Z 共 3 位）。
* `static/environment/`：西門旗艦會館環境實景寫真（`env1.jpg` ~ `env4.jpg`）。
* `CNAME`：網域綁定設定檔（指向 `str.ohbaspa.com.tw`）。
* `robots.txt` & `sitemap.xml`：搜尋引擎最佳化（SEO）與爬蟲指引。
* `AGENTS.md`：多 Agent 跨環境協作開發規範守則。
* `PROGRESS.md`：本進度與架構交接日誌。

---

## 工作進度日誌（最新進度置頂）

### [2027-01-01 18:12] · 下架桃園師傅 CR 與台北師傅 T（前台共 33 位）
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 自 `data/masters_profile.json` 移除桃園師傅 `CR`（`ty_cr`）與台北師傅 `T`（`tp_t`）。
  2. 刪除師傅相片 `static/masters/taoyuan/CR.JPG` 與 `static/masters/taipei/T.jpeg`。
  3. 驗證 JSON 格式與全站相片路徑無誤，前台總人數更新為 33 位（台北 19、桃園 3、台中 8、高雄 3）。
* **異動檔案**：
  - `data/masters_profile.json` (修改)
  - `static/masters/taoyuan/CR.JPG` (刪除)
  - `static/masters/taipei/T.jpeg` (刪除)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 桃園師傅 `CR` 與台北師傅 `T` 已自前台下架並刪除對應照片。
  - **既有待辦事項**：
    - 未來待使用者更新 `I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客` 後，再通知同步多圖至 `photos` 陣列。
    - 師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-30 16:19] · 上架台北新師傅 RL（前台共 35 位）
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 匯入台北新師傅 `RL` 形象照至 `static/masters/taipei/RL.jpg`。
  2. 依「地區優先、受歡迎程度 + A–Z」排序於 `data/masters_profile.json` 新增 `tp_rl`（`RL`，台北，185cm / 87kg / 35歲）。
  3. 驗證 JSON 格式與全站相片路徑無誤，前台總人數更新為 35 位（台北 20、桃園 4、台中 8、高雄 3）。
* **異動檔案**：
  - `static/masters/taipei/RL.jpg` (新增)
  - `data/masters_profile.json` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 台北師傅 `RL` 已上架前台。
  - **既有待辦事項**：
    - 未來待使用者更新 `I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客` 後，再通知同步多圖至 `photos` 陣列。
    - 師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-30 15:47] · 移除網站「工作室」區段與相關選項（全面改為外出到府服務）
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 自 `index.html` 移除「工作室環境圖」整個區塊（`#environment-section`）與預約表單中的「台北西門工作室（+$400）」地點選項，僅保留外出服務（住家 / 飯店）。
  2. 同步更新 `index.html` 頂部跑馬燈公告、頁尾服務區域文案，以及 `<title>`、`<meta name="description">` 與 JSON-LD 結構化資料，全面移除「工作室」字樣，並更新腳本快取版本為 `customer.js?v=20261230_01`。
  3. 清理 `static/js/customer.js` 中的 `studioFee` 與西門工作室切換邏輯，維持標準 7 行 LINE 預約格式輸出。
* **異動檔案**：
  - `index.html` (修改)
  - `static/js/customer.js` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 網站已移除所有工作室區段與選項，全面改為外出到府服務。
  - **既有待辦事項**：
    - 未來待使用者更新 `I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客` 後，再通知同步多圖至 `photos` 陣列。
    - 師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-22 02:53] · 上架台中新師傅 Sun（前台共 34 位）
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 匯入台中新師傅 `Sun` 形象照至 `static/masters/taichung/Sun.jpg`。
  2. 依「地區優先、受歡迎程度 + A–Z」排序於 `data/masters_profile.json` 新增 `tc_sun`（`Sun`，台中，180cm / 60kg / 28歲）。
  3. 驗證 JSON 格式與全站相片路徑無誤，前台總人數更新為 34 位（台北 19、桃園 4、台中 8、高雄 3）。
* **異動檔案**：
  - `static/masters/taichung/Sun.jpg` (新增)
  - `data/masters_profile.json` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 台中師傅 `Sun` 已上架前台。
  - **既有待辦事項**：
    - 未來待使用者更新 `I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客` 後，再通知同步多圖至 `photos` 陣列。
    - 師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-20 21:10] · 移除台中師傅 VT（前台共 33 位）
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 自 `data/masters_profile.json` 移除台中師傅 `VT`（`tc_vt`）。
  2. 刪除師傅相片 `static/masters/taichung/VT.JPG`。
  3. 驗證 JSON 格式與全站相片路徑無誤，前台總人數更新為 33 位（台北 19、桃園 4、台中 7、高雄 3）。
* **異動檔案**：
  - `data/masters_profile.json` (修改)
  - `static/masters/taichung/VT.JPG` (刪除)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 台中師傅 `VT` 已自前台移除並刪除對應照片。
  - **既有待辦事項**：
    - 未來待使用者更新 `I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客` 後，再通知同步多圖至 `photos` 陣列。
    - 師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-19 16:35] · 下架台北師傅 Nick（前台共 34 位）
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 自 `data/masters_profile.json` 移除台北師傅 `Nick`（`tp_nick`）。
  2. 刪除師傅相片 `static/masters/taipei/Nick.jpeg`。
  3. 驗證 JSON 格式與全站相片路徑無誤，前台總人數更新為 34 位（台北 19、桃園 4、台中 8、高雄 3）。
* **異動檔案**：
  - `data/masters_profile.json` (修改)
  - `static/masters/taipei/Nick.jpeg` (刪除)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 台北師傅 `Nick` 已自前台下架並移除對應照片。
  - **既有待辦事項**：
    - 未來待使用者更新 `I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客` 後，再通知同步多圖至 `photos` 陣列。
    - 師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-10 11:50] · 師傅卡片保留首圖形象照 + 升級燈箱（Lightbox）支援左右滑動切換多張照片
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 師傅牆卡片統一固定顯示 `photos[0]` 作為首圖形象照；若該師傅有多張照片（`photos.length > 1`），卡片右上角顯示多圖張數徽章，點擊首圖即進入全螢幕燈箱。
  2. 升級 `index.html` 與 `static/js/customer.js` 的 `#lightbox-modal`：改為橫向可滑動輪播軌道（`.snap-carousel`），支援手機觸控左右滑動、桌機滑鼠拖曳滑動、左右切換箭頭按鈕、底部可點擊圓點指示器、頁數計數器（`1 / N`）與鍵盤 `ArrowLeft` / `ArrowRight` / `Escape` 操作（工作室環境圖與多圖師傅皆適用）。
  3. 同步於 `static/css/style.css` 隱藏 `.snap-carousel` 跨瀏覽器捲軸，並於 `index.html` 更新快取版本 `style.css?v=20261210_01` 與 `customer.js?v=20261210_01`。
  4. **雲端圖片現況與後續來源確認**：已確認正確的男客雲端挑選目錄為 **`I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客`**；目前該目錄內全數 35 位師傅各為 **1 張**照片。多張照片燈箱滑動功能已就緒，**絕不動用「女客」照片**，未來使用者更新 **`I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客`** 後，再依該目錄同步補入 `data/masters_profile.json` 的 `photos` 陣列即可生效。
* **異動檔案**：
  - `index.html` (升級 `#lightbox-modal` 結構與快取版本號)
  - `static/js/customer.js` (卡片首圖渲染 + 燈箱左右滑動/拖曳/按鍵/計數器邏輯)
  - `static/css/style.css` (隱藏 `.snap-carousel` 跨瀏覽器捲軸)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 首圖保留形象照與點入燈箱左右滑動多圖功能已上線，且不觸碰女客圖庫；未來待使用者更新 `I:\我的雲端硬碟\師傅圖片名單 網站用已挑選\男客` 後，再通知同步多圖至 `photos` 陣列。
  - **既有待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-10 10:08] · 上架兩位台北新師傅 Kenneth 與 Tree（共 35 位）
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 匯入兩位新師傅形象照至 `static/masters/taipei/Kenneth.png` 與 `static/masters/taipei/Tree.png`。
  2. 依現有格式與「地區優先、受歡迎程度 + A–Z」排序於 `data/masters_profile.json` 新增 `tp_kenneth`（`Kenneth`，台北，173cm / 62kg / 24歲）與 `tp_tree`（`Tree`，台北，175cm / 70kg / 30歲），前台總人數更新為 35 位（台北 20、桃園 4、台中 8、高雄 3）。
* **異動檔案**：
  - `static/masters/taipei/Kenneth.png` (新增)
  - `static/masters/taipei/Tree.png` (新增)
  - `data/masters_profile.json` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - `Kenneth` 與 `Tree` 已上架並維持其他頁面與版面不變。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-09 23:18] · 官網師傅名單改為「地區優先、受歡迎程度排序」
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 調整 `data/masters_profile.json` 排序：維持地區優先（`台北` → `桃園` → `台中` → `高雄`），同地區內改依受歡迎程度由高至低排列（男客上榜：`UN` 18.5、`KN` 6、`KI` 5、`ACE` 4、`Allen` 3.5、`LT` 3、`Wilson` 3、`LC` 2、`RA` 2、`LN` 2；其餘依英文字母 A–Z 排序）。註：`Scott` (2) 目前未在男客官網名冊內，維持不上架。
  2. 於 `static/js/customer.js` 加入 `sortMastersByRegionAndPopularity`，並於 `index.html` 更新腳本版本為 `customer.js?v=20261209_01`。
* **異動檔案**：
  - `data/masters_profile.json` (重新排序)
  - `static/js/customer.js` (修改)
  - `index.html` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 男客官網已完成「地區優先 + 受歡迎程度」排序。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-04 20:07] · 更換台北師傅「P」照片並補上年齡 28 歲
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 依使用者提供之新照片，替換台北師傅「P」之寫真檔案 `static/masters/taipei/P.jpg`（圖片標示 `178/70/28`）。
  2. 同步於 `data/masters_profile.json` 補上 `tp_p` 的 `"age": 28` 欄位。
* **異動檔案**：
  - `static/masters/taipei/P.jpg` (替換)
  - `data/masters_profile.json` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 台北師傅「P」照片與資料已更新並上線。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-04 09:54] · 依雲端資料夾結構拆分「台北」與「桃園」分區
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 依雲端 `台北師傅` 與 `桃園師傅` 分類，將官網地區切換頁籤由原本合併的「台北/桃園」拆分為獨立的「台北」與「桃園」按鈕（`index.html`），並同步更新頁尾服務區域文字。
  2. 將桃園 4 位師傅（`AE`、`CR`、`PA`、`RN`）相片由 `static/masters/taipei/` 移至 `static/masters/taoyuan/`。
  3. 更新 `data/masters_profile.json`：18 位台北師傅改為 `region: "台北"`、`regions: ["台北"]`；4 位桃園師傅改為 `id: "ty_..."`、`region: "桃園"`、`regions: ["桃園"]` 並指向 `static/masters/taoyuan/` 路徑。
* **異動檔案**：
  - `index.html` (修改)
  - `data/masters_profile.json` (修改)
  - `static/masters/taoyuan/AE.jpg`, `CR.JPG`, `PA.jpeg`, `RN.jpg` (由 `taipei/` 搬移)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 官網分區與名單已完全比照雲端四區分類（台北 18、桃園 4、台中 8、高雄 3，共 33 位）。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-04 09:53] · 官網右上角新增「LINE諮詢」按鈕
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 於 `index.html` 頂部導航列右上角按鈕區（`線上預約` 旁）新增 `LINE諮詢` 按鈕，採 LINE 官方品牌綠（`#06C755`）設計與 RWD 不換行排版，點擊後另開視窗連結至官方 LINE 帳號 `https://line.me/R/ti/p/%40960wphcq`（`@960wphcq`）。
* **異動檔案**：
  - `index.html` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 官網右上角 `LINE諮詢` 按鈕已上線。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-04 09:51] · 完全依男客雲端名單同步：移除 NC / LG，補上架桃園師傅 RN
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 依 `I:\我的雲端硬碟\客戶端\男客` 與 `I:\我的雲端硬碟\後台端\男客` 最新同步結果，移除未在雲端名單中的師傅：刪除台北 `NC`（`tp_nc`、`static/masters/taipei/NC.jpg`）與台中 `LG`（`tc_lg`、`static/masters/taichung/LG.jpg`）。
  2. 補上架桃園師傅「RN」：從 `I:\我的雲端硬碟\客戶端\男客\桃園師傅\RN_182_80_32.jpg` 匯入相片至 `static/masters/taipei/RN.jpg`，並於 `data/masters_profile.json` 新增 `tp_rn`（身高 182cm / 體重 80kg / 年齡 32 歲 / 台北/桃園專區 / 評分 9.9）。
  3. 前台總師傅數更新為 33 位（台北/桃園 22 位、台中 8 位、高雄 3 位），與雲端完全一致。
* **異動檔案**：
  - `static/masters/taipei/NC.jpg` (刪除)
  - `static/masters/taichung/LG.jpg` (刪除)
  - `static/masters/taipei/RN.jpg` (新增)
  - `data/masters_profile.json` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 官網師傅名單與相片已與雲端完全同步（共 33 位師傅）。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-12-04 09:18] · 核對男客雲端名單，保留 NC / LG 並補上架台中師傅 LC
* **執行 Agent**：T3 Code / Antigravity
* **本次改動內容**：
  1. 比對 `I:\我的雲端硬碟\客戶端\男客`、`I:\我的雲端硬碟\後台端\男客` 與官網名單，並依使用者確認結果保留台北 `NC`、台中 `LG`。
  2. 補上架台中師傅「LC」：從 `I:\我的雲端硬碟\客戶端\男客\台中師傅\LC_169_65_21.jpg` 匯入相片至 `static/masters/taichung/LC.jpg`。
  3. 更新 `data/masters_profile.json`：新增 `tc_lc`（身高 169cm / 體重 65kg / 年齡 21 歲 / 台中專區 / 評分 9.9），前台總師傅數更新為 34 位（台北 22 位、台中 9 位、高雄 3 位）。
* **異動檔案**：
  - `static/masters/taichung/LC.jpg` (新增)
  - `data/masters_profile.json` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 官網與雲端確認名單已同步完成（共 34 位師傅）。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-11-18 11:05] · 調整官網營業時間為 09:00 - 02:00
* **執行 Agent**：Antigravity（電腦端）
* **本次改動內容**：
  1. 官網頁尾調整：將頁尾版權列之營業時間調整為「09:00 - 02:00」。
  2. SEO 與結構化資料同步：更新 `index.html` 之 JSON-LD 開放時間 `opens: "09:00"` / `closes: "02:00"`，並同步描述欄位為「客服 09:00–02:00 在線」。
* **異動檔案**：
  - `index.html` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 官網營業時間已更新並生效。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-11-13 12:25] · 上架新師傅 KE（台北/桃園）
* **執行 Agent**：Antigravity（電腦端）
* **本次改動內容**：
  1. 取得並匯入雲端相片：從 `I:\我的雲端硬碟\後台端\男客\台北師傅\KE\KE_177_70_28.jpg` 同步至 `static/masters/taipei/KE.jpg`。
  2. 新增師傅資料：於 `data/masters_profile.json` 新增師傅「KE」（身高 177cm / 體重 70kg / 年齡 28 歲 / 台北桃園專區 / 評分 9.9）。
  3. 前台師傅總數更新為 33 位（台北 22 位、台中 8 位、高雄 3 位）。
* **異動檔案**：
  - `static/masters/taipei/KE.jpg` (新增)
  - `data/masters_profile.json` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 師傅「KE」已成功上架前台。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-11-13 11:45] · 上架新師傅 NC（台北/桃園）
* **執行 Agent**：Antigravity（電腦端）
* **本次改動內容**：
  1. 取得並匯入雲端相片：從 `I:\我的雲端硬碟\後台端\男客\台北師傅\NC\NC_172_67_19.jpg` 同步至 `static/masters/taipei/NC.jpg`。
  2. 新增師傅資料：於 `data/masters_profile.json` 新增師傅「NC」（身高 172cm / 體重 67kg / 年齡 19 歲 / 台北桃園專區 / 評分 9.9）。
  3. 前台師傅總數更新為 32 位（台北 21 位、台中 8 位、高雄 3 位）。
* **異動檔案**：
  - `static/masters/taipei/NC.jpg` (新增)
  - `data/masters_profile.json` (修改)
  - `PROGRESS.md` (更新)
* **當前狀態與下一步待辦（Next Steps）**：
  - 師傅「NC」已成功上架前台。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

### [2026-11-13] · 建立協作機制完成，專案待命開發中
* **執行 Agent**：Antigravity（電腦端）
* **本次改動內容**：
  1. 建立 `AGENTS.md`：確立多 Agent（Antigravity、T3 Code、Cursor）開工前檢查（`git pull` / `git status`）、收工前記錄（更新 `PROGRESS.md`）及防呆衝突處理規範。
  2. 建立 `PROGRESS.md`：完成本專案架構與核心檔案清單盤點，初始化工作進度追蹤機制。
  3. 同步遠端狀態，確認本機工作區與 GitHub `origin/main` 保持最新。
* **異動檔案**：
  - `AGENTS.md` (新增)
  - `PROGRESS.md` (新增)
* **當前狀態與下一步待辦（Next Steps）**：
  - 專案處於待命開發狀態。
  - **待辦事項**：師傅「FR (Frank / FR)」在內部排班系統已將分區改為「高雄」，目前因尚未取得相片未在前台公開；待使用者提供照片與相關體態數據後，即可在 `data/masters_profile.json` 與前台新增上架至高雄專區。

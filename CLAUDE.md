# Aira 艾拉｜喵選拾光 網站交接說明

這份說明給之後在這個程式庫工作的 Claude 看。使用者是網站主人 Meng（品牌 Aira 艾拉，IG @meng.cat_47777），不是工程師：回覆用繁體中文、口語、說清楚改了什麼，不要講技術細節，除非她問。

## 這個網站是什麼

能量手串與單顆水晶的商品介紹頁，用 GitHub Pages 對外公開：
https://meng-cat7777.github.io/-/

整個網站只有一個檔案 `index.html`：樣式、程式和商品資料都在裡面，不需要建置工具。推到 `main` 分支後，GitHub Pages 會在 1 到 2 分鐘內自動上線（偶爾要等快取最多約 10 分鐘）。

## 整體架構（三個地方）

1. **後台（在 Claude 上，私人頁面）**：Meng 在這裡編輯手串、單顆水晶、價格、照片和自行設計設定，資料存在後台頁面自己的資料庫。後台網址不寫在這裡，因為這個程式庫是公開的；需要時請 Meng 提供，或用 Artifact 工具的 list 找標題為「喵選拾光 後台」的頁面。
2. **Claude 上的商品頁（公開）**：https://claude.ai/artifact/WafdaxT1gNrdjeHq1pbyQv 。後台儲存後，Claude 的排程工作「喵選拾光 後台同步到商品頁」會自動把最新內容寫進這一頁。
3. **這個 GitHub 網站**：和 Claude 商品頁長得一樣，但**不會自動同步**（排程工作沒有 GitHub 權限）。內容更新要照下面「從後台更新網站內容」手動做。

正式對外分享的網址是 GitHub 網站。外觀修改只需要改這裡；不需要同步改 Claude 商品頁，除非 Meng 要求。

## 最重要的規則

- **不要手改商品資料。** `index.html` 裡 `<!--SHOP-DATA-START-->` 到 `<!--SHOP-DATA-END-->` 之間的 JSON 是從後台產生的，手改會在下次更新時被蓋掉。內容（手串、水晶說明、價格、照片）一律請 Meng 到後台改。
- 改外觀時保留資料區塊和兩個標記註解，不要刪掉或移動到 `<script>` 之後。
- 改完先在瀏覽器實際看過手機寬度（約 390px）和電腦寬度，再推上去。
- 推上 `main` 後，用 WebFetch 讀 `https://meng-cat7777.github.io/-/index.html` 確認新內容上線（加不同的網址結尾可避開快取）。

## 從後台更新網站內容

當 Meng 說「從後台更新網站內容」或「後台改好了，更新網站」：

1. 向 Meng 要後台網址（或用 Artifact list 找「喵選拾光 後台」）。
2. 用 ArtifactData 的 `list` 讀後台的四個集合 `bracelets`、`stones`、`herbals`、`settings`（query.limit 1000，out_dir 指到暫存資料夾，例如 `WORK/src`）。
3. 照片：後台 `bracelets`、`stones`、`herbals` 資料裡每個非空的 `image` 是一個照片編號。若 `img/` 資料夾裡還沒有 `img/<編號>.*`，用 Artifact 的 `read`（url 為後台，path 為照片編號，out_dir 為 `img`）下載進來。
4. 列出目前的照片檔：`ls img 2>/dev/null | sed 's#^#img/#' > WORK/published.txt`
5. 產生網站：`python3 tools/build_shop.py WORK/src WORK/published.txt index.html index.html`
   它會更新資料區塊，並列出還缺的照片（`missing_photos`）；有缺就回到第 3 步。
6. 看過網頁沒問題後 commit 並推到 `main`。

如果這個對話沒有 ArtifactData／Artifact 工具，讀不到後台，就直接告訴 Meng，請她回到建立網站的那段 Claude 對話更新。

## 從服務頁後台更新

服務項目頁的價格和文字由 Meng 在 Claude 上的私人頁面「Aira 服務項目 後台」編輯（資料存在該頁資料庫 `content` 集合的 `main` 文件）。`services/index.html` 裡 `<!--SERVICES-DATA-START-->` 到 `<!--SERVICES-DATA-END-->` 之間的 JSON 是從後台產生的，不要手改；頁面程式會依這份資料畫出所有內容。

當 Meng 說「服務頁後台改好了，更新網站」：

1. 用 Artifact list 找標題為「Aira 服務項目 後台」的頁面（網址不寫在這裡，因為程式庫是公開的）。
2. 用 ArtifactData 的 `list` 讀 `content` 集合（out_dir 指到暫存資料夾，例如 `WORK/svc`）。
3. `python3 tools/build_services.py WORK/svc services/index.html`
4. 在手機和電腦寬度看過後 commit 推到 `main`。
5. Claude 上也有一份服務項目頁（標題「Aira 艾拉 服務項目」）：用 list_artifacts 找到後，用 publish_files 把 `services/index.html` 整份發布成它的 `index.html`（patch 模式，圖片 `cover-aira-wide2.jpg`、`cover-aira-mobile.jpg` 已在該頁會保留）。若只有舊的 Artifact 工具，則去掉 `<html>`、`<head>`、`<body>` 外殼（從 `<title>` 開始，去掉 description 與 og 的 meta）再發布。

資料格式：`groups`（價目分類，每項 `name`、`note`、`price`，價格為 null 顯示「價格洽詢」，`plan` 連到靈擺方案）、`plans`（靈擺方案 `id`、`title`、`hook`、`paras`、`lead`、`items`、`close`、`show`）、`guide`（選擇引導）、`numerology`、`tarotRules`、`numRules`、`priceTip`、`disclaimer`、`line`（官方 LINE ID）、`bookMsg`（預約按鈕預填文字，`{方案}` 換成方案名稱）、`contactMsg`（聯絡我們預填文字，空字串表示只開啟對話）。按鈕用 `https://line.me/R/oaMessage/<LINE ID>/?<文字>` 開啟官方帳號聊天並預填文字。

## 設計與文字慣例

- 服務項目頁是玻璃質感：半透明卡片（`--glass` 等變數）疊在模糊、淡化的背景圖上；手機版行距較寬。每個方案的開場句（`.hook`）在畫面上最多兩行，`fitHooks()` 會在放不下時自動縮小字級，切換分頁和改變視窗大小時都會重算。
- 風格：霧粉色價目表風，襯線字 Noto Serif TC，雙線外框，金色細線，深梅色主按鈕。
- 系列套色：A 玫瑰紅、B 霧藍、C 薰衣草紫；單顆水晶依脈輪套色（`ACC` 物件）。
- 手機（600px 以下）：**每一排按鈕都不能超過一行**，放不下就改成左右滑動或縮短文字；手串卡片一排兩張；詳細說明全螢幕開啟。
- 「你現在處在什麼頻率？」測驗框和下方「A 系列」標題條的外框要等寬。
- 頁首左邊「Aira 艾拉」、右邊「@meng.cat_47777」；頁尾置中「Aira 艾拉｜自我探索 x 能量調頻」。
- 頻率測驗連結：https://script.google.com/macros/s/AKfycbyFHSzOXvf2lEkSgn1k6FW2gGfrAxdp4OIkBAjdzeij4qiEoF3eGuqn_CkdeRHK8r_K9g/exec
- 文案語氣溫柔療癒，不說教、不太商業化；避免使用破折號（—）。
- 「自行設計」按鈕由後台設定開關（`settings.enabled`），單顆價格也在後台填。
- 「單顆水晶」「花草能量商品」按鈕也由後台「顯示與價格」分頁開關（`settings.showStones`、`settings.showHerbals`，沒填視為顯示）。單顆水晶關閉時，手串詳細裡的水晶不會再連到水晶介紹。
- 「花草能量商品」：6 款配方（`herbals` 集合），每款可提供淨化鹽、能量蠟燭、花草能量噴霧三種形式（`forms`），各自有規格與售價；售價為 0 時前台顯示「價格請洽詢」。三種形式各有配色（`ACC` 物件），沒有照片時顯示對應形式的圖示。

## 購物車與下單

- 前台每個商品的詳細說明裡有「加入購物車」（手串、單顆水晶依尺寸、花草商品依形式），自行設計的試算也能整串加入。右下角的「購物車」按鈕在有商品時才出現；購物車存在顧客自己的瀏覽器（localStorage）。
- 結帳只提供超商取貨；付款方式為銀行轉帳或 7-11 賣貨便。價格為 0 或沒填的商品顯示「價格待確認」，合計會標「起」。
- 設定都在後台「顯示與價格」分頁的「購物車與下單設定」，存在 `settings/design` 文件的 `shop` 欄位：`enabled`、`fee`（運費，null 表示確認後告知）、`freeOver`、`bankName`、`bankAccount`、`bankHolder`、`ig`、`line`、`orderUrl`、`doneNote`。後台儲存其他設定時要保留 `shop`（用 `{...S.cfg, ...}`）。
- 訂單去向：有 `orderUrl`（Google Apps Script 網頁應用程式）時，訂單以 text/plain POST（no-cors）送出，記到 Meng 的 Google 試算表「訂單」工作表並寄信通知；同時顧客可以一鍵複製訂單並開啟 LINE／IG 傳給 Meng。沒有 `orderUrl` 或送出失敗時，畫面會請顧客把訂單傳到 LINE／IG。
- Apps Script 程式在 `tools/order-script.gs`。部署方式：試算表 > 擴充功能 > Apps Script，貼上後部署成網頁應用程式（執行身分：我，存取：所有人），網址貼回後台。
- 詳細說明視窗的標題（`.d-body h2`）固定一行，`fitTitle()` 會自動縮小字距與字級。

## 檔案

- `index.html`：網站本體（手串與水晶商品頁）。
- `services/`：服務項目頁（牌卡占卜、靈數命盤、脈輪檢測、靈擺調頻價目與預約須知），網址 https://meng-cat7777.github.io/-/services/ 。打開直接是牌卡占卜方案（沒有總價目表），分頁有牌卡占卜方案、靈擺調頻方案、靈數解盤方案、占卜預約須知、靈數解盤須知。每個方案都是一張卡片，下方有預約按鈕（連到官方 LINE）。價格都來自資料裡的 `groups`：標題含「牌卡」的分類畫在牌卡占卜方案頁；靈擺方案顯示 `plan` 連到它的項目價格；靈數方案顯示同名項目的價格。其他分類（目前是脈輪檢測）不會出現在網站上，`priceTip` 也已不顯示。可用網址結尾直接開某一頁，例如 `#tarot`、`#pendulum`、`#numerology`、`#pl-love`（姻緣與正緣）。**內容由「服務項目 後台」管理**，見下方「從服務頁後台更新」；版面和樣式可以直接改 `services/index.html`，但不要手改資料區塊。
- `tools/build_services.py`：把服務項目後台的資料寫進 `services/index.html`。
- `tools/build_shop.py`：把後台資料寫進 `index.html` 的工具。
- `tools/order-script.gs`：接收訂單的 Google Apps Script 程式（貼到 Meng 的 Google 試算表用）。
- `img/`：商品照片（還沒有照片時這個資料夾不存在）。
- `.nojekyll`：讓 GitHub Pages 直接提供檔案。

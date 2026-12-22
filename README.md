# LiteChat v1.7.2 — 輕量通訊軟件

LiteChat 是一個為 InfinityFree 免費主機設計的輕量化即時通訊網站，功能類似 WhatsApp / Telegram 的核心體驗：註冊登入、用隨機數字 ID 加好友、一對一聊天、圖片訊息（可附文字說明、PNG 保留透明度）、訊息收回、平台公告與管理員後台。登入可保持 30 天。

## 技術概覽

- 後端：PHP 8.2+、PDO MySQL（InnoDB、utf8mb4），無框架、無 Composer 相依。
- 前端：Bootstrap 5.3 + Bootstrap Icons（CDN），自訂 CSS/JS，手機優先響應式介面。
- 即時更新：AJAX 輪詢（約每 3.5 秒）單一同步端點 `api/sync.php`，分頁隱藏時暫停。
- 圖片儲存：不寫入磁碟。瀏覽器端先壓縮，再以 BLOB 存入 MySQL，每次發送分配新圖片 ID，同 hash 共用同一份儲存（`image_blobs`，唔同圖 ID 指向同一 hash，減 DB 容量），經 `image.php` 以 ETag 快取傳送。一般檔案上載不支援（只支援圖片）；PNG 圖片保留 PNG 格式與透明度。

詳細設計見 [docs/TECHNICAL_ARCHITECTURE.md](docs/TECHNICAL_ARCHITECTURE.md)。

## 部署步驟（InfinityFree）

1. 在 InfinityFree 控制面板（Control Panel）建立一個 MySQL 資料庫，記下 DB Host、DB Name、DB User、DB Password。
2. 把 `litechat.zip` 上載到 `htdocs`，在檔案管理員解壓（或先在本機解壓再上載所有檔案），確保 `index.php` 位於 `htdocs` 根目錄。
3. 用瀏覽器開啟你的網站，系統會自動轉到 `install.php`。填入資料庫資料、網站名稱與管理員帳號密碼，提交安裝。
4. 安裝成功後，**立即刪除伺服器上的 `install.php`**。
5. 用管理員帳號登入，檢查 `admin.php` 後台；再註冊一般用戶測試聊天。

## 功能清單

- 註冊（帳號、密碼、用戶名）與登入（保持登入 30 天、登入失敗限流、停用帳號拒絕登入）；登入成功經中轉頁前往聊天頁
- 用隨機 8 位數字公開 ID 搜尋並加好友（邀請、接受/拒絕、移除、封鎖/解除封鎖）；介面各處顯示公開 ID
- 一對一文字與圖片訊息（圖片可附文字說明、PNG 保留透明度；一次最多發 10 張圖、可拖放加入與改變次序，說明套用到最後一張，v1.7）、已讀雙勾、線上狀態、輸入中指示、歷史訊息載入
- 訊息收回：傳送後 5 分鐘內可收回，收回後文字以灰色刪除線顯示並標示「已收回」；圖片灰階模糊顯示
- 個人資料：更改用戶名、上載頭像（自動裁切壓縮）、更改密碼、複製我的 ID
- 平台公告：置頂、未讀徽章、已讀標記；每頁 10 則分頁、超過 5 行自動折疊；公告只在公告中心顯示，不進入私人對話
- 管理員：統計、用戶搜尋/停用/啟用/刪除/重設密碼（管理員帳號隱藏停用與刪除選項，v1.7）、公告增刪改、訊息審核與圖片審核（每頁 100 個、最新在前；快速篩選指定傳送者/接收者、用訊息/圖片 ID 查找，v1.7）、後台分頁清單可選第幾頁（頁碼清單＋手動填，v1.7）、系統設定（開放註冊、圖片上限、收回時限）
- 管理員帳號在介面上有「管理員」徽章與一般用戶區分；AI 身份組帳號有藍色「AI」徽章（v1.3）
- 推薦用戶：管理員設定推薦名單，用戶在加好友視窗一鍵發出邀請（v1.6）；管理員可直接私訊任何用戶、不用先加好友（v1.6）
- 通用 API 用戶端：管理員在後台發行 Token（綁定帳號、scope、速率限制），供 AI bot 等外部程式經 `api/client.php` 收發訊息與圖片（v1.5，規格見 docs/LITECHAT_API.md）
- 圖片下載：檢視器可下載單張原圖；多圖貼文可逐張每秒一張下載，或 ZIP 一次過下載（v1.7）

## 目錄結構

```
index.php            登入/註冊頁
welcome.php          登入成功中轉頁
logout.php           登出頁（一次點擊穩定登出）
403.php              自訂友好 403 頁
main.php             主聊天介面
admin.php            管理員頁面
install.php          安裝程式（安裝後請刪除）
image.php            圖片 BLOB 傳送（ETag 快取、權限檢查）
api/                 JSON API（register/login/friends/messages/sync/admin 等）
assets/css/app.css   自訂樣式
assets/js/app.js     聊天前端邏輯
assets/js/auth.js    登入/註冊前端邏輯
assets/js/admin.js   管理員前端邏輯
includes/            bootstrap.php、config.sample.php（config.php 由安裝程式產生）
docs/                技術架構文件
```

## 安全要點

- 密碼以 `password_hash()` 雜湊儲存；所有 SQL 使用預備語句。
- Session Cookie：HttpOnly、SameSite=Lax，HTTPS 時加 Secure；登入後重新產生 Session ID。
- 所有 POST API 需要 CSRF Token（`X-CSRF-Token` 標頭）。
- 上載圖片以 finfo + getimagesize 雙重驗證真實格式與大小上限。
- `includes/` 與 `docs/` 由 `.htaccess` 禁止網頁存取。

## 備份

在 InfinityFree 的 phpMyAdmin 匯出整個資料庫 SQL 即可備份（含圖片 BLOB）。網站檔案另行下載 `htdocs` 內容保存。

## 授權

供個人學習與部署使用。

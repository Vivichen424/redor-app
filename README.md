# Re:DOR 部署說明（GitHub Pages + Firebase）

## 資料夾內容
- `index.html`：App 與電子鎖畫面（同一個檔案，網址後面加 `#lock` 就是電子鎖畫面）
- `assets/`：天氣影片
- `firebase-config.js`：**要填你自己的 Firebase 設定**
- `database.rules.json`：Realtime Database 規則

## 步驟一：建立 Firebase
1. 到 https://console.firebase.google.com ，新增專案（可關閉 Google Analytics）。
2. 左側「建構 → Realtime Database」→ 建立資料庫，地點選 `asia-southeast1`（新加坡），先選「鎖定模式」。
3. 進入「規則」分頁，把 `database.rules.json` 的內容貼上，按「發布」。
4. 專案設定（齒輪）→「一般」→ 最下面「新增應用程式」→ 選 Web（`</>`）→ 註冊，複製畫面上的 `firebaseConfig`。
5. 把值貼進 `firebase-config.js`（`apiKey`、`authDomain`、`databaseURL`、`projectId`、`appId`）。
   `databaseURL` 在 Realtime Database 頁面最上方可以看到。

## 步驟二：放上 GitHub Pages
1. 在 GitHub 新增一個 repository（Public）。
2. 把本資料夾裡的 `index.html`、`assets/`、`firebase-config.js` 上傳到 repository 根目錄。
3. Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main` / `(root)`，儲存。
4. 等 1～2 分鐘，網址會是 `https://你的帳號.github.io/repository名稱/`。

## 步驟三：連動
- 手機 App：`https://你的帳號.github.io/repository名稱/?room=自訂代碼`
- 電子鎖畫面（另一台裝置）：`https://你的帳號.github.io/repository名稱/?room=自訂代碼#lock`

兩邊的 `room` 代碼要一樣。連上後，電子鎖畫面左上或個人頁會顯示「已連線」。

## 注意
- 房間代碼等於密碼：知道代碼的人就能讀寫那個房間的資料，只適合展示用，請勿放真實個資。代碼請取長一點、不好猜（例如 `redor-x7k29`）。
- App 這端是「主控」：重新整理 App 時，會以該瀏覽器目前的資料覆蓋雲端；電子鎖畫面只負責顯示。

# 金融代辦同業互助協作平台（GitHub + Firebase 極速版）

`firebase-config.js` 已預先寫入 `moneybank-38691` 專案金鑰，可直接上傳上線。

## 上線 3 步驟

1. **上傳至 GitHub 倉庫**：將 `index.html`、`firebase-config.js`、`firestore.rules`、`README.md` 上傳到您的 GitHub 倉庫並按 **Commit changes**（確認倉庫 **Settings -> Pages** 已開啟）。
2. **發布 Firestore 安全規則**：到 Firebase Console（`moneybank-38691`）-> **Firestore Database -> 規則（Rules）**，將 `firestore.rules` 的內容完整貼上並按 **發布**。
3. **開通主揪（HOST）最高權限帳號**：
   - 開啟您的 GitHub Pages 網址，點「申請加入同業池」註冊您的主揪帳號（畫面會顯示您的 `User UID`）。
   - 到 Firebase Console -> **Firestore Database -> 資料 -> `users`** 集合，點選該 `UID` 文件：
     - 將 `role` 改為 `HOST`
     - 將 `status` 改為 `ACTIVE`
   - 重新整理網頁，即可看到頂部出現「**主揪管理後台（審核與規則）**」，之後新註冊的同業都可以直接在網頁後台一鍵開通或停權。

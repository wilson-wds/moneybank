# 金融代辦同業互助協作平台（GitHub + Firebase 月租營運版）

已內建 `moneybank-38691` 專案金鑰與 **月租制開通期間控管**。

## 更新上線 2 步驟

1. **覆蓋 GitHub 檔案**：將 `index.html`、`firebase-config.js`、`firestore.rules`、`README.md` 上傳至 `wilson-wds/moneybank` 倉庫覆蓋。
2. **更新 Firestore 安全規則**：到 Firebase Console（`moneybank-38691`）-> **Firestore Database -> 規則（Rules）**，貼上最新版 `firestore.rules` 並按 **發布**（加入 `request.time < userDoc().expiresAt` 伺服器時間驗證，到期會員無法繞過前端存取資料）。

## 月租開通操作說明

- 主揪帳號（`role == 'HOST'`）不受月租到期日限制，頂部顯示「最高管理權限（永久）」。
- 進入「**主揪管理後台（月租開通與規則）**」，點選同業右側的「**設定開通時間**」，即可自由設定起訖日期時間，或一鍵延長 `+7天`、`+30天（月租）`、`+90天（季租）`、`+365天（年租）`並記錄收款備註。

# 同業照會徵信與風控協作平台（GitHub + Firebase v8 行銷測試半隱藏版）

## v8 行銷測試版核心調整

1. **全庫預設半隱藏（包含提報／登錄業者）**：
   - 一般會員登入後，案件池與黑名單列表中的「登錄業者／提報業者」一律以半隱藏遮罩顯示（即使該筆是會員自己提報的），且無法直接讀取 `case_secrets` 敏感明細。
2. **管理者後台獨立開通「完整資料查看權限」**：
   - 主揪在「主揪管理後台 -> 設定開通時間」彈窗中，可個別決定該會員是「🔒 半隱藏模式」或「🔓 已開通完整查看權限（`canViewFullData: true`）」，並同步受 `firestore.rules` 伺服器規則保護。
3. **行銷與洽詢聯繫資訊可自訂**：
   - 主揪可在「平台規則與主揪公告設定」填寫「試用／購買聯繫窗口」，自動顯示於登入畫面與頂部公告列。

## 更新上線步驟

1. 解壓縮 `loan_coop_firebase_v8_marketing.zip`，將 `index.html`、`firebase-config.js`、`firestore.rules`、`README.md` 上傳至 `wilson-wds/moneybank` 倉庫覆蓋。
2. 到 Firebase Console（`moneybank-38691`）-> **Firestore Database -> 規則（Rules）** 貼上新版 `firestore.rules` 並按 **發布**。

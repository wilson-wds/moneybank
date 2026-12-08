# 同業照會徵信與風控協作平台（GitHub + Firebase v4 風控聯防版）

已內建 `moneybank-38691` 專案金鑰，並以「**同業照會聯防、半隱藏授權解鎖、民間黑名單審核、結構化照會標籤與 SLA 報表**」為核心重建。

## 更新上線 2 步驟

1. **覆蓋 GitHub 檔案**：將 `index.html`、`firebase-config.js`、`firestore.rules`、`README.md` 上傳至 `wilson-wds/moneybank` 倉庫覆蓋。
2. **更新 Firestore 安全規則**：到 Firebase Console（`moneybank-38691`）-> **Firestore Database -> 規則（Rules）**，貼上新版 `firestore.rules`（新增 `coop_requests` 與 `blacklist_entries` 集合權限規則）並按 **發布**。

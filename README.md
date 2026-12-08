# 同業照會徵信與風控協作平台（GitHub + Firebase v5 批次匯入去重版）

已內建 `moneybank-38691` 專案金鑰，並採用 **零成本純前端批次貼上匯入＋嚴格重複不建立** 機制。

## 更新上線步驟

1. 解壓縮 `loan_coop_firebase_v5.zip`，將 `index.html`、`firebase-config.js`、`firestore.rules`、`README.md` 上傳至 `wilson-wds/moneybank` 倉庫覆蓋（若 v4 的 `firestore.rules` 已發布，本次規則結構相同，無需重貼）。
2. 重新整理網頁後，點工具列的金色按鈕 **「+ 批次匯入群組名單」**，即可將 LINE 互助群整段通報貼上預覽，重複資料會自動標記為「不建立」並略過。

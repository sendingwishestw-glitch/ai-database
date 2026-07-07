# AI Database

班級互動工具與 Firebase 資料庫練習專案。

## 目前狀態

- Firebase project：`ai-database-sending-wishes`
- Firestore：已建立
- Firestore rules：已部署
- Firebase MCP：已測試可新增、讀取、更新、列出、刪除資料

## 工作模式

- 專案規則看 `AGENTS.md`
- 進度與下一步記錄在 Obsidian：`AI Database/專案工作流程.md`
- 開始工作時先檢查 Git 狀態與 Obsidian 駕駛艙
- 收工時更新 Obsidian，必要時 commit + push

## 安全原則

- 不提交 `.env`、API key、token、密碼或 Admin 憑證
- Firebase 前端 config 可以公開，但敏感金鑰不可進 repo
- 學生資料只使用座號與班級代號，不存真名

## 主要檔案

- `firebase.json`：Firebase 部署設定
- `firestore.rules`：Firestore 安全規則
- `.firebaserc`：Firebase project alias
- `AGENTS.md`：Codex 專案規則

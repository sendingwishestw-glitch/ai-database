# AI Database - AGENTS.md

## 專案入口

專案名稱：AI Database
專案用途：班級互動工具與 Firebase 資料庫練習
主要工作目錄：G:\我的雲端硬碟\AI-database
GitHub repo：https://github.com/sendingwishestw-glitch/ai-database
預設 branch：main

## Obsidian 對應筆記

Obsidian vault：由 Obsidian MCP 管理
專案駕駛艙：AI Database/專案工作流程.md
收工時優先更新：AI Database/專案工作流程.md

> 注意：專案駕駛艙是 Obsidian vault 裡的一篇筆記，不是工作資料夾裡的 Markdown 檔。

## 工作桌 + 三個家

- 工作桌：G:\我的雲端硬碟\AI-database
- GitHub：https://github.com/sendingwishestw-glitch/ai-database
- Obsidian：AI Database/專案工作流程.md
- Firebase：ai-database-sending-wishes

## 技術規範

- React 18.x + TypeScript 5.x strict mode
- 狀態管理使用 Zustand
- 變數命名使用 camelCase，React 元件使用 PascalCase
- 不允許使用 any 型別
- 不要在任何檔案寫死 API key、token、密碼或敏感資訊，請從 .env 讀取
- 所有非同步請求必須在 try-catch 區塊中處理錯誤
- 公開函數必須提供 JSDoc 註解

## 同步規則

開工時：
- 讀本檔
- 讀 Obsidian 駕駛艙
- 檢查 Git 狀態
- 不自動 pull、commit、push

收工時：
- 更新 Obsidian 駕駛艙
- 如規則、路徑、專案邊界改變才更新本檔
- 需要時 commit + push GitHub

新專案初始化時：
- 先檢查現況，只補缺少項目
- 不覆蓋既有 Firebase 設定

## 主要檔案

入口檔：待建立
設定檔：firebase.json、firestore.rules、.firebaserc
部署位置：GitHub Pages（預定）

## Firebase

- Firebase project id：ai-database-sending-wishes
- Firestore database：(default)
- 目前 rules：wordcloud_words 可讀寫，其他 collection 拒絕讀寫
- 學生資料只存座號與班級代號，不存真名

## 不要做

- 不要把每日進度寫進 AGENTS.md
- 不要自動納入無關 git 變更
- 不要把 API key、token、密碼寫進 repo
- 不要儲存學生姓名；正式資料只用座號與班級代號
- 不要把 .codex/、.agents/ 或本機 agent 設定提交到 GitHub

# AGENTS.md — airdeck-app

入口：先讀 **HANDOVER.md**，再讀 **CLAUDE.md**。

AirDeck 公開下載 repo（Releases、README、GitHub Pages 下載頁），不含原始碼。

## 工作規則
- 開始前先 pull，先讀 `HANDOVER.md`。
- 同一個分支一次只讓一個 agent 改；agent 輪流，不同時跑。
- 在 `main` 上改說明與網頁；沒有志豪同意不建立或公開 Release、不推 tag，不 force push。
- 每輪結束前更新 `HANDOVER.md`（需要時連 `CLAUDE.md`、`AGENTS.md` 一起），再 push。
- 不把密碼、金鑰、token 明文寫進 repo 或設定檔。
- 打包不在 GitHub Actions 做；下載檔名固定：`AirDeck-win-x64.zip`、`AirDeck-mac-arm64.zip`、`AirDeck-mac-x64.zip`。

## 目前狀態
- 最新 Release：**v3.0.17**（2026-12-23），含 Windows 版 `AirDeck-win-x64.zip`（SHA256 `952b6abeb49a73d00531c0daea368ae0e805b0b0d2d641847a0dcc1e788f2903`）與 Mac Apple 晶片版 `AirDeck-mac-arm64.zip`（SHA256 `03937dcefc3b753ebadb0b2b6ec315cae77b5443f9460093cd5bf5bdb7e3d44e`），兩者都可由 `releases/latest/download/` 下載。Mac Intel 版仍為 v2.0.3。詳見 HANDOVER.md。

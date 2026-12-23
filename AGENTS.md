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
- 最新 Release：**v3.0.16**（2026-12-23），含 Windows 版 `AirDeck-win-x64.zip`（SHA256 `a9fe56ac3e7a0293a99a53f8a62412b5e5d02596087873b6b832f294c799bc36`）與 Mac Apple 晶片版 `AirDeck-mac-arm64.zip`（SHA256 `01cc6d6147cfaab9265064cb86012d54bbe1a37547554562a1d201669904125f`），兩者都可由 `releases/latest/download/` 下載。Mac Intel 版仍為 v2.0.3。詳見 HANDOVER.md。

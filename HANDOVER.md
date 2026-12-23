# HANDOVER — airdeck-app

## 一句話說明
AirDeck（廣播自動播出系統）的公開下載 repo：只放 GitHub Releases 下載檔、README 說明與 GitHub Pages 下載頁（https://j2020533-star.github.io/airdeck-app/），不含原始碼。原始碼在私有 repo j2020533-star/airdeck。

## 目前版本與最後更新
- 最新 Release：**v3.0.17**（2026-12-23 22:18 台北公開）https://github.com/j2020533-star/airdeck-app/releases/tag/v3.0.17
  - tag `v3.0.17` 指向 61230fc（建立 Release 當時的 main）。
  - 附檔 `AirDeck-win-x64.zip`（178,377,184 bytes，Windows 免安裝版，程式為私有 repo dev 34c3f9a，即 v3.0.17）
    SHA256 `952b6abeb49a73d00531c0daea368ae0e805b0b0d2d641847a0dcc1e788f2903`
  - 附檔 `AirDeck-mac-arm64.zip`（137,744,368 bytes，Mac Apple 晶片版；Info.plist 與 airdeck.py 的 __version__ 都是 3.0.17，內附的 airdeck.py 與私有 repo dev 34c3f9a 完全相同）
    SHA256 `03937dcefc3b753ebadb0b2b6ec315cae77b5443f9460093cd5bf5bdb7e3d44e`
  - 附檔 `SHA256SUMS.txt`（上面兩個值）
  - 兩個 SHA256 都與 Muse 在 Notion 記錄的值一致。
  - Mac zip 內 `AirDeck.app/Contents/MacOS/AirDeck` 與 `Contents/Resources/python/bin/python3.12` 的權限都是 `-rwxr-xr-x`（zipinfo 確認），已修正 v3.0.16 Mac 版內附 Python 沒有執行權限、打開就閃退的問題。
  - 正式版（非 draft、非 pre-release），是 Latest Release。
  - 內容：設定的 crossfade 秒數沒打勾也能改；勾選方框與不能改的欄位看得出來；Mac Apple 晶片版修正打開就閃退；含 v3.0.16 的全部修正。
- Mac Intel 版仍為 **v2.0.3**（下載頁 Intel 連結固定指向 v2.0.3）。
- 下載頁：Windows 與 Mac Apple 晶片按鈕都用 `releases/latest/download/...`；README、index.html 已改為 v3.0.17。
- 前一版 v3.0.16（2026-12-23 15:23 台北）：附 Windows 版（178,376,910 bytes，SHA256 `a9fe56ac3e7a0293a99a53f8a62412b5e5d02596087873b6b832f294c799bc36`）與 Mac Apple 晶片版（137,744,094 bytes，SHA256 `01cc6d6147cfaab9265064cb86012d54bbe1a37547554562a1d201669904125f`）；該版 Mac Apple 晶片版有打開就閃退的問題，已由 v3.0.17 修正。v3.0.14（2026-12-22）：附 Windows 版（178,371,632 bytes，SHA256 `6e95532705469919265a02bde4d75f65f4974f43de1511f77dd9babca864ebe2`）與 Mac Apple 晶片版（137,738,814 bytes，SHA256 `516c529bcaa82ed7e375e6b88e38d0d0d9ce00e8424949296d546b73f28d6fc6`）。v3.0.11：只有 Windows 版。v3.0.10：附 Windows 與 Mac Apple 晶片（arm64）版。
- Mac 版打包方式：v3.0.14 起 Mac Apple 晶片版內附完整 Python 3.12 執行環境與 PySide6，zip 約 138 MB，沒有內附 ffmpeg。v3.0.17 沿用同樣打包方式。結構檢查正常，但沒有在 Mac 實機開啟過。

## 分支地圖
- `main`：唯一分支，預設分支，GitHub Pages 來源。

## 架構與重要檔案
- `README.md`：下載說明與版本紀錄。
- `index.html`：下載頁（含 JSON-LD `softwareVersion`）。
- `assets/`：圖示、截圖、贊助 QR Code。
- `robots.txt`、`sitemap.xml`、`.nojekyll`、`LICENSE`。

## 怎麼執行、測試、打包
- 本 repo 不打包。打包規則：不在 GitHub Actions 打包，由志豪決定交給哪個 bot 打包。
- 公開 repo 的 Windows 下載檔名必須正好是 `AirDeck-win-x64.zip`，Mac Apple 晶片版 `AirDeck-mac-arm64.zip`、Intel 版 `AirDeck-mac-x64.zip`，下載按鈕才會正確指向。
- Release tag 用三段式（如 v3.0.17）；推 tag 或建 Release 前要志豪同意。

## 重要參數與理由
- Release 不可設成 pre-release，否則 `releases/latest` 下載連結不會指向它。
- Release notes 與 `SHA256SUMS.txt` 的 SHA256 要填實際上傳那份的值。

## 已驗證／未驗證
- 已驗證：v3.0.17 Windows 與 Mac Apple 晶片 zip 完整性（unzip -t 無錯誤；Windows 含 AirDeck/AirDeck.exe，Mac 含 AirDeck.app）、大小、SHA256 與 Muse 記錄一致、版本 3.0.17 且 airdeck.py 與 34c3f9a 相同、Mac 啟動檔與內附 python3.12 具執行權限、latest 下載連結。
- 未驗證：實際在 Windows / Mac 上安裝執行。

## 已知風險與注意事項
- Mac Intel 版仍是 v2.0.3，沒有 v3.0.17 的 Intel 打包檔。
- 私有 repo j2020533-star/airdeck 的 main（4f21cee）與 dev（34c3f9a）狀態是原始碼 repo 的事，本 repo 上架 v3.0.17 時沒有動它。

## 待使用者決定的事
- Mac Intel 版要不要另外打包 v3.0.17。

## 建議的下一步
1. 在 Windows 與 Mac（Apple 晶片）實機下載 v3.0.17 確認能開啟、Mac 版不再閃退。

## 變更紀錄
- 2026-12-23 22:18（台北）建立 v3.0.17 Release 並公開（Windows ＋ Mac Apple 晶片版，修正 Mac 版閃退）；README.md、index.html 更新為 v3.0.17；更新 HANDOVER.md、CLAUDE.md、AGENTS.md。
- 2026-12-23（台北）建立 v3.0.16 Release 並公開（Windows ＋ Mac Apple 晶片版）；README.md、index.html 更新為 v3.0.16，sitemap.xml lastmod 改為 2026-12-23；更新 HANDOVER.md、CLAUDE.md、AGENTS.md。
- 2026-12-22（台北）建立 v3.0.14 Release 並公開（Windows ＋ Mac Apple 晶片版）；README.md、index.html 更新為 v3.0.14，Mac Apple 晶片連結改用 releases/latest/download/AirDeck-mac-arm64.zip；更新 HANDOVER.md、CLAUDE.md、AGENTS.md。
- 2026-12-20 07:34（台北）程式開發大師：建立 v3.0.11 Release 並公開（Windows 版）；README.md、index.html 的「Release 上架處理中、目前按鈕下載的是 v3.0.10」改為 Windows 版 v3.0.11 已正式上架；新增 HANDOVER.md、CLAUDE.md、AGENTS.md。
- 2026-12-19 Muse：eb821a6 更新到 v3.0.11（Windows 下載檔已打包、Release 上架處理中）。

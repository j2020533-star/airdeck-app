# HANDOVER — airdeck-app

## 一句話說明
AirDeck（廣播自動播出系統）的公開下載 repo：只放 GitHub Releases 下載檔、README 說明與 GitHub Pages 下載頁（https://j2020533-star.github.io/airdeck-app/），不含原始碼。原始碼在私有 repo j2020533-star/airdeck。

## 目前版本與最後更新
- 最新 Release：**v3.0.11**（2026-12-20 07:34 台北公開）https://github.com/j2020533-star/airdeck-app/releases/tag/v3.0.11
  - 附檔 `AirDeck-win-x64.zip`（177,429,566 bytes，Windows 免安裝版，程式為私有 repo dev 4e8e54c，由 Muse 打包）
    SHA256 `e252bfd24f0d745bbebd02b918cadcacc91d077637ca71c6f5280f38f6fde72c`（與 Muse 提供值一致）
  - 附檔 `SHA256SUMS.txt`
  - 正式版（非 draft、非 pre-release），是 Latest Release；`releases/latest/download/AirDeck-win-x64.zip` 已驗證跳轉到 v3.0.11、HTTP 200、Content-Length 177429566。
- 前一版 v3.0.10：附 Windows 與 Mac Apple 晶片（arm64）版。
- Mac Apple 晶片版目前為 v3.0.10、Intel 版為 v2.0.3；Mac 版 v3.0.11 待補。下載頁的兩個 Mac 連結固定指向 v3.0.10 / v2.0.3。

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
- Release tag 用三段式（如 v3.0.11）；推 tag 或建 Release 前要志豪同意。

## 重要參數與理由
- Release 不可設成 pre-release，否則 `releases/latest` 下載連結不會指向它。
- Release notes 與 `SHA256SUMS.txt` 的 SHA256 要填實際上傳那份的值。

## 已驗證／未驗證
- 已驗證：v3.0.11 Windows zip 完整性（unzip -t 無錯誤、含 AirDeck/AirDeck.exe）、SHA256、latest 下載連結。
- 未驗證：實際在 Windows 上安裝執行。

## 已知風險與注意事項
- Mac 版 v3.0.11 打包好後，要補上本 Release，並把下載頁 Mac 連結與標註改成 v3.0.11。

## 待使用者決定的事
- Mac 版 v3.0.11 由誰打包、何時補上。

## 建議的下一步
1. 取得 Mac 版 v3.0.11 打包檔後補上 Release 與下載頁。

## 變更紀錄
- 2026-12-20 07:34（台北）程式開發大師：建立 v3.0.11 Release 並公開（Windows 版）；README.md、index.html 的「Release 上架處理中、目前按鈕下載的是 v3.0.10」改為 Windows 版 v3.0.11 已正式上架；新增 HANDOVER.md、CLAUDE.md、AGENTS.md。
- 2026-12-19 Muse：eb821a6 更新到 v3.0.11（Windows 下載檔已打包、Release 上架處理中）。

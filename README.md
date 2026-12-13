# AirDeck — 廣播自動播出系統

![AirDeck 主畫面](assets/screenshot-main.png)

AirDeck 是一套桌面版的**廣播自動播出軟體**：依「節目單」在指定時間自動播放音檔，播放邏輯參考 Zetta / WinMedia。目標是穩定的播放計時與好上手的操作介面。支援 **Windows** 與 **macOS**，**非商業使用免費**。

官方網頁：https://j2020533-star.github.io/airdeck-app/

> 本倉庫只放下載檔（Releases）、說明與網頁，不含原始碼。

## 下載

目前版本：**v2.0.3**　→ [Releases 頁面](https://github.com/j2020533-star/airdeck-app/releases/latest)

| 系統 | 下載 |
|---|---|
| Windows 10 / 11（64 位元，免安裝版，已內附 ffmpeg） | [AirDeck-win-x64.zip](https://github.com/j2020533-star/airdeck-app/releases/latest/download/AirDeck-win-x64.zip) |
| macOS — Apple 晶片（M1 / M2 / M3 / M4） | [AirDeck-mac-arm64.zip](https://github.com/j2020533-star/airdeck-app/releases/latest/download/AirDeck-mac-arm64.zip) |
| macOS — Intel 晶片 | [AirDeck-mac-x64.zip](https://github.com/j2020533-star/airdeck-app/releases/latest/download/AirDeck-mac-x64.zip) |

不確定 Mac 是哪一種？點左上角蘋果選單 → 「關於這台 Mac」，晶片欄位寫 Apple M… 就選 Apple 晶片，寫 Intel 就選 Intel。

每個 Release 都附有 `SHA256SUMS.txt`，可用來核對檔案是否完整。

## 主要功能

- **日期節目單 ＋ Clock 模板**：每個日期各自一份節目單；週一～週日各有一份 24 小時的 Clock 模板，新的一天自動套用。預設在每個整點放一個 ETM 強制點。
- **五種起播模式**：順接（可設重疊秒數做交叉淡化）、定時切入、定時接播、手動、ETM 強制點；另有只做提示、不影響播出的「提示時間」。
- **穩定的播放計時**：在音效卡回呼內混音，起播時間換算成取樣點，不靠畫面計時器，畫面卡頓不影響播出。
- **10 個快播鍵（Hotkey Pad）**：Jingle、掃把音一鍵疊播，可設循環、可指定獨立的輸出音效卡、長度不限。
- **音量平衡**：每個音檔自動量測響度並調到相近音量（可在設定中關閉或調整目標值）。
- **播出輔助**：無聲偵測警示、結尾 20 秒倒數警示、VU 表、午夜自動換日、當機後自動還原、播出期間禁止電腦休眠。
- **預估起播時間**：清單即時推算每一首的起播時間，並提示「將切斷前曲 / 空白 / 延後」多少秒。
- **播出紀錄**：每次起播寫入 as-run CSV，含實際起播時間與定時誤差。
- **自訂快速鍵**，介面為繁體中文、深色「石墨灰」配色。

支援的音檔格式：wav、mp3、flac、ogg 等。Windows 版已內附 ffmpeg，mp3 / m4a / aac / wma 可直接播放；Mac 版若要播 m4a / aac，請另外安裝 ffmpeg（`brew install ffmpeg`）。

## 系統需求

- **Windows**：Windows 10 / 11，64 位元。
- **macOS**：Apple 晶片或 Intel 的 Mac，建議使用 macOS 12 以上。
- 一張可用的音效卡（想獨立輸出快播鍵時需要第二張）。
- 建議關閉自動休眠與自動更新重啟，音效裝置緩衝選「高」最穩。

## 安裝與第一次開啟

### Windows
1. 下載 `AirDeck-win-x64.zip`，**完整解壓縮**到一個可寫入的資料夾（例如 `D:\AirDeck` 或桌面），不要放在 Program Files，也不要直接在 zip 裡雙擊。
2. 執行資料夾內的 `AirDeck.exe`，免安裝。設定、節目單與紀錄都存在 `AirDeck.exe` 旁的 `data` 資料夾。
3. 本程式**沒有程式碼簽章**，第一次執行時 Windows SmartScreen 可能跳出警告：點「**其他資訊**」→「**仍要執行**」。部分防毒軟體可能誤判，必要時請把 AirDeck 資料夾加入信任清單。
4. 升級：把新版解壓縮到新資料夾，再把舊資料夾裡的 `data` 複製過去覆蓋。

### macOS
1. 下載對應晶片的 zip，雙擊解壓縮，把 `AirDeck.app` 拖進「應用程式」資料夾。
2. 本程式只有 ad-hoc 簽章，**沒有經過 Apple 公證**，第一次開啟會被系統擋下來，請這樣放行：
   1. 先雙擊開啟 AirDeck，出現「無法打開」的警告後按「好」。
   2. 打開「**系統設定 → 隱私權與安全性**」，捲到最下面的「安全性」區域，找到「AirDeck 已被阻擋」，按「**強制打開**」（部分系統版本顯示為「仍要打開」），輸入密碼確認。
   3. 之後就可以正常開啟。
3. 如果仍然打不開，可在「終端機」執行下面這行，再重新開啟：
   ```
   xattr -cr /Applications/AirDeck.app
   ```
4. 首次播放時，音訊裝置選「系統預設輸出」即可。Mac 的 F 鍵需配合 fn，建議到「快速鍵」改成 ⌘ 組合。設定存放在 `~/.airdeck/`。

## 預設快速鍵

| 功能 | 按鍵 |
|---|---|
| 切到下一首（沒在播＝開始播） | F6 |
| 停止（淡出，不停快播鍵） | F8 |
| 自動播出開關 | F9 |
| 重播（目前項目從頭再播一次） | F7 |
| 暫停 / 繼續 | F10 |
| 播放選取項目 | Ctrl + Enter |
| 快播鍵 1～10 | Ctrl + 1 … 0（Mac 為 ⌘） |

全部都可以在「工具 → 快速鍵與快播鍵」自訂。

## 授權：非商業使用

AirDeck 採用 [PolyForm Noncommercial License 1.0.0](LICENSE)。

- ✅ 個人、學習、研究、非營利團體、校園與社區電台等**非商業用途**可以免費使用。
- ❌ **商業用途**（例如營利事業的日常營運、販售或內含於付費產品或服務）不在授權範圍內，請先聯繫作者取得授權。
- 贊助屬自願性質，不會解鎖任何功能，也不代表取得商業使用授權。
- 軟體依「現況」提供，不附任何保證；請自行評估並做好播出備援。

商業授權或合作洽詢：[j2020533@gmail.com](mailto:j2020533@gmail.com)

### 第三方元件

AirDeck 使用 Qt for Python（PySide6，LGPL）、sounddevice、soundfile、numpy、soxr；Windows 版另內附 LGPL 版 ffmpeg（來源 [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds)，授權說明在 `ffmpeg\LICENSE.txt`）。這些元件各自適用其原本的授權條款，不受上述非商業授權影響。

## 請我喝杯咖啡

AirDeck 免費提供，若覺得好用，歡迎自願贊助開發者持續維護。

[前往綠界贊助頁](https://p.ecpay.com.tw/BFBDAF1)（支援信用卡、ATM、超商代碼）

<img src="assets/ecpay-qr.png" alt="手機掃描 QR Code 贊助" width="200">

手機掃描 QR Code 贊助

## 版本紀錄

### v2.0.3
- **退帶（F7）改成「重播」**：正在播的那首不論播到哪裡，按 F7 就從頭再播一次並繼續播；暫停中按＝從頭播並解除暫停。沒有在播時按 F7 不做任何事，快播鍵不受影響。以前自訂過的退帶鍵會沿用成重播鍵。
- **輸出裝置改完按「確定」就生效，不用重開 AirDeck**：「工具 → 設定」的 ON AIR 輸出與 Hotkey 輸出裝置都是。播出中換 ON AIR 卡時，正在播的歌接著播（只會中斷一下），排好的 ETM／定時與混入 ON AIR 的快播鍵都保留。

### v2.0.2
- 自動模式（AUTO）關閉時，依正在播那首音檔自己的模式決定播完之後怎麼辦：「順接」會接著播下一首，「手動」（或定時切入／定時接播）播完就停，等你按切到下一首；ETM 照常到點強制播出。
- 停止（F8）不再停掉快播鍵，只淡出節目；要停快播鍵，再按一次那個快播鍵。

### v2.0.1
- 快播鍵可以放長音檔（長度不限，30 分鐘的襯樂也可以放）。

### v2.0
- 長音檔（超過 10 分鐘）加入時自動標為「節目」。
- Clock 每小時整點預設 ETM。
- 音量平衡：每個音檔自動調到相近音量。
- 標題欄可拖拉寬度、移除操作說明文字、新配色「石墨灰」。

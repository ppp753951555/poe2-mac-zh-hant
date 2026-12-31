# PoE 2 Mac 一鍵繁中 v1.0.4

> **使用風險與後果自負。** 這是會修改本機 `Content.ggpk` 的獨立社群工具。GGG 得依使用條款限制帳號存取、停權或終止帳號。若發生帳號處置、檔案損毀或資料遺失，使用者須自行承擔後果。在適用法律允許的範圍內，作者與貢獻者對上述後果的責任予以排除。 [免責聲明](免責聲明.md) · [GGG 官方使用條款](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy)

## 下載與使用

適用於搭載 Apple Silicon（M 系列晶片）、執行 macOS 13.5 以上的 Mac，並使用安裝在預設位置的 PoE 2 官方 Mac 獨立版。

### 舊版升級請先還原

如果已套用繁中（包括舊版日文覆蓋或 v1.0.3 英文覆蓋），請先用原本的工具還原，再升級。尚未套用的玩家可直接從第 3 步開始。

1. 關閉遊戲和官方啟動器，雙擊舊版資料夾裡的 **還原並啟動.command**，還原套用前的 `Content.ggpk`。
2. 等官方啟動器檢查並完成遊戲更新。看到 **Launch** 後，直接關閉啟動器，不用進遊戲。
3. 依目前版本更新工具。
   - **v1.0.2 或 v1.0.3** 玩家請雙擊 **更新工具.command**。
   - **v1.0.1 或更早版本** 的玩家請到 [GitHub Releases](https://github.com/ppp753951555/poe2-mac-zh-hant/releases/latest) 下載新版 ZIP 並完整解壓縮。
   - 如果已經下載並解壓縮新版 ZIP，請直接到第 4 步。
4. 從下方三種模式選一個啟動檔，雙擊即可套用並啟動遊戲。

### 首次安裝

1. 用官方啟動器完成遊戲更新，再關閉遊戲和啟動器。
2. 到 [GitHub Releases](https://github.com/ppp753951555/poe2-mac-zh-hant/releases/latest) 下載 `PoE2-Mac-ZhHant.zip`，解壓縮後保留整個資料夾。
3. 雙擊下方任一啟動檔。若啟動器顯示 **Launch**，按下即可進入遊戲。

### 選擇繁中模式

三種模式都會將可配對的介面、技能與詞綴效果說明顯示為繁中。請依物品名稱和交易工具需要的語系選擇啟動檔。

| 啟動檔 | 遊戲語系 | 物品名稱 | 適用情況 |
| --- | --- | --- | --- |
| **繁中遊玩.command** | 英文 `en-US` | 繁中 | 沿用 v1.0.3 的顯示方式 |
| **繁中遊玩（英文物品）.command** | 英文 `en-US` | 英文 | 使用英文過濾器，並希望交易工具讀取英文 |
| **繁中遊玩（日文覆蓋）.command** | 日文 `ja-JP` | 繁中 | 使用英文過濾器，同時希望看到繁中物品名稱 |

使用預設模式時，可用英文名稱 `Goldrim Felt Cap` 搜尋遊戲內市集，結果顯示繁中物品名稱與詞綴。如果 NeverSink 等過濾器提示找不到與 `Gold` 或 `Aberrant Sledge` 完全相符的物品，可改用以下任一模式，沿用原有線上訂閱。

- **英文物品**保留英文物品基底、分類、稀有與傳奇名稱及詞綴名稱，背包與市集也會受影響。
- **日文覆蓋**將繁中資源套用到日文語系，保留英文資料表。登入頁顯示「日本語」是正常的，不必手動切換。部分未翻譯內容可能顯示日文，交易工具也可能依語系讀取日文。

切換模式前請關閉遊戲和官方啟動器，再雙擊另一個啟動檔。每次切換模式都會從原版備份重新套用，請保留備份。下次啟動請使用相同入口。

在工具資料夾中執行 `./runtime/node apply.mjs --version` 可查看版本。唯讀檢查時請使用對應模式的指令。

```sh
./runtime/node apply.mjs --check                  # 預設
./runtime/node apply.mjs --english-items --check  # 英文物品
./runtime/node apply.mjs --japanese --check       # 日文覆蓋
```

`--english-items` 與 `--japanese` 不能同時使用。

### 還原與遊戲更新

要切回套用前的語系或更新遊戲，請先關閉遊戲和官方啟動器，再雙擊 **還原並啟動.command**。工具會還原套用前的 `Content.ggpk` 和語系，並開啟官方啟動器檢查更新。若要繼續用繁中，等更新完成後關閉啟動器，再雙擊所選模式的啟動檔。詳見[使用說明](使用說明.txt)。

**第一次開啟：** 從瀏覽器下載的檔案，第一次雙擊會被 macOS 擋下，請到「系統設定 → 隱私權與安全性」按「強制打開」。只需對第一個打開的檔案做一次；工具啟動時會解除同一包內附程式（其他啟動檔、更新工具、`runtime/node`、`lib/ggpk-fileops`）的下載隔離標記，其餘不必再各自核准。

如果已套用繁中，更新工具前請先按上方步驟還原並關閉啟動器。雙擊 **更新工具.command** 即可從 GitHub Releases 下載最新版並就地更新，不必再強制打開。只有更新工具會連網，三種繁中啟動檔和還原工具都不連網。

**免強制打開的安裝方式：** 在「終端機」貼上下面這行指令。

```sh
cd ~/Downloads && curl -fLO https://github.com/ppp753951555/poe2-mac-zh-hant/releases/latest/download/PoE2-Mac-ZhHant.zip && unzip -oq PoE2-Mac-ZhHant.zip && open PoE2-一鍵繁中
```

## 原始碼與授權

Release ZIP 已附 Apple Silicon 版 Node.js 和原生 GGPK 檔案操作工具，可直接執行。此儲存庫提供腳本、GGPK 工具的 C 原始碼、`ooz-wasm` 及對應原始碼。Node.js、`ooz-wasm` 的版本、來源與授權檔位置見 [內附軟體與原始碼](source/來源.md)。

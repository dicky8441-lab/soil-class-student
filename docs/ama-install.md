# AMA 洋流版 Mac 安裝說明

AMA 洋流版裝好後，PowerPoint 功能區會多一個「AMA」分頁，內含「洋流配色」「題組拆頁」等互動題型工具。整個安裝約 3 分鐘，只需執行一次。

## 適用環境與檔案

適用 Mac 桌面版 PowerPoint（Microsoft 365 或 Office 2021 以後）。網頁版 PowerPoint、iPad 版與 Windows 版不能用這個安裝包。

從 [download/AMA-ocean-Mac.zip](https://github.com/dicky8441-lab/soil-class-student/raw/main/download/AMA-ocean-Mac.zip) 下載安裝包，解壓縮後的「AMA-洋流-Mac」資料夾內應有以下檔案：

| 檔案 | 用途 |
| --- | --- |
| 安裝洋流版.command | 自動安裝程式，雙擊執行 |
| AMA.ppam | 增益集本體，裝好後出現「AMA」分頁 |
| AMAVision.js、AMAVision.scpt | 「題組拆頁」處理整張截圖時用的文字辨識程式 |
| SHA256.txt | 安裝程式用來核對檔案是否完整 |
| 先讀我.txt | 簡短安裝提示 |

## 安裝步驟

建議用自動安裝；如果 Mac 擋下安裝程式，再改用手動安裝。兩種方式裝好的結果相同。

### 自動安裝

1. 把整個 ZIP 下載到電腦並解壓縮，不要只拿出其中一個檔案。
2. 先存好正在編輯的簡報，用 Command + Q 完全結束 PowerPoint。只關視窗不算結束。
3. 在解壓縮的資料夾裡，雙擊「安裝洋流版.command」，會開啟一個「終端機」視窗。
4. 安裝程式會先核對檔案。看到「已安裝並核對 …/AMA.ppam」就表示完成，可以關掉終端機視窗。
5. 電腦上原本就有 AMA 的話，舊檔會自動備份到 `~/Library/Application Support/AMA/Backups`，視窗會顯示備份位置。

如果 Mac 顯示「無法打開，因為它來自未識別的開發者」：在「安裝洋流版.command」上按右鍵，選「打開」，再按一次「打開」。還是不行就改用手動安裝。

如果終端機顯示「檔案不完整，請重新解壓縮」：重新下載 ZIP、重新解壓縮後再試一次。

### 手動安裝

1. 用 Command + Q 結束 PowerPoint。
2. 在 Finder 按 Command + Shift + G，貼上下列路徑後按 Return，把 AMA.ppam 拖進去：
   `~/Library/Group Containers/UBF8T346G9.Office/User Content.localized/Add-Ins.localized/`
3. 再按 Command + Shift + G，貼上下列路徑，把 AMAVision.js 和 AMAVision.scpt 拖進去；資料夾不存在就先建立：
   `~/Library/Application Scripts/com.microsoft.Powerpoint/`
4. 兩個資料夾裡原本已有同名檔案時，先把舊檔複製到別處保存，再用新檔取代。

## 第一次啟用

裝好後第一次打開 PowerPoint，要在增益集清單勾選 AMA，之後每次開啟都會自動載入。

1. 打開 PowerPoint，隨便開一份簡報或空白簡報。
2. 從選單列選「工具 → PowerPoint 增益集」。
3. 清單裡已經有 AMA 就直接勾選；沒有的話按「+」（加入），按 Command + Shift + G，貼上安裝步驟裡 AMA.ppam 所在的資料夾路徑，選取 AMA.ppam 後按「開啟」，再勾選它。
4. 跳出巨集警告時，選「啟用巨集」。AMA 的功能都是巨集，停用就無法使用。
5. 清單裡如果還有其他位置的舊版 AMA，取消勾選舊版，只留一個，避免功能區出現兩個 AMA 分頁。

**確認安裝成功**：功能區出現「AMA」分頁，「互動題型」群組的第一個按鈕是「洋流配色」。如果看到的是「洋流預設」，代表載入的還是舊版：完全結束 PowerPoint 再開一次，或回到增益集清單確認勾選的是新放進去的 AMA.ppam。

## 開始使用

### 洋流配色：把目前這一頁轉成洋流風格

切到要改的那一頁，按「AMA → 洋流配色」，確認後只改這一頁，其他頁不受影響：

- 背景改米白，文字改墨黑，線條改墨黑。
- 有底色的圖形改亮橘底加墨黑框；半透明遮罩與佔畫面四成以上的大色塊改米白。
- 背景原本是照片時，照片會保留在最底層。
- 深色截圖（例如黑底文字圖片）會在後面墊一張米白卡片；壓在深色照片上的文字也會加米白底。
- 圖片、影片、表格、圖表與 SOIL 題型標章不會被改動。

第一次在重要簡報上使用，建議先複製一頁試試；不滿意可用 Command + Z 復原。

### 題組拆頁：一頁大題拆成多頁小題

在題組頁按「AMA → 題組拆頁」，原頁保留，後面會依序新增每一小題的獨立頁面。題目建議寫成一行一題，每頁會只留該題的括號與題目：

```
(　) 1. 天擇使具有適應當時環境之性狀的個體，較有機會存活並繁殖後代。
(　) 2. 經過長期的天擇，生物最終會演化出完美的性狀。
```

括號單獨一行、題目在下一行的寫法也可以，拆出來同樣是「(　) 1. 題目」一行。

## 更新與移除

**更新到新版**：拿到新的安裝包後，照「安裝步驟」再做一次即可。自動安裝會把舊版備份到 `~/Library/Application Support/AMA/Backups`，增益集清單不必重新勾選。換版後一定要完全結束 PowerPoint 再開，才會載入新版。

**暫時停用**：「工具 → PowerPoint 增益集」取消勾選 AMA。

**完全移除**：

1. 用 Command + Q 結束 PowerPoint。
2. 刪除 Add-Ins.localized 資料夾裡的 AMA.ppam。
3. 刪除 com.microsoft.Powerpoint 資料夾裡的 AMAVision.js 與 AMAVision.scpt。
4. 需要時，也可刪除 `~/Library/Application Support/AMA` 備份資料夾。

已經用 AMA 排好的投影片不受影響，移除後仍可正常開啟與播放。

## 疑難排解

| 狀況 | 處理方式 |
| --- | --- |
| 功能區沒有「AMA」分頁 | 到「工具 → PowerPoint 增益集」確認 AMA 已勾選；沒有就照「第一次啟用」加入 |
| 出現兩個 AMA 分頁 | 增益集清單裡有兩個 AMA，取消勾選舊的那一個 |
| 按鈕還是「洋流預設」 | 仍在用舊版：完全結束 PowerPoint 再開，或確認勾選的是新放進去的 AMA.ppam |
| 按按鈕沒反應，或說巨集被停用 | 開啟時的巨集警告要選「啟用巨集」；也可到「PowerPoint → 喜好設定 → 安全性」確認巨集設定 |
| 出現「互動題型執行失敗：溢位」 | 舊版「洋流預設」的錯誤，更新到洋流配色版即可 |
| 安裝程式說「PowerPoint 仍在執行」 | 用 Command + Q 結束 PowerPoint 後，回到終端機視窗按 Return |
| 安裝程式說「檔案不完整」 | 重新下載並解壓縮整個 ZIP，不要單獨替換裡面的檔案 |
| 題組拆頁後每頁多一個括號 | 舊版的拆法；更新後刪掉舊拆頁，回原題組頁重新按「題組拆頁」 |

修改紀錄見 [ama-changelog.md](ama-changelog.md)。

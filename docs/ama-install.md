# AMA Mac 安裝說明

AMA裝好後，PowerPoint 功能區會多一個「AMA」分頁，內含「暖橘」「量表版面」「題組拆頁」等互動題型工具。整個安裝約 3 分鐘，只需執行一次。

## 適用環境與檔案

適用 Mac 桌面版 PowerPoint（Microsoft 365 或 Office 2021 以後）。網頁版 PowerPoint、iPad 版與 Windows 版不能用這個安裝包。

從 [download/AMA-ocean-Mac.zip](https://raw.githubusercontent.com/dicky8441-lab/soil-class-student/2c9f6071994bcb79a5abbae6a8d46f064b912694/download/AMA-ocean-Mac.zip) 下載安裝包，解壓縮後的「AMA-Mac」資料夾內應有以下檔案：

| 檔案 | 用途 |
| --- | --- |
| 安裝 AMA.command | 自動安裝程式，雙擊執行 |
| AMA.ppam | 增益集本體，裝好後出現「AMA」分頁 |
| AMAVision.js、AMAVision.scpt | 供「題組拆頁」和「量表版面」辨識截圖文字 |
| AMA-暖橘.potx | 選用範本，可直接開啟建立新簡報 |
| SHA256.txt | 安裝程式用來核對檔案是否完整 |
| 先讀我.txt | 簡短安裝提示 |

2026-12-22 安裝包的 SHA-256 為 `0b717e4ddb1275c58d2f1adba5e0c73d93f48bf5a6cba51216db8904a9f8695a`。

## 安裝步驟

建議用自動安裝；如果 Mac 擋下安裝程式，再改用手動安裝。兩種方式裝好的結果相同。

### 自動安裝

1. 把整個 ZIP 下載到電腦並解壓縮，不要只拿出其中一個檔案。
2. 先存好正在編輯的簡報，用 Command + Q 完全結束 PowerPoint。只關視窗不算結束。
3. 在解壓縮的資料夾裡，雙擊「安裝 AMA.command」，會開啟一個「終端機」視窗。
4. 安裝程式會先核對檔案。看到「已安裝並核對 …/AMA.ppam」就表示完成，可以關掉終端機視窗。
5. 電腦上原本就有 AMA 的話，舊檔會自動備份到 `~/Library/Application Support/AMA/Backups`，視窗會顯示備份位置。

如果 Mac 顯示「無法打開，因為它來自未識別的開發者」：在「安裝 AMA.command」上按右鍵，選「打開」，再按一次「打開」。還是不行就改用手動安裝。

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

**確認版本**　開啟「AMA → 互動題型」，確認能看到「暖橘」與「量表版面」兩個按鈕。如果仍看到「洋流配色」或「洋流風格」，請完全結束 PowerPoint 後再開啟，並確認只載入剛安裝的 AMA.ppam。

## 開始使用

### 暖橘

建議先用簡報副本試用。按「AMA → 暖橘」套用配色，並將本頁的圓角矩形調整為小圓角。若要設定母片與新增物件，請選「圖文版面 → 設定暖橘母片與新增物件」。也可直接開啟安裝包中的 AMA-暖橘.potx 建立新簡報。

### 量表版面

在有表格或 ①②③ 條列選項的投影片上按「量表版面」，選擇 3、4 或 5 點，確認各點文字後排版。選項若是截圖，請先確認已安裝兩個 AMAVision 檔案，並核對辨識結果。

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
| 仍顯示「洋流」或缺少「量表版面」 | 仍在用舊版：完全結束 PowerPoint 再開，或確認勾選的是新放進去的 AMA.ppam |
| 按按鈕沒反應，或說巨集被停用 | 開啟時的巨集警告要選「啟用巨集」；也可到「PowerPoint → 喜好設定 → 安全性」確認巨集設定 |
| 出現「互動題型執行失敗：溢位」 | 舊版「洋流預設」的錯誤，請更新至本頁的安裝包 |
| 安裝程式說「PowerPoint 仍在執行」 | 用 Command + Q 結束 PowerPoint 後，回到終端機視窗按 Return |
| 安裝程式說「檔案不完整」 | 重新下載並解壓縮整個 ZIP，不要單獨替換裡面的檔案 |
| 題組拆頁後每頁多一個括號 | 舊版的拆法；更新後刪掉舊拆頁，回原題組頁重新按「題組拆頁」 |

修改紀錄見 [ama-changelog.md](ama-changelog.md)。

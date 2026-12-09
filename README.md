# PDF 簽名蓋章小工具

把簽名或印章圖檔放到 PDF 的指定位置，下載成新的 PDF。
整個工具只有一個 `index.html`，用瀏覽器打開就能用，不用安裝、不用伺服器。

**線上使用：** https://jenny810227.github.io/pdf-sign-tool/（啟用 GitHub Pages 後）

## 功能

- 上傳 PDF，逐頁預覽
- 上傳簽名或印章圖檔（PNG／JPG）
  - 白底自動轉透明，並裁掉四周空白
  - 可調整透明度
- 在頁面上點一下就放一個簽名，可拖曳移動、拖右下角縮放（維持圖檔比例）
- 三種放法：
  1. **每頁同一位置**：放好一個後按「複製到所有頁」
  2. **同一頁放多處**：在同一頁點多次
  3. **只放指定頁**：輸入頁碼，例如 `1,3,5-7`
- 支援有旋轉的頁面
- 下載為 `原檔名_已簽名.pdf`，原本的文字仍可選取

## 使用方式

1. 選擇 PDF（或直接拖進視窗）
2. 選擇簽名圖檔（或直接拖進視窗）
3. 在頁面上點選要放的位置，調整大小
4. 按「下載簽好的 PDF」

快捷鍵：`Delete` 刪除選取的簽名，`Esc` 取消選取。

## 隱私

PDF 與圖檔只在瀏覽器內處理，**不會上傳到任何伺服器**。
頁面需要網路連線，只是為了從 cdnjs 載入下面兩個開源套件。

## 注意

本工具只是「把圖片貼到 PDF 上」，**不是具法律效力的數位簽章**（數位憑證簽章）。
有加密或密碼保護的 PDF 需先解除保護才能使用。

## 使用的開源套件

| 套件 | 用途 | 授權 |
| --- | --- | --- |
| [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174 | 在瀏覽器顯示 PDF | Apache-2.0 |
| [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 | 把圖片寫入 PDF | MIT |

## 發佈到 GitHub Pages

1. 把 `index.html`、`README.md`、`LICENSE` 放在 repo 根目錄
2. repo 的 **Settings → Pages**
3. Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save
4. 約一分鐘後就能用上面的網址開啟

## 授權

[MIT License](LICENSE)

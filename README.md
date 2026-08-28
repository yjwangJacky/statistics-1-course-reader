# 統計學（1）課程網站

本資料夾是一個零安裝、可直接部署的靜態課程網站。講義內容已內嵌在 `index.html`，所以同一份檔案可用於 GitHub Pages，也可在本機以瀏覽器直接開啟。

## 目前內容

- 第 1–10 章：已嵌入完整 Markdown 講義並開放閱讀。
- 第 4–8 章：已在各章右側欄預留「本章補充網頁」區塊，後續可加入互動例題、資料集或延伸閱讀。
- 已加入 Open Textbook Library、統計學簡史與第一章 YouTube 影音。
- 外部教材、YouTube、Facebook 與 Mermaid 線上繪圖需要網路；講義本文、表格、公式、導覽、搜尋與列印可離線使用。

## 直接使用

- GitHub Pages 首頁：`index.html`
- 可單獨發給學生：`statistics-course-standalone.html`
- 網頁右上角也提供「下載離線版」按鈕。

## GitHub Pages 部署

公開網站預定網址：

`https://yjwangJacky.github.io/statistics-1-course-reader/`

將本資料夾內的檔案放到 GitHub repository 根目錄後：

1. 開啟 repository 的 **Settings → Pages**。
2. 在 **Build and deployment** 選擇 **GitHub Actions**。
3. 推送到 `main` 後，內附 workflow 會自動部署。

也可改用 **Deploy from a branch**，選擇 `main` 與 `/(root)`。

## 更新章節

1. 將 Markdown 放到上層 `chapters/`。
2. 編輯 `course-manifest.json` 的章節 `parts`；補充網頁加入 `resources`，需要保留位置時可加入 `resourcePlaceholder`：

   ```json
   {
      "id": "STAT-04",
      "title": "統計測量數",
      "file": "../chapters/STAT-04-numerical-measures-descriptive-statistics.md",
      "resources": [],
      "resourcePlaceholder": "第 4 章補充網頁預留區，可加入互動例題、資料集或延伸閱讀。",
      "videos": []
   }
   ```

3. 在 PowerShell 執行：

   ```powershell
   .\build-standalone.ps1
   ```

4. 重新推送 `index.html` 與 `statistics-course-standalone.html`。

## 學生離線使用

學生可直接下載 `statistics-course-standalone.html`，不需安裝伺服器或其他軟體；以 Chrome、Edge、Firefox 或 Safari 開啟即可閱讀十章講義。講義本文與導覽可離線使用，Mermaid 圖形、影片與外部補充連結仍需網路。

YouTube 或 Facebook 影片都使用 `{ "title": "名稱", "url": "https://..." }` 格式加入 `videos`；章節網頁則加入 `resources`。

## 建置驗證

若電腦有 Node.js，可執行：

```powershell
node .\verify-site.mjs
```

驗證器會檢查十章嵌入、第 4–8 章補充區、placeholder、兩個單檔輸出的一致性與主要 JavaScript 語法。

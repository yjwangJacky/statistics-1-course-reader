# GitHub Pages 直接部署包

這份資料夾可直接放到 GitHub repository 根目錄。推送至 `main` 後，`.github/workflows/pages.yml` 會自動發布：

- `index.html`：學生使用的線上課程閱讀器。
- `statistics-course-standalone.html`：學生可下載並在本機直接開啟的獨立 HTML。
- `.nojekyll`：避免 GitHub Pages 進行不必要的 Jekyll 處理。
- `.github/workflows/pages.yml`：GitHub Pages 自動部署流程。

## 首次設定

1. 建立公開 repository，預設分支使用 `main`。
2. 把部署包內容放在 repository 根目錄並推送。
3. 前往 **Settings → Pages**，在 **Build and deployment** 選擇 **GitHub Actions**。
4. 等待 `Deploy statistics course to GitHub Pages` workflow 完成。

預定網站網址：

`https://yjwangJacky.github.io/statistics-1-course-reader/`

## 更新教材

在完整專案修改 Markdown 或 `course-manifest.json` 後，先執行 `build-standalone.ps1` 與 `verify-site.mjs`，再以新產生的兩個 HTML 覆蓋部署包內容並推送。

# 牙周顯微鏡擺位互動教室

這是可直接部署到 GitHub Pages 的靜態網站，不需要安裝程式或執行建置。

## 檔案
- index.html：互動教室（圖片與動畫程式已內嵌）。
- guide.html：完整圖文教學。
- guide.pdf：A4 列印版。
- .nojekyll：停用 Jekyll 處理；Finder 可能隱藏它。本網站檔名亦可使用預設處理。

## 註冊與上傳
1. 到 https://github.com/signup 註冊，設定使用者名稱、信箱、密碼並完成驗證。選擇免費帳號即可。
2. 登入後到 https://github.com/new 。Repository name 填 microscope-classroom，選 Public，勾選 Add a README file，按 Create repository。
3. 在新專案的 Code 頁選 Add file → Upload files。
4. 解壓縮下載的 ZIP，打開 microscope-classroom 資料夾。將裡面的 index.html、guide.html、guide.pdf、README.md 拖入上傳區，不要上傳 ZIP，也不要多包一層資料夾。可同時上傳 .nojekyll；Mac 按 Command + Shift + . 顯示隱藏檔。
5. 等待檔案上傳完成，按 Commit changes，儲存至 main。
6. 在專案選 Settings → Pages。Build and deployment 的 Source 選 Deploy from a branch；Branch 選 main，資料夾選 / (root)，按 Save。
7. 等待發布完成，回到 Settings → Pages，使用 Visit site 或該頁顯示的正式網址。若尚未出現，查看 Actions 的 pages build and deployment 狀態。
8. 網址通常是 https://你的使用者名稱.github.io/microscope-classroom/ 。請以 GitHub 實際顯示為準，不要把 github.com 的程式碼頁當作學員網址。

## 分享與手機使用
- 先在手機測試治療區切換、原圖放大、教學文件及 PDF。
- 將正式網址放在課程群組；QR Code 應指向同一正式網址。
- iPhone 可用 Safari 的分享功能加入主畫面；Android 可在 Chrome 選單新增至主畫面（名稱依版本而異）。這不是原生 App，也未設定離線快取。

## 更新與長期維護
在同一個專案再次 Add file → Upload files，上傳同名更新檔並 Commit changes，網址可保持不變。不要刪除專案或隨意更改使用者／專案名稱。保留原始資料夾與 ZIP 備份。GitHub Pages 不保證永久服務，沒有網域續費不等於永久保證。

## 常見問題
- 404：確認 main 根目錄直接有 index.html；Pages 的分支／資料夾設定正確，Actions 已成功。首次發布可能需數分鐘。
- 看到檔案清單：目前是 github.com 專案頁；改開 Settings → Pages 提供的 github.io 網址。
- 更新沒出現：等發布完成，再重新整理或用無痕頁面確認。
- 圖片顯示：本網站圖片內嵌，不需額外上傳 images 資料夾。
- 影片：此包不包含下載的手術 MP4，教學來源連至原部落格／YouTube，可能需要登入驗齡。

## 教材來源與公開分享
分區鐘點依陳柏堅醫師原投影片整理；椅背方向依使用者補充。助理與拉鉤動畫為概念示意，非固定接觸點或施力指示。圖片版權屬原作者，未授予開源授權；公開課程分享前請確認已有圖片使用／轉載許可。Public 專案與網站可由任何人瀏覽，請勿上傳患者個資、帳密或瀏覽器登入資料。

## 官方操作說明
- https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

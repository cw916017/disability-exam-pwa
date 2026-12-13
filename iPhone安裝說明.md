# iPhone 安裝版（PWA）

這是可安裝到 iPhone 主畫面的網站版。iPhone「檔案」只會預覽 HTML；請不要從檔案中開啟網站素材，因為那種方式不會啟動互動功能。

## 首次安裝

1. 先把本資料夾網站放到支援 HTTPS 的靜態網站空間，打開網站首頁一次。
2. 在 iPhone 用 Safari 開啟網址，按「分享」→「加入主畫面」→「加入」。
3. 首次載入完成後，網站會把介面和題庫存到手機。之後從主畫面圖示開啟，即可離線複習和測驗。

## 需要部署的網站檔案

`index.html`、`manifest.webmanifest`、`sw.js`、`icon.svg`、`questions.js`、`essayCards.js`、`questionPages.js`。所有檔案都要留在同一個資料夾。

本資料包尚未公開上網。建立可分享的 HTTPS 網址需要先選擇並授權網站託管位置；不要把這個 ZIP 當成 iPhone 可直接執行的 App 安裝檔。

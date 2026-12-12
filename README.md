# nightzhe.github.io

好物集（GoodMarket）舊網址 `https://nightzhe.github.io/GoodMarket/` 的空殼，`GoodMarket/` 底下只有三個靜態檔：

- `GoodMarket/captcha-frame.html`、`GoodMarket/captcha.js`：iOS App 1.0（build 7 以前）簡訊登入時載入的安全驗證頁。不要改路徑、不要綁自訂網域。
- `GoodMarket/index.html`：把舊連結轉到 https://goodmshop.com/ 。

網站本體在 https://goodmshop.com/ 。

## ig-subtitle

`ig-subtitle/` 是另一個獨立的小工具：貼上 Instagram 影片連結，產生翻譯字幕（韓文等）並輸出影片，網址 https://nightzhe.github.io/ig-subtitle/ 。
實際處理由 `.github/workflows/ig-subtitle.yml` 在 GitHub Actions 上執行，結果暫存在 `ig-subtitle-results/*` 分支。說明見 [ig-subtitle/README.md](ig-subtitle/README.md)。

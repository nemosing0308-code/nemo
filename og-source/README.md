# OG 縮圖產生器

`og.html` 是分享預覽圖（`assets/og.jpg`）的原始檔。
改完之後用 Chrome 無頭模式重新截圖：

```bash
cd ~/創作者履歷-Nemo
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --hide-scrollbars \
  --virtual-time-budget=9000 --window-size=1200,630 \
  --screenshot=og-source/og.png "file://$PWD/og-source/og.html"

ffmpeg -y -i og-source/og.png -q:v 2 assets/og.jpg
```

尺寸固定 1200×630（Open Graph 標準）。

換照片就改 `og.html` 裡 `.right img` 的 `src`。

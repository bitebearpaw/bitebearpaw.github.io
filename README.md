# 🐻 熊熊學資訊

網站：https://bitebearpaw.github.io/

動手玩，才會懂 — 國中資訊科技的互動教學網頁與投影片。每個工具都是單一 HTML 檔，不依賴外部資源，下載後可離線使用。

## 目錄結構

```
index.html          首頁（工具清單）
python1/
  lesson1.ipynb     Python 第 1 節 Colab 筆記本（從積木到文字、Bug 獵人）
  card.html         Scratch ↔ Python 對照卡（A4 列印；加 ?lesson=1～4 突顯該節）
python2/
  lesson2.ipynb     Python 第 2 節 Colab 筆記本（人生計算機：型態轉換、運算子）
python3/
  lesson3.ipynb     Python 第 3 節 Colab 筆記本（購票機與猜拳：if／elif／else、random）
python4/
  lesson4.ipynb     Python 第 4 節 Colab 筆記本（猜數字大挑戰：for、while）
apcs/
  index.html        C++ 課本習題分章評量（APCS 觀念題，自動批改＋詳解）
fib/
  index.html        費式數列：函數呼叫與記憶體（遞迴動畫）
memory/
  index.html        記憶體尋寶（記憶體階層互動網頁）
hanoi/
  index.html        河內塔互動網頁
  slides.html       河內塔教學投影片
<新工具>/
  index.html
```

## 新增一個工具

1. 建立資料夾（用英文小寫，例如 `binary/`），把工具網頁存成 `index.html`
2. 在首頁 `index.html` 的 `TOOLS` 清單加一筆
3. commit 並 push，約 1 分鐘後網站就會更新

各別 repo 的舊工具（cs、image-widget、sound-widget）仍維持原網址，首頁直接連過去。

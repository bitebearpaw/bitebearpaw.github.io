# 🐻 熊熊學資訊

網站：https://bitebearpaw.github.io/

動手玩，才會懂 — 國中資訊科技的互動教學網頁與投影片。每個工具都是單一 HTML 檔，不依賴外部資源，下載後可離線使用。

## 目錄結構

```
index.html          首頁（從 tools.json 讀取工具清單）
tools.json          工具清單（用後台編輯）
admin/
  index.html        後台：公告／隱藏、編輯標籤與說明、排序、新增、刪除
python1/
  lesson1.ipynb     Python 第 1 節 Colab 筆記本（從積木到文字、Bug 獵人）
  card.html         Scratch ↔ Python 對照卡（A4 列印；加 ?lesson=1～4 突顯該節）
python2/
  lesson2.ipynb     Python 第 2 節 Colab 筆記本（人生計算機：型態轉換、運算子）
python3/
  lesson3.ipynb     Python 第 3 節 Colab 筆記本（購票機與猜拳：if／elif／else、random）
python4/
  lesson4.ipynb     Python 第 4 節 Colab 筆記本（猜數字大挑戰：for、while）
python5/
  lesson5.ipynb     Python 第 5 節 Colab 筆記本（遊戲博覽會：整合專題、試玩回饋）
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

## 後台（admin/）

網址：https://bitebearpaw.github.io/admin/

GitHub Pages 是靜態網站，沒有自己的伺服器，所以後台用 **GitHub Fine-grained token** 登入，修改後直接透過 GitHub API 更新 `tools.json`（每次發布都是一個 commit，可以在 GitHub 上看到歷史、也可以還原）。

取得金鑰：GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
- Repository access：Only select repositories → `bitebearpaw.github.io`
- Permissions → Repository permissions → **Contents：Read and write**（其他不用開）
- 金鑰只存在你自己的瀏覽器裡（勾「記住我」存在 localStorage，否則關掉分頁就清除），不會上傳到網站

後台能做的事：
- 公告／隱藏：`visible: false` 的項目不會出現在首頁
- 編輯標題、圖示、單元、年級、說明、網址、標籤、其他按鈕
- 上下移動調整順序、新增、刪除
- 發布前可以「復原」；如果別處先改過 `tools.json`，會拒絕發布以免蓋掉別人的修改

> 用後台發布之後，本機的 clone 會落後，下次在本機修改前記得先 `git pull`。

## 新增一個工具

1. 建立資料夾（用英文小寫，例如 `binary/`），把工具網頁存成 `index.html`，commit 並 push
2. 到後台按「＋ 新增項目」，網址填 `binary/`，按「發布到網站」
3. 約 1 分鐘後網站就會更新

也可以直接編輯 `tools.json`（每一筆的 `id` 不要重複；`visible` 控制是否顯示）。

各別 repo 的舊工具（cs、image-widget、sound-widget）仍維持原網址，首頁直接連過去。

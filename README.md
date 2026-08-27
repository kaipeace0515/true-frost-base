# 寒霜啟示錄 生存基地

單一 HTML 檔的 3D 網頁遊戲（three.js 已內嵌，沒有外部依賴，離線也能跑）。

## 直接玩

用瀏覽器打開 `index.html`。

## 上線成公開網址：GitHub Pages（不用裝 git，全程用網頁）

1. 登入 github.com → 右上角 **+** → **New repository**
   - Repository name：`frost-base`（或你喜歡的名字）
   - 選 **Public** → **Create repository**
2. 新 repo 頁面點 **uploading an existing file**
3. 把這個資料夾裡的 4 個檔案一起拖進去：
   `index.html`、`README.md`、`robots.txt`、`sitemap.xml`
4. 下方 **Commit changes**
5. **Settings** → 左邊 **Pages** → Source 選 **Deploy from a branch**
   → Branch 選 `main` / `/ (root)` → **Save**
6. 等 1～3 分鐘，網址就是：
   `https://<你的帳號>.github.io/frost-base/`

## 讓 Google 搜得到

1. 把 `index.html`、`robots.txt`、`sitemap.xml` 裡的 `https://kaipeace0515.github.io/true-frost-base/`
   全部換成你的真實網址（**結尾要有斜線**，例如 `https://xxx.github.io/frost-base/`）
   —— 把網址給我，我可以直接幫你改好再給你新檔案
2. 到 https://search.google.com/search-console 新增這個網址並驗證擁有權
   （GitHub Pages 用「網址前置字元」+ HTML 標記驗證最簡單）
3. 用「網址審查」提交首頁，再送出 `sitemap.xml`
4. 通常幾天到兩週才會進索引。用 `site:你的網址` 搜尋可以確認

被收錄 ≠ 排前面。名字夠獨特（例如自己取一個專屬遊戲名）比較容易一搜就到。

## 備用方案：Netlify Drop

不想開 GitHub 帳號的話，把整個資料夾拖到 https://app.netlify.com/drop ，幾秒就有網址。

## 注意

「寒霜啟示錄 / Whiteout Survival」名稱與 logo 屬於原廠 Century Games。
自己玩沒問題，公開發佈或商業使用前建議換成自己的品牌名。

語徑 PWA 上傳步驟（GitHub Pages）
1. 到 github.com 登入，右上角 + → New repository，名稱隨意（例如 langpath），選 Public，建立。
2. 在新儲存庫按 uploading an existing file，把本資料夾裡的東西全部拖進去：
   index.html、manifest.webmanifest、sw.js、icons 資料夾。
   台語音檔：把你電腦上 extract_audio.py 產生的 audio 資料夾也一起拖進去（裡面有 tw 資料夾和 map.json）。
   （網頁一次最多傳 100 個檔案；172 個音檔請分兩次傳，或改用 GitHub Desktop。）
3. Commit changes。
4. Settings → Pages → Source 選 Deploy from a branch，Branch 選 main、資料夾 /(root)，Save。
5. 等 1～2 分鐘，網址是 https://你的帳號.github.io/langpath/
6. 用 vivo 的 Chrome 開網址 → 右上選單 → 加到主畫面（安裝應用程式）。
7. 第一次開要有網路，開過一次之後可離線；播過的台語音檔也會存起來離線聽。
更新：改 index.html 後，把 sw.js 第 2 行的 langpath-v1 改成 v2、v3…，重新上傳。

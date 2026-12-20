# 匹克球學習 App｜網頁試用版

開發中的試用版，給試用與回饋用。

- 從頭開始：https://strongp8888.github.io/pb-app/
- 直接看首頁與分頁：https://strongp8888.github.io/pb-app/course

## 先知道

- 這是 App 的網頁版。資料只放在瀏覽器的記憶體裡，重新整理就會清空。
- 錄影這類手機上才有的功能，網頁版不能用。
- 等級與標準都是草案，待教練確認；是 App 的建議等級，不是官方認證。

## 這個 repo 放什麼

只有打包後的網頁檔，不是原始碼。不要直接改這裡的檔案；要更新就重新打包，再整批換掉。

目前這一版：2026-12-20，原始碼版本 `ccaf572`，加上底部分頁的修正。

## 怎麼重新打包

在原始碼的 `app/` 裡：

1. `app.json` 暫時把 `web.output` 改成 `"static"`，`experiments` 加 `"baseUrl": "/pb-app"`。打包完改回來，不要 commit。
2. `npx expo export --platform web --output-dir <輸出資料夾>`
3. 在輸出資料夾加一個空的 `.nojekyll`，把 `+not-found.html` 複製成 `404.html`。
4. 用輸出資料夾的內容換掉這個 repo 的全部檔案（這份 README 留著），commit，push。

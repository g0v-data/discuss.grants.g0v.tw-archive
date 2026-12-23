# discuss.grants.g0v.tw 靜態封存站

由 discuss.grants.g0v.tw(Discourse)資料庫產生的純靜態網站,用來在**關閉原站**後，
保留公開討論內容，並接手 grants.g0v.tw 專案頁的留言顯示。可直接放上 GitHub Pages。

產生日期：2026-12-23

## 包含什麼（只收公開內容）

- 7 個**公開看板**（`read_restricted = false`）：最新消息、獎助金一般討論、2017 春季、
  2017 秋季、2018 獎助金、2019 獎助金、未分類
- 312 個主題、1,538 篇留言（只取 `archetype=regular`、`visible=true`、未刪除、
  `post_type=1`、未隱藏）
- 495 張上傳圖片（`uploads/`，沿用原路徑，連結不會壞）

## 刻意排除什麼（隱私）

- 🔒 6 個**受限看板**（Staff、Lounge、提案人討論區、評選討論區…）
- 1,060 封**站內私訊**（其中僅 22 串有真人討論，已另外匯出成 docx 封存，
  不放進公開站）
- 已刪除／隱藏的主題與留言
- 使用者 email、密碼雜湊、IP 等個資一律未匯出；頭像改以文字字母呈現

## 目錄結構

```
index.html            首頁（看板列表 + 最新主題）
c-<id>.html           看板頁（主題列表）
t-<id>.html           主題頁（完整討論串）
comments/<pid>.html   單一提案的留言片段，供 grants.g0v.tw 嵌入
comments/index.json   提案 id → 留言檔 對照表
uploads/              圖片附件（原站相同路徑）
site.css              樣式
```

`<pid>` = grants.g0v.tw 專案 id，取自原 Discourse embedding 的 `embed_url`
（`https://grants.g0v.tw/projects/<pid>`）。共 255 個提案有對應留言檔。

## 本機預覽

```bash
cd discuss-static-site
python3 -m http.server 8899
# 瀏覽 http://127.0.0.1:8899/
```

## 部署到 GitHub Pages

```bash
cd discuss-static-site
git init && git add . && git commit -m "Static archive of discuss.grants.g0v.tw"
git branch -M main
git remote add origin git@github.com:g0v/<repo>.git
git push -u origin main
```

在 repo 的 Settings → Pages 選 `main` branch、根目錄即可。
若要掛自訂網域（例如沿用 discuss.grants.g0v.tw 讓舊連結不失效），在 Pages 設定
Custom domain 並加一個 `CNAME` 檔。

> 注意：整個 `uploads/` 約 118MB。若要縮小 repo，可只保留 `uploads/default/original/`
> 並在 HTML 移除 `optimized` 的 srcset；目前為求保真兩者都收。

## 接手 grants.g0v.tw 的留言（grantdash）

原本 grants.g0v.tw 專案頁是用 Discourse 的 `embed.js` 載入 iframe：
`discuss.grants.g0v.tw/embed/comments?embed_url=<專案網址>`。
關站後改成直接嵌入本站的靜態留言片段即可。

在 grantdash 前端（`public/js/discourse.js` / `client/app/views/Project/Full.js`，
就是現在呼叫 `DiscourseEmbed` 的地方），改為插入一個 iframe：

```html
<iframe src="https://<pages-domain>/comments/<project_id>.html"
        style="width:100%;border:0" loading="lazy"></iframe>
```

`<project_id>` 就是前端已有的專案 `_id`。若該 id 不在 `comments/index.json` 裡，
表示當年該提案沒有留言，可不顯示留言區。

## 原站漏洞狀態（供交接記錄）

- 被回報的備份下載漏洞（Rack::Sendfile 信任 client 傳入的 `X-Sendfile-Type` /
  `X-Accel-Mapping`）已先以 `chmod 600` 封住備份檔、阻斷公開下載並驗證關閉。
- 五份既有備份應視為**已外洩**，內含 email／密碼雜湊／API key／SSO secret，
  建議輪替 secret、評估個資通知。
- 根因修補（在最前端 nginx 清空上述兩個 header）尚未施作；若原站短期內不關機，
  建議補上。關站後此風險即消失。

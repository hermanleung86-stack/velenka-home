# VELENKA Home（GitHub 同步版）

Muse 最新版首頁文字檔，供 Grok 直接 pull 更新，唔使再傳 zip。

## 內容

- `public/home/index.html` — 完整靜態首頁（最新版：14 個劇本，含貴族系列《三日之內》；五角色身份；OG 分享預覽已加）
- `src/routes/home.tsx` — `/home` 入口，redirect 去 `/home/index.html`。若 Grok 直接 serve `public/home/index.html` 於 `/home`，可刪此檔避免衝突
- `ASSETS.md` — 圖片清單

## 圖片（重要）

圖片係 binary，GitHub 連接器推唔到，**不在呢個 repo 內**。`index.html` 以 `/home/assets/<檔名>` 引用共 136 張圖（清單見 `ASSETS.md`）。部署時必須另外將圖片放去 Grok 項目 `public/home/assets/`，否則全部缺圖。

## 部署（俾 Grok）

1. 先備份／export 最新 Grok 項目，唔好用舊 snapshot 覆蓋 live。
2. 將 `public/home/index.html` 放入項目 `public/home/`，圖片放入 `public/home/assets/`。
3. 將 `src/routes/home.tsx` 放入項目 `src/routes/`（如 Grok 已直接 serve 靜態 `/home` 則刪走）。
4. **唔好加 `/main`，唔好改市民檔案室、登入 callback 同舊連結。**
5. 部署後驗證 `velenka.xyz/home` 開到、圖片齊、劇本頁有 14 個劇本。

## 未完成

- WhatsApp 預約掣仍係「號碼即將公布」佔位，等號碼。
- 怪談投稿係前端 demo，未接後台審批。

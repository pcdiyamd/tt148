# 只想要記錄

個人 blog，Astro + [Firefly](https://github.com/CuteLeaf/Firefly) 主題，部署在 Cloudflare Pages：https://tt148.pages.dev

## 本機開發

需要 Node 24（見 `.nvmrc`）與 pnpm 12.23.0。

```bash
pnpm install   # 安裝套件
pnpm dev       # 本機預覽（http://localhost:4321）
pnpm build     # 建置正式版到 dist/
```

## 文章

文章放在 `src/content/posts/`，一篇一個 `.md` 檔，或一個資料夾放 `index.md`＋圖片。
站台設定在 `src/config/`（站名、個人資料、導覽列等）。

## 授權

主題程式碼依原專案 [LICENSE](LICENSE)；文章內容採 CC BY-NC-SA 4.0。

---
title: 預覽草稿功能更改編輯流程
published: 2026-12-30
updated: 2026-12-30
description: Sveltia 的 Astro 即時預覽外掛是 12/28 才發布的新功能（v0.1.1），但目前用在 firefly 上建置驗證失敗，暫時先改用 Sveltia 的編輯流程（Editorial Workflow）
image: ./Gemini_Generated_Image_220dbcd7dfee6bdb.jpeg
category: blog
tags:
  - astro
  - Sveltia CMS
draft: false
pinned: false
---

改用 Sveltia 的**編輯流程（Editorial Workflow）**：存草稿時它會開一個分支和 Pull Request，Cloudflare 自動建置該分支的預覽站，後台裡會直接出現預覽連結，點開就是網站實際版面。缺點是每次存檔要等約 1 分鐘建置、不是邊打字邊預覽，而且你的 token 要多加一個 Pull requests 權限。按「發布」才會合併上線，流程反而更像正式 CMS。

目前將草稿按鈕移除，文章第一次儲存即為草稿狀態，需要再點一次發佈才會上線。

如果有修改文章，先儲存草稿一次才能再發佈

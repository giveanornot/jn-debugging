---
title: IndiePing 反向連結通知指向 localhost
description: NewsBlur 顯示 localhost:1313 時，比對閱讀器、IndiePing 與原站 RSS，找出 Hugo 預覽網址如何變成重複通知。
date: 2026-12-01
category: indieping
tags:
  - indieping
  - newsblur
  - rss
  - hugo
status: investigating
system: indieping
severity: low
aliases:
  - RSS link points to localhost
  - Hugo localhost 1313 RSS
  - NewsBlur 文章網址是 localhost
---

## 快速結論

原站的公開 RSS 可以正常讀取，但 item 的 `<link>` 仍是 Hugo 本機預覽網址。IndiePing 按來源及文章 URL 收錄，已有正式網址時，預覽網址會成為另一筆反向連結通知。

## 症狀

NewsBlur 在 IndiePing 的反向連結訂閱裡顯示一筆新通知，文章網址是 `http://localhost:1313/p/example-post/`。同一篇文章的正式網址仍可開啟。受影響的是該來源的文章連結和通知，合成 Feed 本身仍可讀取。

## 排查

1. 從 NewsBlur 的文章永久連結查出所屬 Feed，記下 Feed URL。取得該 Feed 的原始 XML，按文章標題或 GUID 核對 item 的 `<link>`。
2. 在 IndiePing 用文章路徑找出來源站、原站 RSS 與曾收錄的網址。若同站已有兩筆文章，比對 `published_at`、`content_source` 和反向連結的 `first_seen_at`。
3. 直接讀原站 RSS，分別核對 channel 的 `<link>` 與對應 item 的 `<link>`、`<guid>`。再從已確認的正式網址讀取文章 HTML，查看 `<link rel="canonical">`。有完整的 item URL 時，可直接判定原站送出了什麼。若 item 使用相對路徑，再檢查 channel link 是否把它解析到本機。

資料庫可用唯讀模式查詢。將範例路徑改成已知文章路徑。

```sql
SELECT b.domain, b.rss_url, p.url, p.published_at, p.content_source,
       l.target_url, l.first_seen_at
FROM posts AS p
JOIN blogs AS b ON b.id = p.blog_id
LEFT JOIN links AS l ON l.post_id = p.id
WHERE p.url LIKE '%/p/example-post/%';
```

## 根因

本次核對時，原站 RSS 的 channel link、item link、GUID 和正式文章 HTML 的 canonical 都含 `localhost:1313`。IndiePing 已有一筆使用正式網址的文章，重掃時又為不同的 URL 建立一筆反向連結。IndiePing 輸出的 RSS 與 NewsBlur 保存的文章永久連結都保留了原站提供的 URL。實際的部署指令未確認。

## 修正與驗證

原站維護者可用正式 `baseURL` 重新建置與部署 Hugo 產物。部署後從公開網路重新讀取 RSS 原文和文章 HTML，確認 channel link、item link、canonical 都指向正式站，並確認文章連結實際回 200。若 RSS 用永久網址作 GUID，也要檢查該值。

正式文章回 200、原站 RSS 帶本機網址、IndiePing 重複收錄與 NewsBlur 收到錯誤連結均已查證。外站重新部署及既有重複通知的清理未執行，後續驗收要分別查新掃描結果與閱讀器已保存的通知。[Hugo server 指令](https://gohugo.io/commands/hugo_server/)

## 下次先查

先看閱讀器實際訂閱的 RSS 原文，再核對原站 RSS 的同一筆 item。需要判斷為何發了新通知時，才查聚合器保存的 URL 與首次出現時間。

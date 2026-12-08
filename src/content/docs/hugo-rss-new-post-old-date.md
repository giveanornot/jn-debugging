---
title: Hugo 新文章已上線，RSS 卻排進舊日期
description: 新頁可以開啟但找不到最新 RSS 項目時，從原始 XML 的連結與 pubDate 回查 Hugo front matter，再核對正式部署的 Git 分支。
date: 2026-12-08
category: static-sites
tags:
  - hugo
  - rss
  - cloudflare-pages
  - front-matter
status: fixed
system: hugo
severity: low
aliases:
  - Hugo 新文章沒有出現在 RSS
  - Hugo RSS pubDate 沿用舊日期
  - Cloudflare Pages deployed but RSS not updated
---

## 快速結論

先用文章的永久連結搜尋公開 RSS 全文。若新連結已存在，卻排到較舊的位置，查該項目的 `pubDate`、標題與 `guid`，再回查 Hugo front matter 的 `date`。

## 症狀

新頁面回傳 HTTP 200，RSS 首筆仍是較早發布的文章。用新頁的永久連結搜尋，發現它排在第 11 筆，顯示與上一期相同的日期。正式網域與 Cloudflare Pages 預設網域的 RSS 內容一致。

## 影響範圍

此站的 RSS 模板用 Hugo 的 `.Date` 排序並輸出 `pubDate`。定期更新的頁面也用 `.Date` 產生標題日期及 `guid` 的日期後綴。其他 Hugo 站的模板與日期設定可能不同。

## 排查

1. 從網站首頁的 RSS 連結開啟實際 feed。用永久連結找整份 XML 裡的對應項目，記下位置、`title`、`pubDate` 與 `guid`。
2. 若有 Cloudflare Pages 預設網域，比對兩個入口回傳的 RSS。兩份 XML 都有新網址及同一個舊日期時，回查 Hugo 的輸入資料。
3. 到部署分支檢查新舊兩篇文章的 front matter，再檢查 `layouts/rss.xml` 的排序及欄位。此案的新舊文章有相同的 `date`，而模板用 `sort $pages "Date" "desc"` 排序。
4. 修正後若上線結果仍相同，用 `git ls-remote origin refs/heads/master` 檢查遠端分支是否已有修正提交。將 `master` 換成 Cloudflare Pages 設定的正式分支。

## 根因

新增文章時沿用了上一期的 `date`。新永久連結已隨部署上線，但 RSS 依照舊日期排序，並用它產生標題日期、`pubDate` 和 `guid` 後綴。

## 修正

把新文章的 `date` 改成實際發布時間，連同時區寫入 front matter。將修正推到正式部署分支。

```yaml
date: 2026-12-08T16:40:00+08:00
```

## 驗證

補推後，遠端正式分支已指向修正提交。正式網域和 Pages 預設網域的 RSS 內容一致，目標文章是首筆，標題日期、`pubDate` 和 `guid` 日期後綴都已更新。此案已驗證公開 XML，閱讀器的重新抓取時間待個別確認。

## 下次先查

用永久連結搜尋公開 RSS，再核對該筆的日期及排序。若提交修正後兩個入口都還是舊內容，先確認遠端正式分支的提交。

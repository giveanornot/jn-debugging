---
title: Good POSSE 的 ZIP 匯出讓 Hugo 報 date 欄位重複
description: 從 Good POSSE 下載的 ZIP 可以解壓，但 Hugo 會拒絕重複的 YAML date。以實際建置和 manifest 圖片路徑核對備份。
date: 2026-12-04
category: pwa
tags:
  - good-posse
  - hugo
  - yaml
  - zip
  - export
status: fixed
system: static-publisher
severity: medium
aliases:
  - mapping key date already defined
  - Good POSSE 備份匯出
---

## 快速結論

ZIP 完整性檢查通過後，仍要把 `content/` 交給 Hugo 建置。Good POSSE 曾在每篇 Markdown 寫兩次 `date`，導致 Hugo 建置中止。備份的 manifest、Markdown 圖片連結和 ZIP 成員也應由同一個路徑來源產生。

## 症狀

從介面下載 ZIP 並解開，Markdown 和 WebP 都在。Hugo 讀取 Markdown 的 front matter 時中止。

```text
mapping key "date" already defined
```

另外，`.posse/manifest.json` 記下的圖片路徑未指向任何 ZIP 成員。

## 影響範圍

以 ZIP 內的 Markdown 建置 Hugo 網站會失敗。依 manifest 直接讀取媒體的工具會找不到圖片。驗證用的是隔離瀏覽器的本機草稿，未操作正式網站。

## 排查

1. 從 Good POSSE 的短文編輯器建立帶圖草稿，重載後檢查內文與圖片，再用「設定 → 匯出全部貼文」下載 ZIP。
2. 用 `unzip -t` 驗證 ZIP，再比對 `unzip -Z1` 列出的成員與 `.posse/manifest.json` 的 `media[].path`。
3. 把 ZIP 的 `content/` 解開到暫存 Hugo 專案，跑 `hugo --buildDrafts`。保留一份原檔，再在暫存副本只刪掉重複的 `date`，用同一指令重跑。原檔失敗，暫存副本通過。

## 根因

匯出器的 Markdown 模板連續寫入兩個 `date`。同一張圖片的路徑也曾由兩處各自組合。Manifest 寫 `media/<id>/<name>`，ZIP 實際寫在 `content/notes/<slug>/` 或 `content/articles/<slug>/`。

## 修正

- 每篇 front matter 只寫一次 `date`，保留 `lastmod` 與草稿狀態。
- 先決定每個 bundle 的實際媒體路徑。ZIP 寫入與 manifest 共用該值，Markdown 使用對應的 bundle 內相對路徑。同篇同名圖片各自分配檔名，共用圖片則寫到各自的貼文 bundle。

## 驗證

`npm test`、`npm run check`、`npm run build` 皆通過。擴充過的 `npm run verify:draft` 先在舊匯出器重現同一個 Hugo 錯誤，修正後由瀏覽器重新下載 ZIP，確認 manifest 能找到 WebP，並建出含正文與圖片的 Hugo 草稿頁。此修正已在本機驗證。

另有兩種獨立情境仍待處理。兩篇同 slug 的草稿可能共用 ZIP 路徑。已知資料缺少媒體時，匯出可能仍成功但圖片缺檔。

## 下次先查

先用本次 UI 下載的 ZIP 重跑 Hugo 建置，並檢查 manifest 的媒體成員。排查多篇備份時，再比對 manifest 的貼文數、不同的 Markdown 成員數和實際媒體檔案。

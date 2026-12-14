---
title: Hugo 模組升級後仍載入舊版 _vendor
description: 用 hugo mod graph 和 _vendor/modules.txt 查出實際載入的版本，再重新產生 vendor 並驗證本機預覽。
date: 2026-12-14
category: static-sites
tags:
  - hugo
  - hugo-modules
  - hugo-theme-stack
status: fixed
system: Hugo
severity: low
aliases:
  - Hugo _vendor overrides go.mod
  - Hugo mod graph +vendor
  - Hugo 主題升級後仍用舊版
---

## 快速結論

升級 Hugo 模組後，先用 `hugo mod graph` 看實際載入的版本。若結果帶 `+vendor`，且版本比 `go.mod` 舊，請重新產生 `_vendor`，再重開預覽。

## 症狀

本機 `go.mod` 已指定 Hugo Stack `v4.0.4`，但 `hugo server -D` 仍從 `_vendor` 印出舊版的 Sass `DEPRECATED [global-builtin]` 警告。乾淨副本用同一版 Dart Sass 建置沒有這些警告。

## 排查

```sh
grep hugo-theme-stack go.mod _vendor/modules.txt
hugo mod graph
hugo mod graph --ignoreVendorPaths 'github.com/CaiJimmy/hugo-theme-stack/v4'
```

本機的 `modules.txt` 顯示 `v4.0.2`。模組副本的 `breakpoints.scss` 仍呼叫 `map-has-key`，而 `v4.0.4` 已改用 `map.has-key`。

## 根因

Hugo 會從 `_vendor` 載入已 vendoring 的模組。更新 `go.mod` 後，舊副本仍在就可能蓋過新版本。若 Git 忽略 `_vendor`，兩台機器可在同一個 commit 下建出不同版本的主題。[Hugo Modules 文件](https://gohugo.io/hugo-modules/use-modules/#vendor)

## 修正

先確認舊目錄是否有需要保留的客製內容。這次先和乾淨的 `v4.0.2` 副本逐檔比對，再用目前的模組設定在暫存目錄執行 `hugo mod vendor`，確認新版後才替換。

也可以先把舊的 `_vendor` 移到專案外備份，再在專案根目錄執行：

```sh
hugo mod vendor
hugo mod graph
HUGO_USERESOURCECACHEWHEN=never hugo server -D
```

## 驗證

`hugo mod graph` 顯示 `hugo-theme-stack/v4@v4.0.4+vendor`。重開預覽後，舊 Sass 警告消失，首頁、文章和樣式都回 HTTP 200。

## 下次先查

先比對 `go.mod`、`_vendor/modules.txt` 和 `hugo mod graph`。若有效版本正確，只有客製留言樣式編譯失敗，再檢查 [Artalk partial 使用的 Sass 編譯器](/hugo-stack-artalk-lib-sass/)。

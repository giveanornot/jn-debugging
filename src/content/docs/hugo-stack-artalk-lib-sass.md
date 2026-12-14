---
title: Hugo Stack 升級後 Artalk 樣式卡在 map.has-key
description: Hugo extended 的自訂 Artalk partial 沿用 LibSass，遇到 Stack v4.0.4 的 sass:map 會中止建置。
date: 2026-12-14
category: static-sites
tags:
  - hugo
  - hugo-theme-stack
  - artalk
  - dart-sass
status: fixed
system: Hugo
severity: medium
aliases:
  - Artalk toCSS Invalid CSS after map
  - Hugo Stack Dart Sass custom comment partial
  - Hugo LibSass sass map
---

## 快速結論

Stack `v4.0.4` 的 SCSS 使用 `sass:map`。若專案覆寫了 Artalk partial，請在編譯樣式的 `toCSS` 明確指定 `dartsass`，並確認 Hugo 在同一個建置環境找得到 Dart Sass。Artalk 套件可沿用現有版本。

## 症狀

在 Hugo `0.161.1` extended 上升級主題後，渲染含留言區的文章會讓全站建置失敗。錯誤堆疊經過 `comments/provider/artalk.html`，最後指到：

```text
TOCSS: failed to transform "/scss/partials/comments/artalk.scss"
Invalid CSS after "    @if not map": expected expression, was ".has-key($breakpoin"
```

## 排查

用 `hugo mod graph` 確認實際載入新版主題，再用 `hugo env` 確認已偵測到 Dart Sass。這次同一份程式碼在本機 Hugo `0.170.1` 可以產出 CSS，換成部署環境使用的 `0.161.1` extended 才重現。

## 根因

Stack 上游已把主題的 Sass 編譯指定為 Dart Sass，但專案的同名 partial 覆寫了上游模板，仍使用沒有選項的 `toCSS`。在 Hugo `0.161.1` extended，這次建置走到 LibSass，無法解析 `map.has-key`。[Stack v4.0.4 版本說明](https://github.com/CaiJimmy/hugo-theme-stack/releases/tag/v4.0.4)

## 修正

把 `layouts/_partials/comments/provider/artalk.html` 的樣式編譯改成與上游一致：

```text
{{- $style := resources.Get "scss/partials/comments/artalk.scss" | toCSS (dict "transpiler" "dartsass" "silenceDeprecations" (slice "import")) | minify -}}
```

如果 Hugo 回報找不到 `sass` 執行檔，走 [Dart Sass 的 PATH 排查](/hugo-tocss-dart-sass-missing/)。若日誌仍然顯示舊主題的棄用警告，先查 [舊 _vendor 是否蓋過 go.mod](/hugo-module-stale-vendor/)。

## 驗證

用 Hugo `0.161.1` extended 與 Dart Sass `1.108.2` 重跑 `hugo --minify --gc`，全站建置通過。輸出包含首頁樣式、文章引用的 `artalk.min.css` 和原有 Artalk `2.10.1` 載入網址。另以本機預覽確認這兩支 CSS 都回 HTTP 200。部署環境的 Dart Sass 可用性待 Preview 驗證。

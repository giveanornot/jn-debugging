---
title: Hugo Stack 直式封面被裁切
description: 用瀏覽器確認 Stack 封面的 CSS 高度上限，讓照片維持原比例並填滿卡片寬度。
date: 2026-12-14
category: static-sites
tags:
  - Hugo
  - Stack
  - CSS
  - 響應式圖片
status: fixed
system: Hugo
severity: low
aliases:
  - Hugo 封面被裁
  - Stack featured image crop
  - object-fit cover 直式封面
---

## 快速結論

Stack 4.0.2 的封面有半個視窗高的上限。要讓整張直式照片貼齊卡片左右兩邊，在共用封面樣式解除高度上限，讓既有的 `width: 100%` 與 `height: auto` 依原圖比例計算高度。

## 症狀

直式封面的上下被裁掉，原圖可以完整開啟。改用 `object-fit: contain` 且保留限高後，瀏覽器會縮小照片以保留全圖，卡片左右因而留空。首頁的文章卡和文章頁會一起受影響。

## 排查

1. 先核對原圖的寬高和封面實際載入的圖片。案例中的原圖為 720 × 1281。
2. 在瀏覽器開發工具檢查封面的計算樣式。主題提供 `width: 100%`、`height: auto`、`max-height: 50vh` 與 `object-fit: cover`。
3. 比對圖片元素的比例與原圖的比例。1440 × 952 的視窗中，原本的圖片框為 794 × 476，框高正好約等於視窗高度的一半。

## 根因與修正

`max-height: 50vh` 把圖片元素壓成比原圖更寬的矩形。`object-fit: cover` 以寬度填滿該矩形，超出高度的影像因此被裁掉。本站在主題樣式之後載入共用 CSS，針對首頁卡片與文章頁所用的封面解除限高。

~~~css
.article-page .main-article .article-header .article-image img {
  max-height: none;
}
~~~

直式照片滿版後會比原本的封面框高，桌面上可能要往下滑才會看到文章標題。

## 驗證

在首頁和文章頁各以桌面和手機寬度測一次。等圖片載入後，在開發工具選取封面 `img`，執行下列檢查。

~~~js
const image = $0;
const box = image.getBoundingClientRect();
const card = image.closest("article").getBoundingClientRect();
const expectedHeight = box.width * image.naturalHeight / image.naturalWidth;
console.assert(image.naturalWidth > 0, "Image loaded");
console.assert(Math.abs(box.left - card.left) < 1, "Starts at the card edge");
console.assert(Math.abs(box.width - card.width) < 1, "Fills the card width");
console.assert(Math.abs(box.height - expectedHeight) < 1, "Keeps the image ratio");
~~~

Chromium 本機實測，修正後桌面顯示約 794 × 1413，手機顯示約 360 × 641。首頁與文章頁的結果一致。這組檢查同時捕捉版面左右留空與限高造成的裁切。

## 下次先查

從出問題的頁面看瀏覽器算出的 `max-height` 和 `object-fit`。若原始碼已改、計算樣式仍沒變，再檢查瀏覽器載入的 HTML／CSS、建置快取與正式部署來源。

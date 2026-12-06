---
title: CSS 跑馬燈每輪結尾突然跳回起點
description: 用兩個等寬內容組接起 translateX(-50%) 的 CSS 跑馬燈，並在瀏覽器量測重播前後的位置。
date: 2026-12-06
category: html
tags:
  - css
  - animation
  - hugo
status: fixed
system: CSS
severity: low
aliases:
  - 跑馬燈無縫循環
  - logo 跑馬燈跳回
  - translateX(-50%) marquee jumps
---

## 快速結論

整條軌道以 `translateX(-50%)` 循環時，把內容排成兩個等寬、順序相同的組，並讓軌道依內容展開。每輪移動量等於一整組的寬度，第二組的第一枚會在重播時接上第一組的第一枚。

## 症狀與影響

Hugo 首頁的徽章會向左滑，到每輪末端突然跳回起點。圖片都載入成功，問題出在跑馬燈的視覺銜接。

## 排查

1. 檢查瀏覽器實際渲染的 DOM，確認軌道只有一組 13 枚徽章，沿用了從 `0` 移到 `-50%` 的動畫。
2. 用瀏覽器的動畫物件把播放位置移到循環前後，量測同一枚徽章的水平座標。桌機軌道寬 734 px，重播時跳了約 367 px。390 px 手機視窗內的軌道寬 320 px，跳了約 160 px。

## 根因

`translateX()` 裡的百分比以被移動元素的參考盒寬度計算。這裡的動畫會移動半條軌道。當軌道只有一組內容且寬度受可視範圍限制，重播前後對應到同一組的不同位置。 [W3C CSS Transforms](https://www.w3.org/TR/css-transforms-1/#transform-functions)

## 修正

在軌道內並排兩組相同元素。第二組加上 `aria-hidden="true"`，裡面的重複連結設為 `tabindex="-1"`。把組與組之間的間距納入每組的尾端留白，使兩組寬度都包含同一份間距。以下樣式以實際徽章寬度 88 px 為例。

```css
.marquee-viewport { overflow: hidden; }
.marquee-track {
    display: flex;
    width: max-content;
    animation: marquee-scroll 36s linear infinite;
}
.marquee-group {
    display: flex;
    gap: 10px;
    padding-inline-end: 10px;
}
.marquee-group img {
    display: block;
    width: 88px;
    height: 31px;
    object-fit: contain;
}
@keyframes marquee-scroll {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
}
```

兩組足以覆蓋循環的前提是每組至少與可視範圍等寬。在最寬的版型也檢查這個條件，避免循環接點露出軌道尾端的空白。

## 驗證

Hugo 建置通過。在 Chromium 的桌機和 390 px 手機寬度，兩組各 1274 px，軌道共 2548 px，每輪位移約 1274 px。重播前後各取距接點 0.1 ms 的畫面，比對第二組與第一組的第一枚徽章，相差小於 0.01 px。

在 DevTools Console 可用下面的方式重查。這會暫停預覽中的動畫，重新載入頁面即可恢復播放。

```js
const track = document.querySelector('.marquee-track');
const [first, copy] = track.children;
const [animation] = track.getAnimations();
const { duration } = animation.effect.getComputedTiming();

animation.pause();
animation.currentTime = duration - 0.1;
const before = copy.firstElementChild.getBoundingClientRect().left;
animation.currentTime = duration + 0.1;
const after = first.firstElementChild.getBoundingClientRect().left;

console.log({
    trackWidth: track.offsetWidth,
    groupWidths: [first.offsetWidth, copy.offsetWidth],
    seamDelta: Math.abs(before - after),
});
```

頁面有多條跑馬燈時，把選擇器加上要查的跑馬燈外層 ID。

## 下次先查

先數 DOM 裡有幾組，接著確認動畫位移、兩組寬度與組間距是否相符。桌機和手機各量一次循環接點。

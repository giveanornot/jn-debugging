---
title: Sveltia preSave 找不到待存圖片與 JPEG 被誤判為 PNG
description: Sveltia 0.253.1 自訂欄位在 preSave 讀取新圖片時，須分清最終路徑、編輯中資產與沒有 MIME 前綴的 Base64。
date: 2026-10-28
tags:
  - sveltia
  - cms
  - image
  - base64
status: fixed
system: sveltia-cms
severity: medium
aliases:
  - Sveltia getAsset pending upload
  - Sveltia toBase64 JPEG MIME
  - Sveltia preSave image final path
  - /web/sveltia-presave-pending-image-base64/
category: static-sites
---

## 快速結論

在 Sveltia CMS 0.253.1 的隔離 Test backend 中，`preSave` 事件的圖片欄位已是最終儲存路徑，但新上傳圖片仍須由自訂欄位的 live entry 與 `getAsset()` 取得。拿事件中的最終路徑讀 pending upload，無法可靠取得剛確認的原圖。

取得資產後也不要假設 `toBase64()` 一定包含 `data:image/...;base64,` 前綴。本次實測 JPEG 回傳無 MIME 的 Base64，若統一補 PNG 前綴，伺服器會因宣告格式與檔案內容不符而拒收。改成依已支援格式的檔頭辨識，再建立正確 data URL。

## 症狀

- 圖卡可以預覽，儲存時卻無法取得新上傳的照片。
- 合成 PNG 測試通過，改用真正 JPEG 後出現「照片格式或大小不符」。
- 文字、UUID 與日期正確，問題集中在原圖讀取與傳輸。

## 影響範圍

本案為 Sveltia 0.253.1 自訂 field、`preSave` 與本機 Markdown 保存服務的接線。修正已在桌面瀏覽器驗證；不代表其他版本、正式 Git backend 或手機上傳都已驗收。

## 排查

1. 比較自訂欄位預覽時的 entry 與 `preSave` 事件 entry，確認事件資料中的 image 已改成最終路徑。
2. 保留已確認預覽對應的 live field instance，由其最新 entry 取得待存圖片，再用該欄位的 `getAsset()` 解析。
3. 以 PNG 完成預覽、確認與儲存後，換真正 JPEG 重跑相同流程；發現只在 JPEG 被拒收。
4. 檢查 `toBase64()` 的回傳形狀與解碼後檔頭，確認失敗資料是 JPEG bytes 配上 PNG MIME。

不要把原圖或完整 Base64 寫進診斷 log；只需格式、長度與雜湊等必要證據。

## 根因

兩個假設不成立：事件的最終圖片路徑等同尚未提交資產的查詢鍵，以及 Base64 字串能直接當成 PNG data URL。前者混用了事件資料與編輯中資產的生命週期，後者丟失了原圖格式。

## 修正

在自訂欄位接線層，以事件資料提供正文等待存內容，以 live entry 的 image 查詢 pending asset；再比較完整來源是否仍等於已確認快照，異動就要求重新產圖確認。

```js
const live = entryData(field.props.entry);
const asset = await field.props.getAsset(live.image);
const encoded = await asset.toBase64();
const bytes = encoded.startsWith('data:')
  ? encoded.split(',', 2)[1]
  : encoded;
const signature = atob(bytes.slice(0, 16));
const mime = signature.startsWith('\xff\xd8') ? 'image/jpeg'
  : signature.startsWith('\x89PNG') ? 'image/png' : '';
if (!mime) throw Error('照片支援 PNG／JPEG');
const original = `data:${mime};base64,${bytes}`;
```

這是本案只允許 PNG／JPEG 的最小格式分流；伺服器仍要驗證實際檔案、大小及雜湊，不能把幾個前綴 bytes 當完整圖片驗證。

## 驗證

- 桌面瀏覽器以合成 PNG 與既有真正 JPEG 跑過生成圖卡、確認與儲存；保存的原圖 bytes 與來源一致。
- 改動文字後，舊圖卡確認失效；同篇 UUID 與日期維持穩定。
- 整體原型 20 個 Python 測試及 3 個 renderer 測試通過；這些測試涵蓋保存、重試與圖卡完整性，不能代替上述瀏覽器資產流程。
- 服務重啟後可由隔離 Markdown 載回內容與圖片。
- 尚未驗證手機實機、EXIF 處理或正式 Git／社群發送。Test backend 的 OPFS 僅作編輯暫存，本機磁碟先寫入、OPFS 後寫入並非跨儲存交易。

## 下次先查

先比對事件 image 與 live image 的用途，再查 `getAsset()` 是否真正取得 bytes；若 PNG 正常而 JPEG 被拒，檢查 data URL 的 MIME 是否與檔頭相符。不要只比較路徑字串或只測一種合成圖片。

---
title: Oh My Pi 外掛丟錯後模型請求仍送出
description: Oh My Pi 的 provider 請求前外掛失敗不一定阻止請求；用隔離的模擬服務驗證拒絕、fallback 與額外防線。
date: 2026-12-30
category: agents
tags:
  - oh-my-pi
  - model-fallback
  - extension
status: investigating
system: oh-my-pi
severity: medium
---

## 快速結論

在 Oh My Pi 18.4.2 的隔離測試中，`before_provider_request` handler 丟出例外後，OMP 回報 `extension_error`，但模擬 provider 仍收到請求。不要把單純丟錯當成付費模型的阻擋機制。若只需要暫停自動切換，可先將 `retry.modelFallback` 設為 `false`。

## 症狀

主模型模擬回傳 HTTP 429 後，自動 fallback 切換模型。拒絕備援的外掛雖顯示錯誤，測試服務仍記錄備援請求。HTTP 429 只是限流模擬，不等同已驗證真實供應商額度耗盡。

## 影響範圍

測試涵蓋 OMP 18.4.2 的 RPC 與 OpenAI-compatible 模擬 provider。不能推定所有版本、所有 provider 或所有外掛事件都有相同行為，也不能只憑 UI 顯示拒絕就認定沒有計費請求。

## 排查

1. 用兩個僅監聽 loopback 的模擬模型，分別記錄主模型與備援請求數，不放真實 API 金鑰。
2. 令主模型回傳 429，觀察 `retry_fallback_applied` 與備援請求；此事件到達時模型已切換。
3. 在 `before_provider_request` 讓 handler 拋出例外。RPC 出現 `extension_error`，備援端仍有請求。
4. 改在拒絕時呼叫 `ctx.abort()`：該模擬路徑的備援請求數為零，session 可結束。這不是外掛未載入或崩潰時的獨立防護。

## 根因

這次觀察到外掛例外被回報後，測試中的 provider 請求仍繼續；未確認上游設計意圖或其他傳輸的行為。

## 修正

無須自動切換時，先在對應執行環境設定：

```yaml
retry:
  modelFallback: false
```

若需要自動切換，應另設預設拒絕的 provider 存取關卡，並讓真實金鑰只供該關卡使用；同意後按 session 放行。關卡未啟動、外掛缺失或確認逾時都要驗證為不送上游。這是架構方向，不代表任意自製代理能阻止同帳號惡意程式或所有旁路。

## 驗證

隔離環境測過：拒絕時 `ctx.abort()` 不送模擬備援；獨立模擬 gateway 對外掛缺失、外掛丟錯、不同 session 與重啟後皆拒絕，明確同意才放行。這些不是付費 API、真實額度重置或正式安全稽核。

## 下次先查

- 區分切換事件發生時模型是否已改變，以及 provider **實際收到幾次**請求。
- 用模擬 429、拒絕、同意、外掛故障及重啟各測一次。
- 確認實際生效的 overlay、provider 與金鑰路徑，再決定是否開啟 fallback。

參考：[OMP 擴充事件](https://github.com/can1357/oh-my-pi/blob/main/docs/extensions.md)、[retry policy](https://github.com/can1357/oh-my-pi/blob/main/docs/non-compaction-retry-policy.md)。

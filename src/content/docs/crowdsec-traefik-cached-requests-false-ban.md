---
title: CrowdSec 誤把正常快取請求當爬蟲，Traefik 多站回 403
description: 對照 Traefik 上游狀態、CrowdSec decision 與實際來源 IP，找出 NewsBlur 快取請求造成的跨站誤封。
date: 2027-01-01
category: proxy
tags:
  - crowdsec
  - traefik
  - newsblur
  - tailscale
  - http-403
status: fixed
system: crowdsec
severity: medium
aliases:
  - CrowdSec http-crawl-non_statics 302 304 false positive
  - Traefik CrowdSec browser 403 after NewsBlur
---

## 快速結論

CrowdSec 的 `crowdsecurity/http-crawl-non_statics` 可以把大量正常的 302／304 回應當成爬蟲行為。同一來源被封鎖後，使用相同 bouncer 的其他站台也可能回 403，即使那些應用本身正常。

本案核對來源、decision 與實際事件後，只解除誤判的單筆決策，並調整該情境不計入重新導向和 304 快取回應；其他偵測與 AppSec 不變。排除這些狀態會降低此情境對相應回應的偵測範圍，必須依實際流量評估，不能直接視為通用安全預設。

## 症狀與影響範圍

瀏覽器存取多個站台時回 403，但代理主機本機測試回 200。Traefik access log 的 `DownstreamStatus` 為 403、`OriginStatus` 為 0，表示這些請求未取得上游回應；還需要確認由哪個中介層拒絕。NewsBlur 的正常頁面請求曾在短時間載入大量資源。

## 排查

1. 以請求時間、hostname、path 和 `DownstreamStatus`／`OriginStatus` 對照代理日誌；不要只用本機 200 推論使用者來源正常。
2. 查看 CrowdSec decision 的來源、情境和剩餘時間，再 inspect 對應 alert，確認觸發時的請求、狀態碼與時間窗。日誌可能已輪替，須涵蓋輪替檔。
3. 與使用者連線方式對照實際來源。本案公開出口 IP 不等於 Tailscale 節點 IP；`100.64.0.0/10` 不能僅靠 Python `ipaddress.is_private` 判定為公網。

```sh
# 在 CrowdSec 容器或主機執行；輸出可能含來源 IP，勿直接公開。
cscli decisions list
cscli alerts list
cscli alerts inspect <alert-id>
```

## 根因

一個 Tailscale 用戶在 27 秒內產生 61 筆符合情境的事件。Alert 快取樣本及同時段代理紀錄顯示 NewsBlur 的 `/rss_feeds` 請求含大量正常 302 與 304。該來源被 CrowdSec ban 後，同一 bouncer 保護的其他站台也拒絕它。

## 修正

先保存原情境與設定，確認來源及 decision ID 後，只刪除誤判的那一筆；不要清空所有 decision，也不要以整段 VPN 網段直接跳過所有 WAF。

本案在既有 `http-crawl-non_statics` filter 加入狀態排除，保留原本其他條件：

```yaml
filter: "evt.Meta.log_type in ['http_access-log', 'http_error-log'] && evt.Parsed.static_ressource == 'false' && evt.Parsed.verb in ['GET', 'HEAD'] && !(evt.Meta.http_status in ['301', '302', '303', '304', '307', '308'])"
```

修改 hub 情境會標記為 `tainted`；保存覆寫檔與回復點，升級時重審差異，勿強制更新覆蓋。套用須依環境重啟或重新載入 CrowdSec；fail-closed 設定可能短暫拒絕受保護流量。

## 驗證

- 在無對外網路的隔離容器，以去識別化的 501 筆同時段請求重播：原情境觸發，修改後未觸發。
- 合成 301／302／303／304／307／308 未觸發該情境；大量 200／400／403／404 仍會觸發。這不證明所有正常流量都不會誤判。
- 修改後保留其他既有 decisions，20 條路由狀態與修改前一致。另一個 Tailscale 節點實測受影響站台可連線，使用者也回報 ThinkPad 可以開啟。

## 下次先查

先確認請求是否到上游、真正的來源 IP 和對應 decision，再對照觸發事件是否為正常應用行為；不要因本機測試成功就否定使用者的 403。

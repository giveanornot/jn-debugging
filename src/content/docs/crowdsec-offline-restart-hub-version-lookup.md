---
title: CrowdSec 容器離線重啟時卡在線上版本查詢
description: CrowdSec 1.8.1 的 cscli hub 操作可能查詢版本服務；固定匹配映像的 hub branch 後，以隔離無網容器驗證啟動。
date: 2027-01-01
category: containers
tags:
  - crowdsec
  - docker
  - offline
  - reverse-proxy
status: fixed
system: crowdsec
severity: medium
aliases:
  - crowdsec version.crowdsec.net offline restart
  - cscli unable to retrieve latest crowdsec version
---

## 快速結論

即使 CrowdSec 的設定與 hub 資料已保存在 volume，1.8.1 容器啟動時仍可能因 `cscli` 查詢線上最新版失敗而無法完成初始化。本案將 `cscli.hub_branch` 固定為與映像一致的 `v1.8.1`，並在無對外網路的隔離容器中驗證完整 entrypoint 與 AppSec 啟動。

## 症狀與影響範圍

在隔離無網的容器重啟演練中，入口腳本執行 hub 及 parser 操作時回報：

```text
unable to retrieve latest crowdsec version
lookup version.crowdsec.net: network is unreachable
```

生產環境當時並非因網路故障而離線；問題是在事前演練中發現。若代理對 CrowdSec 故障採 fail-closed，這類啟動失敗可能讓受保護服務回 403。

## 排查與根因

- 確認容器實際執行的 entrypoint、映像版本及 hub、資料 volume，而非只測代理 plugin 的離線啟動。
- 在 Docker `--network none` 的隔離環境，以現有設定的隔離副本與獨立資料庫執行完整 entrypoint，重現線上版本查詢失敗。
- CrowdSec 1.8.1 的 `cscli` 選擇 hub branch 時，若未配置 branch，會查詢 `version.crowdsec.net` 比較目前與最新版本。容器啟動腳本的 hub 管理步驟因此可能受網路影響。

## 修正

先備份設定及 hub volume，核對映像版本與目前應使用的 branch，於 CrowdSec `config.yaml` 設定：

```yaml
cscli:
  output: human
  hub_branch: v1.8.1
```

`v1.8.1` 只對應本案當時固定的映像版本，並非所有安裝都應使用的值。升級映像時須重新核對 branch、hub 內容與自訂情境；本案另有刻意修改、標記 `tainted` 的情境，不能強制 hub upgrade 覆寫。

## 驗證

- 隔離環境採 `--network none`，固定 branch 後完整容器 entrypoint、LAPI 與 AppSec listener 啟動，既有自訂情境未被覆蓋。
- 正式環境的設定先在離線容器執行 `crowdsec -t`，再重啟 CrowdSec；健康檢查通過，20 條代理路由前後狀態一致，其他既有決策保留。
- 此次沒有實際斷開正式主機的網路或重開正式主機；離線結果限於隔離容器及當時保留的設定與資料。

## 下次先查

先讀 entrypoint 中的 `cscli` 操作與第一個錯誤，再核對映像版本、`hub_branch`、hub volume 和必要資料檔。不要只因 plugin 已快取就認定 CrowdSec 本身可離線重啟。

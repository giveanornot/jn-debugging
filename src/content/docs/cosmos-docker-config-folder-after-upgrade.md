---
title: Cosmos v0.24.1 啟動時跑去讀空的設定目錄
description: Cosmos 升級後出現 mkdir /var/lib/cosmos 或只監聽預設 HTTP，檢查實際掛載並設定 COSMOS_CONFIG_FOLDER。
date: 2026-12-02
category: proxy
tags:
  - cosmos
  - docker
  - reverse-proxy
  - configuration
status: fixed
system: cosmos-server
severity: high
aliases:
  - "mkdir /var/lib/cosmos/: read-only file system"
  - COSMOS_CONFIG_FOLDER
  - Cosmos 忽略 /config
related:
  - cosmos-http2-startup-nextproto-race
---

## 快速結論

Cosmos v0.24.1 自訂映像沿用容器內的 `/config` 掛載時，如果日誌顯示它改讀 `/var/lib/cosmos/`，把 `COSMOS_CONFIG_FOLDER: /config/` 設在啟動環境。保留末尾的斜線，這版程式會把檔名直接接在目錄字串後方。

## 症狀與排查

用唯讀 root filesystem 啟動隔離測試容器，新映像在載入原設定前退出。

```text
mkdir /var/lib/cosmos/: read-only file system
```

在測試容器把 `/var/lib/cosmos/` 暫時掛成可寫後，Cosmos 能啟動，但只開預設 HTTP `:80`。原設定期待的 HTTPS `:8443` 沒有啟動，容器裡既有的 `/config` 仍掛著設定。

## 根因

v0.24.1 的初始設定目錄是 `/var/lib/cosmos/`，偵測為容器內執行時才隱含切到 `/config/`。這次實測走到了前者，空目錄導致它使用預設設定。啟動程式優先採用 `COSMOS_CONFIG_FOLDER`，可明確指定原設定位置。 [v0.24.1 啟動程式](https://github.com/azukaar/Cosmos-Server/blob/v0.24.1/src/index.go) · [v0.24.1 預設值](https://github.com/azukaar/Cosmos-Server/blob/v0.24.1/src/utils/utils.go)

## 修正與驗證

在 Compose 對應服務的 `environment` 加這個欄位，沿用原先掛到 `/config` 的持久化目錄。

```yaml
environment:
  COSMOS_CONFIG_FOLDER: /config/
```

先用隔離網路環境、測試 Docker socket 與設定複本連續做 10 次冷啟動，每次以 HTTP/1.1 和 HTTP/2 查 HTTPS 端點，兩種協定均回 200。正式切換後比對實際容器網路與既有掛載，16 條公開路由逐一透過 HTTP/2 回 200。這次沿用原有 HTTP/2 修補，若服務已載入原設定、HTTP/1.1 成功且只有 HTTP/2 斷線，症狀符合另一個案例。 [Cosmos HTTP/2 啟動競態](/cosmos-http2-startup-nextproto-race/)

## 下次先查

對照日誌中的實際設定目錄、`docker inspect` 的掛載目的地，再看 HTTPS listener 和已知路由。測試容器有 PID 或回預設首頁時，仍需核對舊設定確實載入。

---
title: Docker Compose 啟動單一服務時喚醒舊的回復容器
description: 用 Compose labels 和啟動時間辨識被一併啟動的 Redis 或 Elasticsearch，並以容器名稱單獨啟動已建立的應用程式容器。
date: 2026-12-08
category: containers
tags:
  - docker
  - docker-compose
  - postiz
  - rollback
status: fixed
system: docker-compose
severity: medium
aliases:
  - docker compose start starts rollback containers
  - com.docker.compose.service renamed container
  - Compose start Waiting 舊容器
related:
  - postiz-fork-upgrade-responsive-layout
  - cosmos-compose-recreate-duplicate-proxy-network
---

## 快速結論

改名保留的回復容器仍可能帶有原本的 Compose project 和 service labels。如果新版容器已建立，而且正式相依服務健康，直接用 `docker container start <容器名稱>` 啟動指定容器。變更前先列出同專案的運行與停止容器，供排查時比對。

## 症狀

Postiz 升級時，先用 `docker compose up --no-start --no-deps --force-recreate postiz` 建立新版容器，再執行 `docker compose start postiz`。輸出出現舊 Redis 和 Elasticsearch 容器的 `Starting`、`Waiting`，新版 Postiz 仍是 `Created`。原本運行中的 Redis、Elasticsearch 與 Temporal 容器仍在。

## 影響範圍

同一 Compose 專案內，曾透過改名保留的停止容器仍可成為服務候選。若舊容器重新加入與正式服務共用的網路，額外的容器可能影響服務名稱解析或增加資源用量。本次確認三個舊相依容器被帶起，並在啟動新版應用前將它們停回。

## 排查

用實際專案名稱取代 `my-project`，列出停止容器和它們對應的 service labels。

```bash
docker ps -a --filter 'label=com.docker.compose.project=my-project' \
  --format '{{.Names}}\t{{.Status}}\t{{.Label "com.docker.compose.service"}}'
```

用具體容器名稱核對狀態、啟動時間和健康狀態。先看哪些容器在操作前就運行，再辨識本輪剛被帶起的回復副本。

```bash
docker inspect --format \
  '{{.Name}} {{.State.Status}} {{.State.StartedAt}} {{if .State.Health}}{{.State.Health.Status}}{{end}}' \
  app-container redis-active redis-rollback
```

## 根因

`docker compose start <服務>` 以 Compose 服務及其相依關係操作既有容器。這次保留的舊 Redis 和 Elasticsearch 容器雖然改過名稱，仍屬於同一 project 及相依服務，因而被 Compose 選中。前一條建立指令的 `--no-deps` 只影響該次 `up`，後續的 `start` 會重新選擇容器。

## 修正

中止仍在等待的 Compose 啟動指令，重新核對容器狀態，逐名停止本輪額外啟動的舊容器。確認正式相依服務健康後，按名稱直接啟動已建立的新版容器。

```bash
docker container stop redis-rollback elasticsearch-rollback
docker container start app-container
```

如果代理會自動接管新容器，啟動後核對代理所在的網路及公開路由。Cosmos 自動建立新橋接與手動補接舊橋接的處理方式另有實例。 [Cosmos 代理網路排查](/cosmos-compose-recreate-duplicate-proxy-network/)

## 驗證

- 比對容器清單和 `StartedAt`。本次三個回復容器已停回，原本的 Redis、Elasticsearch 與 Temporal 仍運行且健康。
- 核對新版應用容器的映像、重啟次數及公開入口。實例的登入頁、整合清單及貼文查詢均回 HTTP 200。
- 查 Temporal 的目前 poller identity。新版容器的 main 有 workflow 和 activity poller，Plurk 有 activity poller，兩個佇列的 backlog 均為 0。實際發文留待自然排程驗證。

## 下次先查

如果操作只需啟動一個已建立的容器，先核對其名稱、映像與相依服務健康狀態，再使用容器層級的 `start`。以 `docker ps -a` 檢查同 Compose project 內保留的回復副本是否仍帶有相依 service 的 labels。 [Docker Compose start](https://docs.docker.com/reference/cli/docker/compose/start/) · [Docker Compose up](https://docs.docker.com/reference/cli/docker/compose/up/) · [Docker container start](https://docs.docker.com/reference/cli/docker/container/start/)

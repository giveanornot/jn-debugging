---
title: Docker image save 輸出到另一台主機時來源磁碟仍暴跌
description: 大型回復映像經 SSH 壓縮傳送時，來源 Docker daemon 可能先寫暫存，可改用遠端 registry 並驗證 manifest 與 blob。
date: 2026-12-02
category: containers
tags:
  - docker
  - docker-registry
  - disk-space
  - rollback
status: fixed
system: docker
severity: high
aliases:
  - docker save daemon temporary disk
  - docker image save disk full ssh zstd
  - backup rollback image to private registry
---

## 快速結論

空間緊迫時，即使 `docker image save` 將標準輸出送進壓縮程式或 SSH，來源 Docker 主機也可能先為映像匯出寫入暫存。這次中止匯出後空間恢復；將待回復映像 push 到另一台主機的 registry，核對 manifest 與所有 blob 完整後才清理來源。

## 症狀與排查

輸出端沒有在來源主機留下 tar，來源檔案系統仍從約 2 GiB 降到約 482 MiB，當時接收端還沒收到映像內容。取消該次 `docker image save` 後，來源空間回到約 2 GiB，這組變化與 Docker daemon 的匯出暫存相符。本次使用 Docker Engine 29.10.1 的傳統映像儲存路徑，其他映像儲存後端仍應實測。

```sh
docker info --format '{{.DockerRootDir}} {{.Driver}}'
df -h
docker system df
```

用 `df -h <DockerRootDir>` 確認 Docker 實際用到的檔案系統，必要時也觀察 daemon 設定的暫存位置。Docker 文件說明輸出可以寫到標準輸出，來源空間的行為則是本案測得。 [Docker image save 文件](https://docs.docker.com/reference/cli/docker/image/save/)

## 修正

1. 在有容量的另一台主機建立暫用 registry，用持久化目錄保存資料。使用 SSH 轉送時，兩端都只綁 loopback。若必須對網路開放，使用既有具 TLS 和驗證的私人 registry。
2. 記錄來源 image ID（config digest）、平台和 tag。為來源映像加上該 registry 的 tag，執行 `docker push`，記錄回傳的 manifest digest。監控兩台主機的實際可用空間。
3. 在接收端用 digest 取得 manifest，確認 manifest 內容的 SHA-256 和來源 push 的 digest 相同。比對 manifest 的 config digest 與保留的來源 image ID。逐一讀取 config 和 layer blob 驗證大小與 SHA-256；若回傳 image index，逐一核對要保存的平台 manifest。 [Distribution Registry HTTP API V2](https://distribution.github.io/distribution/spec/api/)
4. 一起記錄資料位置、registry 啟動方式和 pull 目標。容器設定、可寫層、掛載資料與資料庫應分開備份。留下回復點並確認可存取後再處理來源的指定映像。若可用空間允許，在隔離主機以 digest 試 pull 並比對 image ID。

## 驗證

這次 registry 的 manifest digest 與 push 回傳值一致，config 對應原 image ID，14 個 blob 的 SHA-256 與大小全部相符。保留 registry 資料並停止暫用服務。此階段驗證到映像封存完整，還原是否能啟動應搭配該版本的容器設定與資料備份另驗。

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
  - Docker build cache shared space
  - archive stopped container writable layer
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

## 更新前回收舊映像的空間

如果空間是在拉新版映像時下降，先看哪份資料真的佔用這個檔案系統。用下列命令交叉比對。一次維護中，BuildKit 回報約 3.6 GB 可回收，其中只有約 11 MB 是獨佔資料。其餘與映像共用，單清建置快取只能清掉對應的快取紀錄。要估算移除舊映像的效益，可由 `UNIQUE SIZE` 選候選，實際回收量以 `df` 前後差為準。 [Docker 磁碟用量](https://docs.docker.com/reference/cli/docker/system/df/) · [BuildKit 快取用量](https://docs.docker.com/reference/cli/docker/buildx/du/)

```sh
docker system df -v
docker buildx du
docker ps -a --filter ancestor=OLD_IMAGE_ID
docker diff STOPPED_CONTAINER
```

1. 確認要移除的容器已停止，並逐一核對引用同一 image ID 的執行中與已停止容器、全部 tag，以及掛載資料。保留可立即切回的上一版。
2. 若舊容器的可寫層有需要保留的變更，先用 `docker commit` 封存該停用容器，再將產出的映像推到另一台主機的私人 registry。此時 manifest 的 config digest 應核對剛產生的 image ID。另將容器的 `docker inspect` 輸出存到有限制存取權的備份位置，以便還原掛載、網路與啟動參數。掛載檔案和資料庫仍要保留或單獨備份。 [Docker container commit 文件](https://docs.docker.com/reference/cli/docker/container/commit/)
3. 逐一校驗 manifest、config 和 layer blob，再核對備份的容器設定。只移除已確認的停用容器與舊映像 tag，保留 volumes。重讀 `df`、確認現行服務健康後再重跑更新。

一次後續維護中，三份舊回復映像連同可寫層已逐一驗證並存到離機 registry。移除原副本及可重建的舊工具鏈後，兩台來源主機共增加約 5.6 GiB 可用空間。前一次因空間不足中止的更新得以完成，新版 HTTP 入口與既有整合設定均已核對。三份舊容器的實際還原啟動未在這次維護中演練。

## `overlay2` 比映像用量大時

`docker system df` 的映像大小、可寫層和 BuildKit 快取不能直接與 `du` 的已配置磁碟區塊相加：圖層可能共用，單位和統計範圍也不同。一次排查中，Docker 根目錄約 47 GiB，其中 `overlay2` 約 43 GiB；容器目錄約 3.7 GiB，大部分是目前與輪替的日誌。先確認儲存驅動與實際掛載，再分別查看目錄、映像、容器和快取：

```sh
docker info --format '{{.DockerRootDir}} {{.Driver}}'
findmnt -T /var/lib/docker
sudo du -xhd1 /var/lib/docker | sort -h
sudo du -xhd1 /var/lib/docker/overlay2 | sort -h | tail -30
docker system df -v
docker buildx du
```

這組路徑只適用於實際使用 `/var/lib/docker` 和 `overlay2` 的主機。`du` 掃描大目錄可能耗時，也可能造成額外磁碟負載。容器日誌由 Docker 管理，不應直接修改其檔案；要調整既有容器的輪替設定，需按各服務的部署流程重建並驗證。 [Docker JSON 日誌驅動](https://docs.docker.com/engine/logging/drivers/json-file/)

可把映像的 RootFS chain ID 對照 Docker layerdb 的 cache ID，再結合容器 `GraphDriver` 資訊，將可識別的圖層歸類為執行中映像、僅舊容器使用的映像、無容器引用的映像和容器可寫層。共用層只計一次。若某個圖層沒有直接對應，這只能稱為「尚未歸屬」，不能推定是孤兒或安全可刪：它仍可能涉及其他 Docker 或建置中繼資料。本案約 5.8 GiB 暫時無法歸屬，因此沒有手動清除。

若要移除可重新取得的舊映像，先核對登錄站指定平台 manifest 的 config digest 是否等於本機 image ID，保存不可變 manifest digest 和容器設定；還要個別檢查掛載、可寫層與日誌。標籤可能改指其他映像，版本名稱一致不代表內容相同。這項檢查只驗證 manifest 和 config 的對應，不能保證所有 blob 日後仍可取回；實際 pull 與服務還原須另外測試。清理完成後，以 `df` 量實際差額並核對現行服務。

---
title: Beszel 容器看不到 systemd 服務：AppArmor 擋住 D-Bus
description: Beszel agent 已掛載 system D-Bus socket，但服務清單空白時，從 AppArmor 日誌辨識拒絕並以低權限原生 agent 補足。
date: 2026-12-31
category: containers
tags:
  - beszel
  - docker
  - systemd
  - apparmor
  - dbus
status: fixed
system: Beszel
severity: medium
aliases:
  - Beszel systemd services missing
  - docker-default dbus Hello denied
---

## 快速結論

Beszel Docker agent 已掛載 system D-Bus socket、容器仍正常運作，不代表能讀取 systemd。若核心稽核日誌出現 `apparmor="DENIED"`、`dbus_method_call` 和 `label="docker-default"`，先確認容器的 AppArmor 政策；本例以同主機的低權限原生 agent 收集 systemd，Docker agent 繼續收集容器資料，未停用 AppArmor。

## 症狀

- 主機資源與 Docker 容器資料正常，systemd 服務清單卻空白。
- 同一個 Compose 設定在不同主機可能有不同結果；`docker ps` 正常不能證明 D-Bus 授權成功。
- 在兩台受影響主機的核心日誌看到：

```text
apparmor="DENIED" operation="dbus_method_call" bus="system" member="Hello" label="docker-default"
```

## 影響範圍

受影響的是監控資料收集；上述證據不表示被監控服務已停止。系統 D-Bus 與 Docker socket 都是高權限介面，socket 掛載成 `:ro` 不會把 API 操作變成唯讀。

## 排查

1. 比對主機上的 systemd 服務與 Beszel 的服務數量，確認確有缺口。
2. 確認容器掛載 `/var/run/dbus/system_bus_socket`，並檢查執行中的 AppArmor profile。
3. 查核心日誌是否有相同時段的拒絕；不要只依 agent 應用程式日誌判斷。

```bash
docker inspect beszel-agent --format '{{.AppArmorProfile}}'
sudo journalctl -k --since '10 minutes ago' --no-pager | grep -i apparmor
```

不同主機即使都使用 `docker-default`，政策與結果也可能不同。本例另一台同設定主機可正常顯示 systemd 服務，不將所有空白都歸因 AppArmor。

## 根因

受影響的兩台主機，其 D-Bus `Hello` 方法呼叫被 AppArmor 政策拒絕。容器可以啟動，但 agent 無法透過該 socket 建立所需的 system bus 連線。

## 修正

保留 Docker agent 的容器統計，移除兩台受阻容器中無效的 D-Bus 掛載，另以固定的低權限系統帳號啟動 Beszel 原生 agent，收集 systemd 服務。兩個 agent 以不同連接埠註冊到 Hub；介面會出現同一主機的兩筆資料來源，不應把資源用量加總。

Beszel 官方也列出 `apparmor:unconfined` 作為排查選項，但它會移除容器的 AppArmor 限制；本例沒有使用。若評估自訂更精確的 profile，需獨立檢查授權範圍及回復方式。

## 驗證

- Docker agent 維持執行並回報容器資料。
- 原生 agent 以低權限帳號連上 system bus，Hub 分別顯示兩台主機的 systemd 服務清單。
- 以清單中的實際服務名稱抽查；系統服務狀態不等於應用程式端到端正常。
- 系統服務與 user-level systemd 是不同 bus。若另外收集使用者服務，應明確標示資料來源並驗證實際服務名稱，不把兩份資料當成不同主機。

## 下次先查

先確認 agent 與 Hub 版本、system D-Bus socket 掛載、主機 systemd 實際服務，再查 AppArmor 稽核日誌；避免直接以 privileged 或 `apparmor:unconfined` 掩蓋問題。

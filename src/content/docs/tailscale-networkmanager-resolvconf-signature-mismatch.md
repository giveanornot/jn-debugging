---
title: Tailscale DNS 無法套用：resolvconf signature mismatch
description: 排查 NetworkManager 與 openresolv 覆寫 DNS，改用同一管理機制並驗證解析。
date: 2026-12-08
category: network
tags:
  - tailscale
  - networkmanager
  - dns
  - resolvconf
status: fixed
system: linux
severity: medium
aliases:
  - resolvconf signature mismatch
---

## 快速結論

當 Tailscale 設定了 DNS，系統卻仍使用 Wi-Fi 的 DNS，檢查 `resolvconf: signature mismatch: /etc/resolv.conf`。本例 NetworkManager 直接寫檔，Tailscale 則呼叫 openresolv；設定 NetworkManager 使用 `resolvconf`，再檢查兩者的解析及健康狀態。

## 症狀

`tailscale status` 出現：

```text
resolvconf: signature mismatch: /etc/resolv.conf
resolvconf: run `resolvconf -u` to update
```

`/etc/resolv.conf` 顯示由 NetworkManager 產生，nameserver 是 Wi-Fi 提供的 DNS，而非 Tailscale 的 `100.100.100.100`。一般上網可能仍正常，但無法依預期使用 tailnet 指定的 DNS 或 MagicDNS。

## 排查

```bash
cat /etc/resolv.conf
tailscale status
tailscale dns status
NetworkManager --print-config
journalctl -u NetworkManager -b | grep -iE 'unknown key|dns-mgr|resolvconf'
resolvconf -l
```

本例日誌顯示 NetworkManager 使用 `rc-manager=symlink`，且設定檔中的 `[Main]`、`dns=done` 被忽略。區段與值要使用有效拼寫：`[main]`、`dns=default`。根據檔案及日誌可確認管理方式衝突，但無法單憑這些證據確認最初是哪個操作覆寫檔案。

變更前先直接查詢 tailnet 中設定的上游 DNS，確認目前網路可經路由到達；私人 IP 與域名依自己的環境替換：

```bash
dig @<tailnet-dns-upstream> example.com +time=2 +tries=1
dig @100.100.100.100 example.com +time=2 +tries=1
```

## 修正

以下適用已安裝 openresolv、且 Tailscale 配置為使用 tailnet DNS 的環境。先檢查現有 NetworkManager drop-in 與 DNS 管理方式，避免覆蓋系統另有用途的設定。修正無效設定後，以獨立 drop-in 指定雙方共用 `resolvconf`：

```ini
# /etc/NetworkManager/conf.d/90-resolvconf.conf
[main]
dns=default
rc-manager=resolvconf
```

```bash
sudo systemctl reload NetworkManager
sudo resolvconf -u
```

若 Tailscale 仍顯示先前的錯誤，可重新切換 DNS 接管；切換期間解析可能短暫中斷：

```bash
sudo tailscale set --accept-dns=false && sudo tailscale set --accept-dns=true
```

這不是所有 Linux DNS 架構的通用修法；使用 systemd-resolved 的環境應先檢查其整合設定。參考 [Tailscale Linux DNS 文件](https://tailscale.com/docs/reference/linux-dns)與 [NetworkManager 設定文件](https://networkmanager.dev/docs/api/1.48/NetworkManager.conf.html)。

## 驗證

```bash
NetworkManager --print-config
journalctl -u NetworkManager --since '5 minutes ago' | grep -iE 'dns-mgr|unknown key'
cat /etc/resolv.conf
tailscale status
dig example.com +time=2 +tries=1
getent hosts <tailnet-device>.<tailnet>.ts.net
```

本例 NetworkManager 重載後顯示 `rc-manager=resolvconf`，系統查詢走 `100.100.100.100`，一般網域及 MagicDNS 成功，Tailscale 健康錯誤清除。手動觸發 `nmcli general reload dns-rc` 後仍正常；切換 Wi-Fi 和重開機尚未驗證。若停用 Tailscale 或無法連到私有上游，應另驗符合需求的 DNS 回復行為。

## 下次先查

比對 `/etc/resolv.conf`、`tailscale status`、`NetworkManager --print-config` 與日誌中的 `dns-mgr`，再檢查實際 DNS 上游可達性；不要直接把設定檔鎖成不可寫。

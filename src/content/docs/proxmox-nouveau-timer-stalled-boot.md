---
title: Proxmox 升級後開機卡在 nouveau timer stalled
description: 以 GRUB 暫時停載 nouveau 排除 Proxmox 升級後卡住，再驗證永久開機參數。
date: 2026-12-21
category: session
tags:
  - proxmox
  - nouveau
  - grub
  - linux
status: fixed
system: Proxmox VE
severity: high
aliases:
  - nouveau timer stalled
---

## 快速結論

PVE 9 升級後若本機畫面卡在 `nouveau timer stalled`，可先在 GRUB 暫時加入 `module_blacklist=nouveau` 測試。本例停載後成功開機，再將參數寫入 GRUB，重開確認生效。這是針對該機器的緩解；未確認驅動卡住的底層原因。

## 症狀與影響

升級後主機無法正常開機，本機畫面出現 `nouveau timer stalled`。節點上的客體與叢集服務會受影響。停載 nouveau 可能影響依賴該驅動的顯示或 GPU 工作，先確認是否需要它，並保留實體主控台與回復路徑。

## 排查與修正

1. 在本機 GRUB 開機選單編輯當次 Linux 核心命令列，加上 `module_blacklist=nouveau` 後開機。這是一次性測試。
2. 能順利開機後，先備份 `/etc/default/grub`，並確認實際使用 GRUB；在 `GRUB_CMDLINE_LINUX_DEFAULT` **原有值內追加** `module_blacklist=nouveau`，保留其他參數。
3. 執行 `update-grub`，確認產生的 GRUB 設定包含該參數。安排適當的維護時間重開，並保留本機主控台以便回復。

此作法適用 GRUB；使用 systemd-boot 時，設定位置和更新程序不同，參見 [Proxmox 管理指南](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf)。Linux 文件說明 [`module_blacklist` 核心參數](https://docs.kernel.org/admin-guide/kernel-parameters.html)。

## 驗證

本例在 PVE 9.3.1、核心 `7.0.14-35-pve`，使用永久設定重開成功。檢查：

```sh
uname -r
cat /proc/cmdline
pvecm status
systemctl --failed
```

`/proc/cmdline` 包含 `module_blacklist=nouveau`，叢集恢復 quorum，預期客體程序啟動。客體狀態為 running 仍不代表應用程式可用，須另查服務入口。

## 下次先查

確認本機畫面與開機訊息、啟動載入器，以及是否真的需要 nouveau；有相同症狀再用一次性參數測試，勿把此案例當成所有開機卡住的通用解法。

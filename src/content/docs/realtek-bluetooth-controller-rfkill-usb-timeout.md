---
title: Realtek 藍牙控制器逾時後開關失效或消失
description: Realtek USB 藍牙控制器出現 HCI 逾時與 rfkill 封鎖時，區分控制器故障、桌面小程式狀態及裝置配對錯誤。
date: 2026-12-23
category: session
tags:
  - bluetooth
  - realtek
  - bluez
  - rfkill
  - usb
status: investigating
system: Arch Linux
severity: medium
aliases:
  - Bluetooth HCI command timeout -110
  - Bluetooth PowerState off-blocked
  - Realtek bluetooth malformed event after USB reset
---

## 快速結論

藍牙開關無法啟用時，先區分 BlueZ、rfkill 與 USB 控制器。Realtek `0bda:c123` 的一次 HCI 指令逾時後曾自動重置並恢復，另一次手動 USB reset 後卻連續產生 malformed HCI event，直到重新開機後控制器才重新出現。這些是單機觀察，控制器逾時的根因與後續鍵盤配對失敗的因果關係未定。

## 症狀與排查

服務仍在執行不代表控制器可用。先保留目前狀態與核心訊息：

```bash
systemctl status bluetooth --no-pager
bluetoothctl list
bluetoothctl show
rfkill list bluetooth
journalctl -k -b --no-pager | grep -iE 'bluetooth|btusb|usb.*reset'
lsusb
```

本案曾見 `Powered: no`、`PowerState: off-blocked`，rfkill 顯示控制器為 soft blocked，但硬體未封鎖。解除軟體封鎖後，控制器仍因 HCI 指令 `-110` 逾時而無法開啟，BlueZ 同時回報 `Authentication Failed`。後者可能是控制器異常期間的次生錯誤，不能直接當成鍵盤金鑰有問題。

```text
Bluetooth: hci0: command ... tx timeout
Bluetooth: hci0: Resetting usb device.
Failed to set mode: Blocked through rfkill (0x12)
```

若底層 `Powered: yes`、鍵盤已連線，只有 COSMIC 面板顯示異常，另行檢查桌面藍牙小程式；本案重啟小程式後介面恢復，與先前控制器重置的因果未定。

## 恢復與限制

確認使用者沒有刻意關閉藍牙後，可先解除軟體封鎖並重查：

```bash
rfkill unblock bluetooth
bluetoothctl power on
bluetoothctl show
```

確認 USB 裝置 ID 唯一且可接受藍牙暫時斷線後，可考慮對該裝置執行 `usbreset`；下方 ID 僅為本案控制器，先以 `lsusb` 確認，實際權限依環境而定。

```bash
usbreset 0bda:c123
bluetoothctl list
bluetoothctl show
journalctl -k -b --since '2 minutes ago' --no-pager
```

一次定向重置後控制器恢復 `Powered: yes`；後來另一次重置反而造成大量 `Malformed Event`、指令逾時與控制器從 BlueZ 消失，後續 USB reset 未恢復。重新開機後控制器恢復並可與手機連線。不要把 USB reset 當成保證有效或根因修復；如控制器持續報錯，儲存工作並考慮重新開機。

## 驗證與下次先查

重新開機後先確認控制器出現在 `bluetoothctl list`、`Powered: yes`，並檢查新啟動日誌；再以實際周邊驗證配對與輸入。此案例控制器恢復後 ZMK 鍵盤仍因另一筆舊 bond 拒絕配對，須獨立排查；控制器恢復不代表所有裝置已修好。

比較系統更新時間時，記錄**故障發生時執行中的核心版本**與重新開機時間，而非只看目前安裝版本。本案安裝新核心後直到故障發生仍未重新開機，因此不能把初發故障直接歸因於新載入的核心；其他已更新的使用者空間元件仍不能僅憑時間線排除。

---
title: ZMK 藍牙鍵盤從 Linux 休眠喚醒後重連失敗
description: BlueZ 對已配對的 Lily58 回報 Authentication failure 時，核對重連紀錄、重建配對，並檢查 USB 藍牙接收器的喚醒能力。
date: 2026-12-10
category: keyboards
tags:
  - bluez
  - bluetooth
  - zmk
  - lily58
  - suspend
status: investigating
system: Arch Linux
severity: low
aliases:
  - le-connection-abort-by-local
  - org.bluez.Reason.Authentication
  - 藍牙鍵盤休眠後無法重連
  - 藍牙 USB Remote Wakeup
---

## 快速結論

桌機喚醒後，Lily58 曾短暫連線，隨即因藍牙驗證失敗而斷線。清除 ZMK 目前使用的配對設定檔與 BlueZ 舊配對後，重新配對通過一次短時間的 `deep` 休眠測試。鍵盤能否主動喚醒桌機，另由接收器的 USB 喚醒能力決定。

## 症狀

BlueZ 仍列出鍵盤為 `Paired: yes` 和 `Bonded: yes`。手動重連時短暫出現 `Connected: yes`，接著收到以下訊息。

```text
Failed to connect: org.bluez.Error.Failed le-connection-abort-by-local
Disconnected - org.bluez.Reason.Authentication, Connection terminated due to authentication failure
```

## 排查

案例環境為 Arch Linux、BlueZ 5.88、Lily58 和 `0a12:0001` USB 藍牙接收器，桌機使用 `deep` 休眠。核心在辨識接收器時回報 `Unbranded CSR clone detected`。先找出喚醒時間，再核對鍵盤連線訊息。以下 `KEYBOARD_MAC` 請換成 `bluetoothctl devices Paired` 顯示的鍵盤位址。

```bash
cat /sys/power/mem_sleep
journalctl -b -k -g 'PM: suspend|BLUETOOTH HID|Bluetooth: hci'
bluetoothctl info "$KEYBOARD_MAC"
bluetoothctl --timeout 10 connect "$KEYBOARD_MAC"
```

設為信任、以軟體關開藍牙，以及把接收器從 USB 集線器改接到主機 USB 孔，都未消除驗證失敗。BlueZ 的信任設定回復原值。

## 根因

本案可定位到使用舊配對重新連線時的驗證失敗。現有紀錄不足以分辨金鑰是否不同步，或主機藍牙堆疊與接收器在喚醒後的驗證流程出了問題。

## 修正

1. 在 ZMK 切到這台主機使用的藍牙設定檔，執行該鍵盤鍵位上的 `BT_CLR`。
2. 在桌機移除舊配對，掃描並重新配對。沿用掃描看到的位址與名稱確認是同一把鍵盤。

   ```bash
   bluetoothctl remove "$KEYBOARD_MAC"
   bluetoothctl --timeout 15 scan le
   bluetoothctl --timeout 20 pair "$KEYBOARD_MAC"
   bluetoothctl info "$KEYBOARD_MAC"
   ```

`BT_CLR` 清除目前選取的藍牙設定檔。按鍵位置依鍵位設定而定。[ZMK 藍牙行為文件](https://zmk.dev/docs/keymaps/behaviors/bluetooth)

## 驗證

重配後 BlueZ 顯示 `Paired: yes`、`Connected: yes`，核心建立藍牙鍵盤輸入裝置。桌機進入約 14 秒的 `deep` 休眠，喚醒後約 1 秒重新建立鍵盤輸入裝置，操作者確認可用藍牙打字。後續過夜又復發，長期穩定性尚未確認。

## 下次先查

若問題是「按藍牙鍵盤能否直接喚醒桌機」，分別確認 BlueZ 的 `WakeAllowed` 與 USB 接收器本身的喚醒能力。先用 `lsusb` 確認接收器的 USB ID，再查設定描述與對應裝置的 `power/wakeup`。以下為本案接收器的查法。

```bash
lsusb -v -d 0a12:0001 | sed -n '/Configuration Descriptor:/,+10p'
readlink -f /sys/class/bluetooth/hci0/device
```

本案的 Lily58 有 `WakeAllowed: yes`。接收器的 USB 描述為 `bmAttributes 0xc0`，未宣告 Remote Wakeup，對應的 USB 裝置也沒有 `power/wakeup`。若需以藍牙按鍵喚醒，接收器須支援 USB Remote Wakeup，並在同一台主機驗收實際喚醒。[BlueZ 裝置文件](https://github.com/bluez/bluez/blob/master/doc/org.bluez.Device.rst) · [Linux USB 電源管理文件](https://docs.kernel.org/driver-api/usb/power-management.html)

## 後續：跨主機斷線與 1M PHY 測試

另一台 Linux 主機也出現短暫連上後斷線；BlueZ 仍顯示已配對，並多次出現 `Error reading PNP_ID value: Request attribute has encountered an unlikely error`。鍵盤左半 Reset 後手動連線仍即時斷線。使用者回報需清除鍵盤 profile 並在主機忘記裝置後重配才能恢復；此情況不等於已證實金鑰不同步。

[ZMK issue #3309](https://github.com/zmkfirmware/zmk/issues/3309) 記錄相似的重連和 GATT 錯誤；其中一位使用者在 central 停用 2M 後三次服務重啟均成功重連。可在左半的建置參數加入以下候選，作為實驗而非已證實修復：

```yaml
cmake-args: >-
  -DCONFIG_BT_AUTO_PHY_UPDATE=n
  -DCONFIG_BT_CTLR_PHY_2M=n
```

將候選參數合併進已有的 `cmake-args` 後，要核對建置日誌和最終 Kconfig。這次左半的建置有警告，`BT_AUTO_PHY_UPDATE` 指定 `n` 後仍解析為 `y`。這項觀察只適用於該次建置，實機當下的韌體版本與協商出的 PHY 仍待驗證。

### 用同一組配對重測

- 筆電重新配對後，先用現有配對主動斷線並重連。兩次立即嘗試都回報 `le-connection-abort-by-local`，約 13 秒後同一組配對仍恢復並建立 HID。單憑這個錯誤無法判定配對失效，需同時看實際斷線原因與後續狀態。
- 拔掉鍵盤 USB 確認能用藍牙打字，再讓主機短暫進入 `deep`。筆電睡約 10 秒後，喚醒約 4 秒便重新建立藍牙 HID，實測可打字。這次測試僅涵蓋短休眠，跨過鍵盤的 15 分鐘深睡門檻以及過夜仍待驗。
- 在同一次測試中，筆電藍牙 USB 控制器的 `power/control` 在手動設成 `on` 後，喚醒時又變成 `auto`。比較休眠前後的控制器值和 `/sys/module/btusb/parameters/enable_autosuspend`，確認執行中的設定是否維持。這次即使回到 `auto` 仍成功重連，省電與過往連線失敗的因果關係未定。

若復發，先保留配對並記錄喚醒時間、BlueZ 狀態、控制器是否仍在，以及 HID 是否重新出現。需要分辨逾時與驗證失敗時，再用 `btmon` 擷取當次重連。鍵盤接 USB 時，ZMK 可能優先輸出到 USB，測藍牙輸入時可拔線或切換輸出端點。 [ZMK 連線文件](https://zmk.dev/docs/troubleshooting/connection-issues)

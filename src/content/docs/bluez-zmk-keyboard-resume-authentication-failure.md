---
title: ZMK 藍牙鍵盤從 Linux 休眠喚醒後重連失敗
description: BlueZ 對已配對的 Lily58 回報 Authentication failure 時，核對重連紀錄、重建配對，並檢查 USB 藍牙接收器的喚醒能力。
date: 2026-12-23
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
  - ZMK existing bond overwrite disallowed
  - Security failed level 1 err 4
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


## 後續：profile 已清除但鍵盤仍拒絕配對

另一個案例中，主機看不到鍵盤的已配對紀錄，鍵盤也已清除目標 profile；重新配對仍回報 `org.bluez.Error.AuthenticationFailed`。手機與鍵盤可互相配對，手機與 Linux 主機也能連線。這只能確認各自有可用的藍牙路徑，不能證明相同的 BLE 鍵盤配對流程正常。

鍵盤的 USB 診斷日誌顯示 `Security failed ... level 1 err 4`；同時 `btmon` 的封包方向顯示鍵盤回傳 `Pairing Failed`，理由為 `Authentication requirements (0x03)`。這些代碼指出安全協商沒有完成，**不足以單獨判定是金鑰不符、profile 未清除，還是協商能力不同**。擷取底層資料可能包含敏感配對資訊，避免公開完整擷取檔。

此案例以同一版 Zephyr 編譯只輸出分支名稱的診斷韌體，未改動配對安全檢查，也沒有輸出金鑰或一般按鍵。鍵盤端在失敗時出現：

```text
LILY58_DIAG bond_check:existing_bond_overwrite_disallowed
LILY58_DIAG reject:bond_check
```

對照該版本的 `update_keys_check()`，這表示鍵盤底層對同一主機仍有舊 bond，安全檢查拒絕以新的配對直接覆蓋。它**沒有證明舊 bond 位於哪個 profile，也沒有證明為何清除後仍留下**。`BT_CLR` 依目前 profile 中的對象執行 `bt_unpair`；若該筆資料屬於其他 profile 或紀錄已脫節，清除另一個 profile 不一定會移除它。[ZMK 的清除實作](https://github.com/zmkfirmware/zmk/blob/603bc3c75759ae59ead26d7e772f91157833a2e8/app/src/ble.c) · [Zephyr 的檢查實作](https://github.com/zmkfirmware/zephyr/blob/10ba6d0cb38bc3d258775d27982f707599320085/subsys/bluetooth/host/smp.c)

處理前先用 ZMK Studio 透過 USB **唯讀**核對實際鍵位；Studio 的儲存鍵位可能與韌體原廠預設不同。本案確認選擇與清除操作確實符合使用者描述，但 Studio 鍵位讀取本身不會顯示目前選中的 profile。不要因原廠鍵位不同就推定操作者按錯。

本案另製作一次性修復韌體，只針對已確認的主機藍牙位址清除相符 profile 與底層 bond，並記錄已執行以避免重啟後再次清除新配對。保留其他主機與分體鍵盤配對是設計目標，經模擬測試，不代表其他裝置均已實機驗證；不要把含特定主機位址的 UF2 直接用在別人設備。除非接受重配所有裝置與可能影響分體左右半，勿以全清除或 settings reset 取代定向診斷。

刷入後，使用者回報連線恢復，BlueZ 顯示 `Paired: yes`、`Bonded: yes`、`Connected: yes`；回刷後再次辨識藍牙 HID。板上實際回刷檔案雜湊、純藍牙打字和長時間穩定性未驗。日誌韌體提高耗電，診斷後應回復正常版並驗證實際輸入。

## 後續：休眠後面板狀態與鍵盤重連分開排查

另一台筆電休眠喚醒後，藍牙控制器重新枚舉為不同的 `hci` 編號。BlueZ 顯示控制器已開啟，但 COSMIC 藍牙面板顯示不正確；重新啟動面板小程式後，使用者確認顯示正常。這不能證明控制器重枚舉是面板故障的原因。

同次 Lily58 仍顯示已配對但未連線，連線嘗試曾回報 `In Progress` 或逾時；按鍵喚醒、重啟鍵盤及關開藍牙後仍未恢復。短時間掃描未看到鍵盤，不足以證明鍵盤沒有發送廣播。使用者後來回報重新清除並配對後恢復，清除的具體範圍未確認；沒有擷取到本次驗證失敗，根因與後續休眠穩定性仍未知。

先分別核對 BlueZ 的控制器與裝置狀態、面板顯示和實際輸入；面板恢復不等於鍵盤連線正常。若再次發生，保留現有配對，記錄當次喚醒與重連，再依需要擷取診斷，不要直接假定與先前驗證失敗同因。

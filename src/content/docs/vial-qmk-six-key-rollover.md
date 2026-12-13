---
title: Vial／QMK 只能同時按六鍵
description: 從 USB HID 描述確認六鍵限制，為 RP2040 Lily58 啟用 NKRO，並在刷機前備份 Vial 鍵位。
date: 2026-12-13
category: keyboards
tags:
  - vial
  - qmk
  - nkro
  - rp2040
  - lily58
status: fixed
system: Vial/QMK
severity: low
aliases:
  - Vial 六鍵無衝
  - QMK 6KRO NKRO
  - RP2040 Lily58 NKRO Enable
---

## 快速結論

USB 鍵盤能正常輸入，但第七顆一般鍵總是消失時，先查韌體是否包含 NKRO。啟用後用七顆一般鍵實測。刷機前從 Vial 匯出 `.vil`，有些 fork 會在編譯 ID 改變後重設鍵位。

## 症狀與排查

這次的 Lily58 rev1 透過 USB 正常輸入，Vial 查詢也有回應，但同時只能按六顆一般鍵。Linux 上可先從 `/dev/input/by-id/` 找到該鍵盤的 `hidraw` 介面，再讀取對應的 HID 描述。以下把 `hidrawN` 換成已確認的介面，並檢查同一 USB 裝置的其他 HID 介面。

```bash
od -An -tx1 /sys/class/hidraw/hidrawN/device/report_descriptor
```

舊韌體的鍵盤描述只有六個 8-bit 的一般鍵欄位（`95 06 75 08 81 00`）。同一裝置其他介面也沒有 NKRO 的鍵盤位元陣列。若找得到 NKRO 描述，則再確認韌體是否正在使用它。描述的存在只證明主機收到功能宣告。 [QMK NKRO 說明](https://docs.qmk.fm/getting_started_make_guide#rulesmk-options)

## 修正

在 Lily58 rev1 的 Vial keymap 的 `rules.mk` 加入：

```makefile
NKRO_ENABLE = yes
```

此案例的既有 EEPROM 設定仍是 6KRO，且未使用 QMK Magic 切換。該版 QMK 支援在 `config.h` 加入 `#define FORCE_NKRO`，啟動時直接設為 NKRO。這個巨集在該版已標為棄用。其他 build 可用支援的 `NK_ON` 啟用，或用 `NKRO_DEFAULT_ON` 設定新初始化時的預設值。後者是否會套用到既有 EEPROM，須核對版本。 [QMK Magic 鍵碼](https://docs.qmk.fm/keycodes#magic-keys)

Lily58 rev1 使用 RP2040 CE 相容腳位且採 `MASTER_LEFT` 時，可用這個 target 編譯。這次只改 USB 回報，刷接 USB 的左半即可驗證兩半合起來的輸入。

```bash
make lily58/rev1:vial CONVERT_TO=rp2040_ce
```

## 刷機前保留鍵位

在 Vial 用 **File → Save current layout…** 存成 `.vil`，刷機後用 **File → Load saved layout…** 載回。案例所用 Vial fork 的 `via_eeprom_is_valid()` 用 `BUILD_ID` 驗證原有設定。重新編譯會產生新 ID，判定失效時，韌體會將動態鍵位和巨集重設。核對這段程式碼比只看 UF2 有沒有寫入 EEPROM 區塊更可靠。 [Vial 存檔與載入選單](https://github.com/vial-kb/vial-gui/blob/main/src/main/python/main_window.py#L1335)

## 驗證

新版 UF2 通過 RP2040 家族與區塊格式檢查。刷機後 USB 介面新增 NKRO 鍵盤位元陣列，使用者以實機確認多鍵同按已正常。此案例的驗收涵蓋六鍵限制，未逐鍵測全矩陣。

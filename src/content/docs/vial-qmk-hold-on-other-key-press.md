---
title: Vial 已編入 Hold On Other Key Press，雙功能鍵仍要等長按
description: 排查啟用 QMK_SETTINGS 後，Vial 儲存的 Tap-Hold 選項如何決定 Mod-Tap 和 Layer-Tap 行為。
date: 2026-12-14
category: keyboards
tags:
  - vial
  - qmk
  - tap-hold
  - mod-tap
  - layer-tap
  - rp2040
status: fixed
system: Vial-QMK
severity: low
aliases:
  - HOLD_ON_OTHER_KEY_PRESS
  - QMK_SETTINGS
related:
  - vial-qmk-six-key-rollover
---

## 快速結論

使用 Vial-QMK 且 `QMK_SETTINGS = yes` 時，到 **QMK Settings → Tap-Hold** 勾選 **Hold On Other Key Press**，再按 **Save**。按住雙功能鍵後，第二顆鍵一按下就會觸發第一顆的長按功能。單獨按住時仍依 **Tapping Term** 判定。

## 症狀與範圍

Lily58 RP2040 在刷機後正常重新辨識。韌體已宣告 `HOLD_ON_OTHER_KEY_PRESS`，但實機回傳的選項仍是關閉。這個設定同時影響 `MT` 的修飾鍵與 `LT` 的暫時切層。

## 排查與根因

1. 在對應 keymap 的 `rules.mk` 確認是否開啟 `QMK_SETTINGS`，並確認 Vial 已重新讀取刷完的鍵盤。
2. 比對 Vial-QMK 原始碼。`builddefs/build_vial.mk` 開啟 `HOLD_ON_OTHER_KEY_PRESS_PER_KEY`。`quantum/action_tapping.c` 先採用每鍵回呼，`quantum/qmk_settings.c` 的回呼再讀取 Vial 儲存的位元。重設設定時，該位元預設為關閉。
3. 透過 Vial 讀回裝置的 **Hold On Other Key Press**，確認刷後為關閉，**Tapping Term** 為 200 ms。可用 GUI 查看這兩個值。 [Vial 說明](https://get.vial.today/manual/quantum.html)

## 修正

- 有 **QMK Settings** 分頁時，從 **Tap-Hold** 勾選 **Hold On Other Key Press** 並儲存。原本的 **Tapping Term** 可以照用。
- 韌體若以 `QMK_SETTINGS = no` 建置，一般可在對應 keymap 的 `config.h` 加上 `#define HOLD_ON_OTHER_KEY_PRESS` 後重編刷入。重編前先在 Vial 匯出 `.vil`，以便在韌體重設動態鍵位後載回。 [QMK Tap-Hold 說明](https://docs.qmk.fm/tap_hold#hold-on-other-key-press)

## 驗證

- 實機回讀確認此選項可在關閉與開啟間切換，取樣時 **Tapping Term** 仍為 200 ms。按鍵事件時間未量測。
- 驗收時選一顆 `LT` 與一顆在兩層功能不同的鍵。按住 `LT`，在 **Tapping Term** 內按下第二顆鍵，應送出目標層的鍵位。單點 `LT` 時應送出它的點按鍵位。
- 若同手雙鍵仍被判成點按，查看 **Chordal Hold**。這個選項可在長按門檻內讓同手雙鍵優先判成點按。 [QMK Chordal Hold 說明](https://docs.qmk.fm/tap_hold#chordal-hold)

---
title: ZMK Lily58 新增預留層後建置顯示 Missing ZMK Compat
description: 從 GitHub Actions 找到 keymap 第一行的 Devicetree 錯誤，沿用 Lily58 預設鍵位並加入 ZMK Studio 預留層。
date: 2026-12-10
category: keyboards
tags:
  - zmk
  - lily58
  - github-actions
  - devicetree
status: fixed
system: ZMK
severity: low
aliases:
  - ZMK Studio 加號灰色
  - expected '/' or label reference
  - ZMK reserved layers
---

## 快速結論

先找左右半 **Build** 日誌裡最早的錯誤。如果 `lily58.keymap:1` 回報 Devicetree 剖析失敗，就先修 keymap 的結構。建置提早中止時，後續的 **Check if building a board without explicit ZMK compat** 找不到 `zephyr/.config`，也會顯示板型相容性錯誤。

## 症狀

為了讓 ZMK Studio 的 `＋` 能啟用新層，新增了一份只含三個 `status = "reserved"` 節點的 `config/lily58.keymap`。新建置的左右半都失敗，板型參數仍是先前建置成功的 `nice_nano//zmk`。

```text
lily58.keymap:1 (column 1): parse error: expected '/' or label reference (&foo)
```

## 排查

1. 展開 GitHub Actions 裡左右半各自的 **Build** 步驟。兩邊都先找到同一份 `config/lily58.keymap`，接著在第一行停下。
2. 再看板型檢查步驟。它執行 `grep CONFIG_ZMK_BOARD_COMPAT .../zephyr/.config` 時得到 `No such file or directory`。這個檔案要等前面的建置設定完成才會產生。
3. 打開 keymap。第一行是單獨的 `extra1 {`，ZMK 已把這份檔案選成自訂 keymap，三個預留層需要放在 `/keymap` 裡。

## 修正

在 `config/lily58.keymap` 引用 ZMK 隨 Lily58 shield 提供的預設 keymap，再把預留層加到既有的 `/keymap` 節點。以下路徑適用於此案例使用的 ZMK 原始碼目錄結構。 [Lily58 預設 keymap](https://github.com/zmkfirmware/zmk/blob/main/app/boards/shields/lily58/lily58.keymap) · [ZMK Studio 預留層說明](https://zmk.dev/docs/features/studio#including-extra-layers)

```dts
#include <../boards/shields/lily58/lily58.keymap>

&{/keymap} {
    extra1 { status = "reserved"; };
    extra2 { status = "reserved"; };
    extra3 { status = "reserved"; };
};
```

## 驗證

- 本機以左右半各自的 shield 跑 CMake 設定，生成的 `zephyr.dts` 都包含 Default、Lower、Raise 和三個預留層。
- GitHub Actions 隨後以同一份短版 keymap 成功建置左右半。
- 刷入後可在 Studio 按 `＋` 啟用預留層並儲存。此案例的建置紀錄涵蓋韌體輸出，Studio 逐層啟用留待實機確認。

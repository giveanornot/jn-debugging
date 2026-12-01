---
title: Brave 與 ChatGPT Desktop 同時崩潰，檢查 earlyoom
description: Linux 上 Brave 顯示 Aw, Snap! 或 61696，ChatGPT Desktop 同時重載時，用 earlyoom 日誌確認渲染程序是否在記憶體壓力下被終止。
date: 2026-12-01
category: apps
tags:
  - brave
  - chatgpt
  - chromium
  - earlyoom
  - linux-desktop
  - swap
status: investigating
system: linux-desktop
severity: medium
aliases:
  - Aw Snap 61696
  - ChatGPT renderer killed 61696
  - earlyoom SIGTERM Chromium renderer
---

## 快速結論

先查故障時間附近的 `journalctl -b -u earlyoom`。若日誌顯示 Brave 和 ChatGPT 的 `--type=renderer` 都收到 `SIGTERM`，且當時可用 RAM 和 swap 都低，這波分頁崩潰或介面重載可歸因於記憶體壓力下的程序終止。

## 症狀

Brave 分頁顯示 `Aw, Snap!` 和 `Error code: 61696`，同一段時間 ChatGPT Desktop 也反覆出錯。兩個程式的主程序仍可存在，因為終止紀錄指向負責顯示網頁或介面的 renderer。

## 排查

```sh
journalctl -b -u earlyoom --since '15 minutes ago' --no-pager
free -h
swapon --show
ps -eo pid,comm,rss --sort=-rss | head -20
```

案例中的日誌先出現 `swap free: 0`，接著在約一分鐘內記錄 `sending SIGTERM`，目標包含 `brave` 和 `ChatGPT` 的 renderer。事後的 `free -h` 只能看到採樣當下的餘量，故障當時的數值以 journal 為準。即使核心日誌和 `systemd-oomd` 都沒有終止紀錄，也要查獨立運作的 `earlyoom` 服務。 [earlyoom 上游文件](https://github.com/rfjakob/earlyoom#readme)

用 `ps` 找出佔用較大的程序。需要確認本機預覽是否仍有人使用時，用 `ss -ltnp` 找出監聽程序，再用 `ss -tnp state established` 檢查現有連線。

## 根因

此案例已確認 `earlyoom` 在低記憶體和 swap 耗盡時終止兩個程式的 renderer。故障碼本身只提供線索，仍需對照時間、目標 PID 和程序類型。當天另一筆休眠喚醒後的 Brave zygote `SIGTRAP` 須獨立排查。

## 恢復與驗證

存好工作後，正常關閉已用完的分頁、桌面程式或開發預覽，釋出記憶體。重載原本出錯的 Brave 分頁，重新開啟受影響的 ChatGPT Desktop 視窗並重做出錯的操作。再查同一段時間的 `earlyoom` 日誌，確認沒有新的 renderer 終止。

若套件更新後應用程式未完整退出，可用 `readlink /proc/<PID>/exe` 核對主程序的執行檔。顯示 `(deleted)` 時，存好工作並完整退出再開，讓它載入磁碟上的版本。

本次已核對終止紀錄和記憶體狀態。釋放負載後的原流程重測仍待進行。

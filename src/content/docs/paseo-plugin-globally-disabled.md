---
title: Paseo plugin 裝好卻一直 disabled 的全域開關
description: paseo plugin add 成功、單條目 enabled 也為 true，但 status 永遠 disabled，reload 報 Plugins are globally disabled；根因是 config.json 缺最外層 pluginsEnabled 欄位。
date: 2026-12-30
category: agents
tags:
  - paseo
  - plugin
  - config
status: fixed
system: paseo
severity: low
aliases:
  - Paseo Plugins are globally disabled
  - paseo pluginsEnabled config.json
  - paseo plugin status disabled
---

## 快速結論

Paseo 的外掛有兩層開關：`config.json` 最外層的 `pluginsEnabled` 是全域總開關，`plugins.<id>.enabled` 是單條目開關。總開關沒開時，單條目再怎麼 `enable` 都沒用，reload 會直接報 `Plugins are globally disabled`。補上 `"pluginsEnabled": true` 再 reload；插件條目的變更還需要 `paseo daemon restart` 才生效。

## 症狀

- `paseo plugin add <source>` 成功，`paseo plugin ls` 顯示 `ENABLED: yes`，但 `STATUS` 永遠是 `disabled`。
- `paseo plugin reload <id>` 報 `Error: Request failed: Plugins are globally disabled`。
- `paseo plugin enable <id>` 指令本身 exit 0，但狀態不變。

## 影響範圍

該 daemon 上所有外掛；不影響內建功能與一般 agent 操作。

## 排查

1. `paseo plugin ls --json`：確認 `enabled: true` 但 `status: "disabled"`，且 ERROR 欄為空 → 不是插件載入錯誤，而是外層開關。
2. 檢查 `~/.paseo/config.json`：`plugins.<id>` 條目存在且 `enabled: true`，但最外層沒有 `pluginsEnabled` 欄位。
3. 查官方文件確認：全域開關是 daemon `config.json` 的最外層 `pluginsEnabled` 欄位（等同 UI 的 Settings → Plugins → Enable plugins）；已安裝的外掛在 `pluginsEnabled` 為 true 前維持停用。

## 根因

設定檔缺少最外層 `pluginsEnabled` 欄位，全域插件開關預設關閉；錯誤訊息只說「plugins 被全域停用」，沒指出開關位置。

## 修正

設定層：

1. `config.json` 最外層加 `"pluginsEnabled": true`。
2. `paseo reload`（文件說明此欄位 runtime-safe）。
3. reload 警告插件條目變更需要 daemon 重啟 → `paseo daemon restart --home "$HOME/.paseo"`。

注意：若你的 agent 工作階段本身就跑在同一個 daemon 上，`daemon restart` 會終止自己的程序，工具呼叫中斷；把重啟排在最後一個動作，或先告知再執行。

## 驗證

- 重啟後 `paseo plugin ls` 顯示 `status: running`。
- 插件功能（如用量查詢）在 UI 與 CLI 可見。

## 下次先查

看到 `Plugins are globally disabled` 直接查 `~/.paseo/config.json` 最外層 `pluginsEnabled`；補欄位 → `paseo reload` → 依警告執行 `paseo daemon restart`。在 daemon 上工作的 agent 要把 restart 留到最後。

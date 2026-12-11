---
title: Codex Desktop 每五分鐘出現空白聊天
description: 用 app-server 的 thread/start 與 turn/start 區分聊天預熱和實際模型回合，並驗證 Linux 套件更新後的本機修補。
date: 2026-12-11
category: codex
tags:
  - codex
  - linux
  - dpkg
status: fixed
system: codex
severity: low
aliases:
  - Codex empty session
  - thread prewarm
  - Codex 空白對話
---

## 快速結論

Codex Desktop 可以預先建立聊天，縮短送出第一則訊息時的等待。這台 Linux 主機的紀錄顯示，同一個 Desktop 客戶端在草稿畫面停留時，約每五分鐘送出一次 `thread/start`。其中兩筆留存的聊天都只有基本資料，回合數與 token 用量皆為零。

## 排查

1. 查實際提供側欄資料的 Codex app-server。若機器同時裝了聊天機器人或另一套 agent，先比對各自的服務狀態、session 索引與寫入時間。
2. 在 app-server 日誌，用 `rpc.method="thread/start"` 和 `app_server.client_version` 查建立來源。以 thread ID 對照 `turn/start` 和回合資料，區分有訊息的聊天與只建立了 thread 的紀錄。兩個請求的用途見 [Codex app-server 文件](https://developers.openai.com/siwc/token-sharing-open-source/codex-app-server)。
3. 若空白紀錄只在部分客戶端出現，將建立與封存事件分開看。這次的 `thread/start` 來自新版 Desktop，兩筆歸檔事件來自另一個客戶端。空白聊天何時出現在側欄仍未重現。

## 修正

在實測的 Linux 版本 `26.1209.21633`，Desktop 的預熱分支會接受 `getThreadPrewarmPolicy()` 回傳 `disabled`。手動送出則走一般開聊天流程。本機修補將 `app.asar` 裡主程式的這個方法改成回傳 `Promise.resolve("disabled")`。此方法屬於 Desktop 內部實作。

套件更新會換掉 `app.asar`。Debian 系統可用 [dpkg 的 post-invoke hook](https://manpages.debian.org/unstable/dpkg/dpkg.1.en.html) 在安裝後重套，並將修補程式放在套件管理之外的系統目錄。修補前先核對目標函式只匹配一次及 ASAR 的 bundle 雜湊。產出相同長度的 bundle，更新整檔與各區塊雜湊，保留該版原檔，再原子替換。重跑時略過已修補版本。遇到版本結構變動，記錄警告並讓安裝完成。

## 驗證

- 重開 Desktop 後保留原本的草稿，讓畫面閒置超過五分鐘。比對同版本客戶端的 `thread/start` 時間，確認背景建立已停止。
- 從 GUI 手動開聊天，確認第一則訊息能進入回合並收到回覆。
- 在隔離的 dpkg root 安裝和升級測試套件。相容的套件更新後應重新套用修補。模擬上游改名時，確認套件正常安裝，並比對 ASAR 與套件原檔一致。

當前版本已通過 GUI 與隔離更新測試。後續版本仍需看更新日誌及實際閒置行為。

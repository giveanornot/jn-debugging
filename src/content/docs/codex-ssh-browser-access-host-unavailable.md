---
title: Codex SSH 或 Remote 聊天無法連上瀏覽器驗證主機
description: 排查 Codex SSH 或 Linux Remote 使用共用 app-server 時，cua_repl 缺少瀏覽器驗證資料且無法列出分頁的情況。
date: 2026-11-16
tags:
  - codex
  - ssh
  - browser
status: investigating
system: Codex Desktop
severity: medium
aliases:
  - The browser access host is unavailable
  - BROWSER_USE_ACCESS_EXECUTOR_ID
  - Codex Remote browser access
  - /ai-tools/codex-ssh-browser-access-host-unavailable/
category: codex
---

## 快速結論

瀏覽器工具一旦回報 `The browser access host is unavailable`，先比對同一後端內成功與失敗聊天的驗證欄位。共用 app-server 可以接收遠端指令，但瀏覽器擴充功能仍需要該聊天的驗證資料。已確認失敗聊天在連上擴充功能前就中止，實際開頁與遠端接續仍待驗。

## 症狀

SSH 專案可以執行遠端指令，`cua_repl` 列出瀏覽器時卻回報 `The browser access host is unavailable`。另一個由 Desktop 標為本機、同樣使用共用後端的聊天也重現此錯誤。對照聊天曾成功列出內建瀏覽器及擴充功能。

## 排查

1. 透過既有的 SSH 路徑確認遠端可達，保留主機金鑰驗證。
2. 比對遠端 SSH proxy、共用 app-server、實際執行瀏覽器工具的子程序，以及 Desktop 直接啟動的 Codex。從正在執行的程序確認執行檔及版本，因為登入 shell 的 `codex --version` 可能指向另一份安裝。
3. 檢查 `BROWSER_USE_ACCESS_EXECUTOR_ID`、`BROWSER_USE_ACCESS_PIPE_PATH` 和 `BROWSER_USE_ACCESS_VERIFYING_IDENTITY` 是否存在且非空。若有 pipe path，在對應主機檢查 Unix socket 是否存在。紀錄欄位狀態即可，驗證值應保留在原程序。

本案例中，遠端 SSH proxy 與共用 app-server 為 0.160.1，缺少三個欄位。該後端啟動的瀏覽器工具收到空的 executor ID，pipe 和 identity 皆缺失。遠端 Desktop 直接啟動的 0.166.0-alpha.6 程序則有三個欄位和 socket。版本與啟動方式同時不同，尚無法分辨哪項造成差異。

後續在同一台機器、同一共用 app-server 下，比對兩個聊天的工具程序：失敗聊天的 executor 為空，pipe 與 identity 缺席；成功聊天三欄皆有值，驗證 socket 存在，且唯讀列出瀏覽器成功。此對照排除了「一定是後端版本不同」作為必要解釋，但單看聊天清單顯示的 SSH 標籤，不能判斷各聊天最初從哪個介面建立。

### 2026-12-02 複查

- Desktop 將故障聊天列為本機。共用 app-server 0.172.0 啟動的瀏覽器工具收到空的 executor ID，pipe 與 verifying identity 缺席。已安裝的瀏覽器服務在兩項資料缺失時直接中止，尚未連到瀏覽器擴充功能。
- Desktop 日誌顯示 `thread/resume` 成功，同一個工具程序繼續執行。重設 JavaScript kernel 後仍無可操作的瀏覽器。日誌只確認請求成功，未取得當次傳入的完整設定。
- 靜態比對已安裝的 Desktop 26.1117.41037 與已下載的 26.1120.50957。兩版在共用 daemon 路徑向聊天傳入 `cua_repl` 驗證設定的分支，都檢查 `CODEX_APP_SERVER_USE_LOCAL_DAEMON=1`。現行 Desktop 啟動環境沒有這個旗標。下載版本未安裝，升級效果未實測。
- 以 CLI 0.172.0 產生含實驗性介面的 RPC schema。可建立或接續聊天並呼叫已配置的 MCP 工具，未找到替聊天取得 Desktop 瀏覽器驗證的 RPC。參見 [App Server 文件](https://learn.chatgpt.com/docs/app-server)。

截至 2026-12-02，[SSH 瀏覽器回報 #59925](https://github.com/openai/codex/issues/59925) 與 [Linux Remote 回報 #64401](https://github.com/openai/codex/issues/64401) 均為 Open，沒有修復里程碑。兩則回報提供相似症狀，尚未釐清各自是否在同一步遺漏驗證資料。

## 修正狀態

尚無經驗證的修復。曾嘗試調整 Desktop 啟動器的本機 daemon 旗標，重開後故障聊天仍缺少驗證資訊；該次調整已撤回。從 Desktop 導覽回原聊天並重設 JavaScript kernel 後，錯誤仍存在。不要複製其他聊天的身分或驗證值，也不要停用驗證。

官方 app-server 原始碼顯示，執行中的聊天可能忽略既有聊天的設定覆寫。這能解釋為何成功接續後可能沿用舊工具程序。實際請求的設定內容仍待查。 [app-server 0.172.0 原始碼](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/app-server/src/request_processors/thread_processor.rs)

## 驗證方式

在同一主機與後端的成功及故障聊天比較唯讀瀏覽器清單與欄位是否存在，不輸出驗證值。本例遠端 Desktop 本機聊天已成功列清單，故障聊天仍失敗；清單成功不代表已驗證讀頁、搜尋及重啟後持久性。

修正候選出現後，在原故障聊天測試列出瀏覽器，並依原工作需求驗證開頁、讀取、搜尋、捲動與關頁；再測 Desktop 重開及接續聊天。各步通過後才能宣稱工作流程及持久性恢復。

從手機 Remote 操作時，在手機接續後也要用同一聊天另開公開測試頁、讀取標題並關閉分頁，再跑原本需要登入的流程。Desktop 開頁成功可作對照，遠端接續結果須另外實測。

官方文件列出的手機 Remote 主機為 macOS 或 Windows。Linux SSH 專案則透過 Desktop 連到遠端 app-server。若需要既有 Brave 分頁，應核對瀏覽器實際所在的主機是否能在 Desktop 透過擴充功能操作。 [遠端連線說明](https://learn.chatgpt.com/docs/remote-connections) · [擴充功能說明](https://learn.chatgpt.com/docs/chrome-extension)

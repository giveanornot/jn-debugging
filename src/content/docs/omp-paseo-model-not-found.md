---
title: Paseo 選 OMP 模型時 Model not found 的 ID 比對排查
description: Paseo UI 對 OMP provider 回報 Model not found，但模型實際存在；根因是 Paseo 的模型設定與 OMP 回報的 model ID 不一致及 daemon 快取舊清單。
date: 2026-12-30
category: agents
tags:
  - paseo
  - omp
  - openrouter
  - model
status: fixed
system: paseo
severity: medium
aliases:
  - Paseo OMP Model not found
  - Paseo shownModels model ID
  - omp config modelRoles Paseo
---

## 快速結論

Paseo 對 OMP provider 報 `Model not found: <id>` 時，先用 `paseo run --provider omp --model <id>` 驗證後端路徑：若 CLI 能完成，問題在 Paseo 的模型設定（`~/.paseo/config.json` 的 `shownModels` 等）與 OMP 實際回報的 model ID 不一致，或 daemon 快取了舊清單；不是模型下架，也不是 provider 驗證壞掉。

## 症狀

- Paseo UI 選 OpenRouter 系模型（如 `openrouter/qwen/qwen4-35b-a3b:tee`）建 agent 或切換模型時跳出 `Model not found`，換其他型號也一樣。
- 同一帳號其他模型（如 GPT 系）可以正常使用，表示 OpenRouter 認證與路由本身正常。

## 影響範圍

只影響 Paseo → OMP 這條啟動路徑的模型選擇；直接呼叫 OMP CLI 或使用其他 provider 不受影響。

## 排查

1. 確認問題範圍：同 provider 下其他模型可用 → 排除認證／路由，縮小到特定型號的解析。
2. `paseo provider models omp` 與 `omp models find <關鍵字>` 比對：Paseo 清單裡有該型號的多個變體，但 UI 選不到。
3. 用 `paseo run --provider omp --model <id>` 逐一實測 base、`:tee` 變體與另一世代型號當對照：全部完成回覆 → 後端模型路徑正常。
4. 在 Paseo 內用 `update_agent` 把既有 agent 切到目標型號：回報成功、agent 顯示新模型、無 `Model not found` → UI 以外的切換路徑也正常。
5. 檢查 Paseo 實際啟動的 OMP 執行檔：可能是獨立安裝（如 `~/.local/opt/paseo-omp/bin/omp`），與系統 `omp` 是兩份二進位、兩份設定；`command -v omp` 找到的不是 Paseo 用的那支。
6. 核對 `~/.paseo/config.json` 中 OMP provider 的 `shownModels`：其值必須是 OMP 回報的 model ID，provider 前綴的含否須與 OMP 端一致；改完執行 `paseo reload`。

## 根因

模型 ID 在「OMP 回報 → Paseo shownModels → UI 選項」三層的格式比對不一致，加上 daemon 持有舊模型清單；後端解析本身沒有問題。UI 單次錯誤的確切觸發點（清單更新時機）未單獨復現，修正設定並 reload 後路徑恢復。

## 修正

設定層，不改程式碼：

- `~/.paseo/config.json` 的 OMP `shownModels` 改成 OMP 實際回報的 model ID。
- Paseo 專用 OMP 的 `modelRoles.default` 指向目標模型（`omp config set modelRoles '{...}'`，用 Paseo 那支二進位執行）。
- `paseo reload` 重新載入設定。

## 驗證

- `paseo run --provider omp --model <各變體>` 全部完成回覆。
- `update_agent` 模型切換成功且無錯誤。
- 本人於 UI 重新整理後確認可正常使用。

## 下次先查

先跑 `paseo run --model <id>` 分清「模型壞掉」與「Paseo 設定沒對上」；再核對 Paseo 用的是哪支 OMP 二進位與其設定檔；最後查 `shownModels` 與 OMP model ID 的格式差異，改完 reload。

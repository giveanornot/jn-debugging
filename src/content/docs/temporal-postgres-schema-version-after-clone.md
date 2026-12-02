---
title: Temporal 的 PostgreSQL 複本改名後讀不到 schema 版本
description: 排查 Temporal 在複本上執行 schema migration 時出現 no rows in result set，核對 schema_version.db_name 與實際資料庫名稱。
date: 2026-12-02
category: database
tags:
  - temporal
  - postgresql
  - schema-migration
  - docker
status: fixed
system: temporal
severity: high
aliases:
  - "error reading current schema version:sql: no rows in result set"
  - Temporal schema_version db_name
related:
  - postiz-temporal-worker-startup-orphan-process
---

## 快速結論

使用另一個名稱建立 Temporal PostgreSQL 資料庫複本後，先確認 `schema_version.db_name` 是否等於遷移工具連線的資料庫名稱。若複本仍用原名，工具會讀不到版本那一列。這次在複本上對齊名稱後重跑原本的 schema migration，正式切換前再將欄位值改回正式名稱。

## 症狀與排查

用 PostgreSQL 複本準備從 Temporal 1.28.4 升到 1.29.7，schema 工具在第一步中止。

```text
error reading current schema version:sql: no rows in result set
```

在工具使用的同一個 PostgreSQL 複本，以唯讀查詢比對實際庫名和表內版本。

```sql
SELECT current_database(), db_name, curr_version, min_compatible_version
FROM schema_version;
```

查詢回傳版本那一列，但這一列的 `db_name` 仍是 `temporal`，複本則用暫時的庫名。重新命名或還原成新庫名會保留原表的內容，這就解釋了為什麼依新庫名查不到那一列。

## 修正與切換

1. 保留正式資料庫備份與原服務設定。使用目標版本的 schema 工具，命令與連線目標都指向複本。
2. 在確認只連到複本後，以原名為條件更新 `schema_version.db_name`。核對恰好一列變更，並用遷移工具讀取版本。範例中的 `temporal_stage` 要換成實際複本名稱。

   ```sql
   BEGIN;
   UPDATE schema_version
   SET db_name = 'temporal_stage'
   WHERE db_name = 'temporal'
     AND current_database() = 'temporal_stage'
   RETURNING db_name, curr_version;
   ```

   恰好一列才提交，否則復原交易並檢查目標。版本欄位照原值，由官方遷移工具管理。
3. 依版本說明逐個 minor 版遷移 schema 與升級 Server。準備以改名方式切到正式環境時，停止寫入端並確認複本涵蓋切換前的資料。先在複本把 `db_name` 更新為即將接手的正式庫名，再切換資料庫名稱與 Server，保留前一版資料庫。獨立的 SQL Visibility store 若也以複本遷移，應分別核對庫名和該版本的重建要求。這次的 Visibility 使用 Elasticsearch。 [Temporal 官方升級流程](https://docs.temporal.io/self-hosted-guide/upgrade-server)

## 驗證

隔離環境依序升到 1.29.7、1.30.9、1.31.5、1.32.2。從修正 1.29.7 的複本開始，每一階段都查到 cluster `SERVING`、原 namespace 可讀、Elasticsearch mapping 未變。正式環境逐階段另查應用程式 API 與兩個 task queue 的 worker poller。本次驗證涵蓋服務可用與 worker 註冊，實際工作仍需依應用情境驗收。

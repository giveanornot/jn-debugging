---
title: Vesktop 無法啟動與舊 Vencord 元件
description: Vesktop 啟動報 undefined reading get 時，備份 Vencord 元件並重抓；另檢查 Arch 自動啟動的舊路徑。
date: 2026-12-09
category: apps
tags:
  - vesktop
  - vencord
  - arch-linux
status: fixed
system: Vesktop / Vencord
severity: low
aliases:
  - Vesktop Failed to start Cannot read properties of undefined reading get
---

## 快速結論

Vesktop 程序仍在，啟動卻報 `Cannot read properties of undefined (reading 'get')` 時，可先備份本機 Vencord 程式元件，再讓 Vesktop 重新下載。一次 Arch Linux／COSMIC 個案中，重抓後使用者確認畫面恢復；錯誤的具體程式根因未確認。

## 症狀與排查

Vesktop 1.7.2 有主程序和 renderer，但畫面無法正常使用。使用者 journal 出現：

```text
Failed to start Vesktop: Error: Uncaught TypeError: Cannot read properties of undefined (reading 'get')
```

先用 `pgrep -af /opt/vesktop` 與 `journalctl --user -b _COMM=vesktop` 核對程序及錯誤；程序存活不代表畫面正常。此例 `sessionData/vencordFiles` 中的 Vencord 元件已有數月未更新。另發現登入自動啟動指向已不存在的 `/usr/lib/vesktop/app.asar`，因此登入時也啟動失敗；這是另一個獨立的入口問題。

## 修正

先完整結束 Vesktop，確認相關程序已退出。保留設定與登入資料，只將 Vencord 元件目錄改名備份；重啟後 Vesktop 會重新下載元件，需有網路：

```bash
mv ~/.config/vesktop/sessionData/vencordFiles \
  ~/.config/vesktop/sessionData/vencordFiles.backup-$(date +%Y%m%d-%H%M%S)
vesktop
```

若登入自啟失敗，檢查 `~/.config/autostart/vesktop.desktop` 的 `Exec` 和套件提供的 `/usr/share/applications/vesktop.desktop`。此例修為呼叫已安裝的 `/usr/bin/vesktop`，保留原先環境設定。修改前先備份，勿照搬其他套件的路徑。

## 驗證與限制

重抓後啟動日誌未再出現該錯誤，桌面列出 Discord 視窗，使用者確認恢復。原本的 Vencord 元件與自啟檔均保留備份。`desktop-file-validate` 通過，systemd 重載後產生的自啟服務指向新入口；實際登出登入尚未重驗。

結果支持重抓元件是本例有效的修復方式，但沒有堆疊追蹤或單變量版本測試，不能斷言舊元件與新版本不相容就是唯一根因。同一錯誤也可能有其他來源。

## 下次先查

區分手動啟動與登入自啟是否各自失敗，檢查當次 journal 和自啟入口。若重新下載仍失敗，保留錯誤及備份繼續排查，不要直接刪除整個設定檔。

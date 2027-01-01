---
title: Arch 更新時 lib32-libarchive 鎖住舊版 libarchive
description: AUR 32 位元套件要求舊版 libarchive，先建置新版並將兩套件放入同一筆交易，再完成系統升級。
date: 2027-01-01
category: packages
tags:
  - arch-linux
  - aur
  - pacman
  - libarchive
status: fixed
system: desktop
severity: medium
aliases:
  - installing libarchive breaks dependency required by lib32-libarchive
  - libarchive lib32-libarchive could not satisfy dependencies
---

## 快速結論

已安裝的 AUR `lib32-libarchive` 可能將 `libarchive` 鎖定在舊版，導致官方庫更新無法完成。本例 AUR 新版已提供，先建置套件，再與新版官方 `libarchive` 一起交給 pacman 安裝，接著立即完成系統升級。不要在安裝交易中停用依賴檢查。

## 症狀與根因

```text
error: failed to prepare transaction (could not satisfy dependencies)
:: installing libarchive (3.8.12-2) breaks dependency 'libarchive=3.8.11' required by lib32-libarchive
```

本例已安裝兩個 3.8.11 套件；舊版 32 位元套件的依賴指定 `libarchive=3.8.11`。官方庫提供 3.8.12-2，AUR 提供 `lib32-libarchive` 3.8.12-1。`yay -Syu --combinedupgrade` 仍在依賴解析時失敗。

## 排查

```bash
pacman -Q libarchive lib32-libarchive
pacman -Qi lib32-libarchive
pacman -Si libarchive
```

檢查 AUR 上目前的 PKGBUILD、版本與依賴是否適合本機；不要直接移除仍被其他套件使用的 32 位元套件。本例 `lib32-tesseract` 依賴它。

## 修正

以下為本例成功方式；使用專屬空目錄，先審閱 PKGBUILD，再以一般使用者建置。建置依賴缺失或簽章不通過時先排查，不跳過驗證。

```bash
git clone https://aur.archlinux.org/lib32-libarchive.git
cd lib32-libarchive
less PKGBUILD
makepkg
```

本例最新版 PKGBUILD 的 `libarchive` 依賴沒有指定舊版，建置所需依賴已安裝。`makepkg` 的來源雜湊、PGP 簽章和測試均通過。

取出官方套件下載 URL；此處 `-d` **只用於列印 URL**，避免舊套件阻擋查詢，實際安裝仍維持完整依賴檢查。先確認目錄內只有預期的新套件檔，並檢查交易清單。

```bash
url=$(pacman -Spd --print-format '%l' libarchive)
sudo pacman -U ./*.pkg.tar.zst "$url"
sudo pacman -Syu
```

第一筆交易與完整升級之間存在短暫部分升級；應在維護時段接續完成。若交易另有依賴衝突，停止並依實際訊息處理。不要用 `--nodeps` 強制安裝，也不要跳過簽章驗證。

## 驗證

```bash
pacman -Q libarchive lib32-libarchive
pacman -T 'libarchive' 'libarchive.so=13-32'
pacman -Qk libarchive lib32-libarchive
```

本例同一筆交易更新到 `3.8.12-2` 和 `3.8.12-1`，後續 `pacman -Syu` 完成；依賴檢查無輸出，兩套件檔案檢查均無缺漏。核心同時更新，重開後的實機狀態未驗。

## 下次先查

1. 從 `pacman -Qi` 確認衝突的實際依賴與反向依賴。
2. 確認 AUR 新版可建置、依賴與官方版相容，並檢查來源。
3. 兩套件同一交易安裝後，立即完成完整系統升級並驗證。

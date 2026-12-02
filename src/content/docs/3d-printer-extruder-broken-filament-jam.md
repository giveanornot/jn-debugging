---
title: 3D 列印機送料壓桿按住後仍拔不出線材
description: 送料齒輪附近的線材磨扁，壓輪已鬆開仍無法進退料時，檢查送料器內的斷料與出料孔。
date: 2026-12-02
category: 3d-printing
tags:
  - 3d-printing
  - extruder
  - filament-jam
  - bowden
status: fixed
system: FFF 3D printer extruder
severity: low
aliases:
  - 擠出機打滑 退料卡住
  - 壓桿按住仍拔不出線材
  - 送料齒輪磨扁線材
  - extruder filament won't unload
---

## 快速結論

按住送料壓桿，看到壓輪已離開線材，但線材仍完全拉不動時，先檢查送料器的進出料孔及內部通道。這次拆開後看到多截斷料，取出後，操作者回報卡料已修復。

## 症狀

- 線材推不進去，也拔不出來。
- 送料齒輪旁的線材被磨扁。按住壓桿後，線材已離開齒輪，仍然拔不出來。

## 排查

1. 按住壓桿並目視確認壓輪已放開。試著沿進料通道往回輕拉，遇到明顯阻力就停。
2. 關機，等噴頭冷卻。檢查能看見的送料通道、齒輪旁及出口是否有線屑或斷料。磨扁處是齒輪打滑的線索，仍需看通道哪裡卡住。
3. 這次操作者打開送料機構，確認內部留有斷料。

## 修正與驗證

清出送料器內的斷料。操作者回報已修好卡料。沒有修復後的獨立出料測試紀錄，也未確認先前的 `Heating Failed: E1` 是否已排除。

## 下次先查

- **遠端送料且使用快插導管**時，可在冷機從送料器端鬆開導管，查看送料出口附近。若有 U 形卡扣，先取下卡扣，再按住接頭圓環並把管子沿線材拉開一小段。遇到阻力先停，保留露出的線材供後續處理。這是定位步驟。 [UltiMaker 送料器卡料與導管拆法](https://support.ultimaker.com/articles/Knowledge/1667411553831)
- 清除斷料後，檢查齒輪是否還有塑膠屑。恢復列印前，確認進退料順暢與噴嘴能連續出絲。 [Prusa 卡料排查與齒輪清理](https://help.prusa3d.com/article/clogged-nozzle-hotend-mini-mini_112011)
- 若 `Heating Failed` 仍會重現，先查加熱器和溫度回報，再用加熱退料。 [Marlin 加熱保護](https://marlinfw.org/docs/features/thermal_protection.html)

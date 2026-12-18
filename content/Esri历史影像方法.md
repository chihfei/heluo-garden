---
title: Esri 历史影像方法
tags: [方法, GIS]
aliases: [Esri方法]
---

# Esri 历史影像方法

Esri World Imagery Wayback：免费调用，不需要账号密钥，保留署名。瓦片地址：

```
https://wayback.maptiles.arcgis.com/arcgis/rest/services/World_Imagery/WMTS/1.0.0/default028mm/MapServer/tile/{release}/{z}/{y}/{x}
```

关键坑：版本日不等于拍摄日。相邻版本在某地可能没换影像——[[应天门片区]] 2016 与 2019 两版是同一期。严谨用法查元数据确认实际拍摄日。

授权边界：查看与研究引用免费保留署名；静态图商业分发需另行许可，付费产品印影像换 Sentinel-2/Landsat 开放影像。脚本：[wayback_panel.py](https://github.com/chihfei/catalog/blob/main/agents/muse/scripts/wayback_panel.py)。应用：[[龙门]]、[[定鼎门轴线]]。

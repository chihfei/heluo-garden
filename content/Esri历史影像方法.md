---
title: Esri 历史影像方法
tags: [方法, GIS]
aliases: [Esri方法, Wayback]
层: 方法
变奏: 
锚点: 
叙述者: 
状态: 实验中
---

# Esri 历史影像方法

格位：方法节点，不占 55 格——它是看格子的眼睛。应用：[[应天门片区]] 四期对照、[[龙门]] 四期对照、[[定鼎门轴线]] 绿廊判读。


应天门片区四联图用的方法，已固化为可复用脚本：[wayback_panel.py](https://github.com/chihfei/catalog/blob/main/agents/muse/scripts/wayback_panel.py)。
以后任何地点要历史影像对照，给中心坐标和年份即可，不用再手工拼瓦片。

## 怎么调用

```bash
python3 ~/workspace/scripts/wayback_panel.py \
  --lat 34.55556 --lon 112.46972 --title 龙门石窟 \
  --years 2014 2018 2022 2026 --width-km 3.2 \
  --out longmen-wayback-4panel.jpg
```

- `--lat/--lon`：中心点 WGS-84 坐标；`--width-km`：每格横向覆盖公里数（默认 3.2）。
- `--years`：目标年份，每年自动选该年年末前最后一个 Wayback 版本。
- 输出一张多格对照图，北向上，每格标注**中心点实际拍摄日**与版本发布日，
  两期若是同一张图会自动标注「与某年同图」。

## 原理（三步）

1. **版本目录**：`https://s3-us-west-2.amazonaws.com/config.maptiles.arcgis.com/waybackconfig.json`
   无需账号和密钥。截至 2026-12-18 共 200 个版本，2014-02-20 至 2026-12-17，
   每条含 release 编号、瓦片 URL 模板和元数据服务地址。
2. **瓦片**：`https://wayback.maptiles.arcgis.com/arcgis/rest/services/World_Imagery/WMTS/1.0.0/default028mm/MapServer/tile/{release}/{z}/{y}/{x}`
   普通 XYZ 瓦片，脚本按范围逐块下载拼接裁剪。
3. **拍摄日**：每个版本配一个元数据服务（`metadata.maptiles.arcgis.com`），
   用 `identify` 查中心点，返回 `SRC_DATE`（实际拍摄日）、来源与分辨率。
   **版本发布日不等于拍摄日**：应天门片区 2016 与 2019 两版实为同一期 2016-03-26 影像，
   只看发布日会误读三年。影像是镶嵌图，边缘地带拍摄日可能与中心点不同，引用须注明。

## 免费吗，边界在哪

- **查看与调用免费**：网页版（livingatlas.arcgis.com/wayback）和瓦片/目录/元数据接口
  都不需要账号密钥，个人研究、报告引用保留署名即可（图内已带
  Esri / Vantor (Maxar) / Earthstar Geographics 署名）。
- **导出与再分发受限**：官方 Export Tile Package 需 ArcGIS 组织账号，
  导出瓦片限 ArcGIS 内使用；派生数据（矢量/栅格）条款写明非商业。
  静态地图用在报告、演示、学术出版有明确许可，**商业变现与直接转售需另行许可**。
- 对研学产品的含义：内部研究、课程里展示对照图并署名，问题不大；
  若把影像印进收费手册/产品批量分发，先确认 Esri 条款或换开放影像
  （Sentinel-2、Landsat 分辨率粗但授权干净）做产品版，Wayback 只做研究版。

## 参考

- Wayback 应用与版本说明：https://www.esri.com/arcgis-blog/products/arcgis-living-atlas/imagery/create-more-with-world-imagery-wayback
- 导出条款：https://www.esri.com/arcgis-blog/products/arcgis-living-atlas/imagery/wayback-export
- 静态地图使用条款：https://doc.esri.com/en/arcgis-online/latest/reference/static-maps.html


## 在这座花园里的用法

每个地点节点的影像对照都走这条管线：给中心坐标与年份，自动选版本、查中心点实际拍摄日、拼图带署名，两期同图自动标注。判读纪律三条：用拍摄日不用发布日；季节不同绿度不直接比；镶嵌图边缘拍摄日可能与中心点不同，引用注明。授权边界决定产品形态：花园免费漫游用 Wayback 研究版并署名；付费产品印影像换 Sentinel-2/Landsat 开放影像。

相关：[[术语库精选]]（时空压缩 token 与影像判读是两种看世界的方式）、[[迷宫总览]]。

# 宁行 Cesium 离线服务（NexinMapCesiumServer）

基于 NexinMapDownload 的 **Tauri 2 + React** 桌面壳，用 **Rust** 实现原 CesiumOfflineServer 的离线地图 / 地形 / 3D Tiles 发布能力（不再依赖 Node）。

## 开发启动

```powershell
cd E:\code\NexinMapCesiumServer
npm ci --prefix frontend
npm run dev
```

- 桌面窗口：顶栏管理 + 内嵌原版经典界面
- 内置 HTTP：默认 `http://0.0.0.0:9080`（占用则顺延）
- 数据目录：`data/sqlite/{map,terrain,tileset}`（环境变量 `NEXINMAP_CESIUM_DATA`）
- 经典 UI：`web/`（环境变量 `NEXINMAP_CESIUM_WEB`；开发期可联接原 `public`）

## 经典界面（对齐原版）

内嵌 `http://127.0.0.1:9080/`：

- 地图 / 地形 / 模型卡片预览
- **其他地图**叠加与置顶 / 上 / 下 / 底顺序
- **UE/Unity** 加载 URL（TMS `tilemapresource.xml`、地形 `layer.json`）
- **3D Tiles** 参数、构件树、叠底图 / 地形
- 格式：`pak` / `mbtiles` / `db` / `rgbtiles` / `clt` / XYZ 目录与原始 terrain、3D Tiles 目录

## 兼容路由

- `GET /`、`/data-doc`
- `GET /getServerUrls`
- `GET /MapServer/{mbtiles|pak|xyz|db|rgbtiles}/{db}/…`
- `GET /DemServer/{pak|terrain}/{db}/…`
- `GET /TilesetServer/{db}/…`
- `GET /TMSServerPak|TMSServerMercator/{db}/…`（含 UE/Unity 用 XML）

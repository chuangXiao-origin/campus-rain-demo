# 河南工业大学莲花街校区开放地理数据

## 校区身份

河南工业大学官网「地图交通」明确列出：
- 莲花街校区：郑州市高新区莲花街100号，邮编450001。
- 嵩山路校区：郑州市中原区嵩山南路140号。
- 中原路校区：郑州市中原区中原西路195号。

来源：https://www.haut.edu.cn/ggfw/dtjt.htm （2026-12-02核验）
英文官网另明确 No. 100 Lianhua Street：https://www.haut.edu.cn/International.htm 。官网用于核对地址，没有把官网鸟瞰效果图当作开放矢量数据。

## 原始数据与来源

- 数据：OpenStreetMap，© OpenStreetMap contributors，ODbL 1.0。
- 原始响应：`campus-osm-raw.json`，完整的Overpass JSON（geometry、tags、OSM IDs、响应时间戳）。通过web_fetch获取后从工具保存的完整响应文本移除四行工具说明，未手工重画坐标。
- 查询：`campus-overpass.ql`。
- 实际可用接口：https://overpass.openstreetmap.fr/api/interpreter
- 数据库时间戳：2026-12-02T09:15:20Z；区域数据库时间戳：2026-12-02T03:34:33Z。
- 校区OSM对象：https://www.openstreetmap.org/way/738060180 ，原名「河南工业大学莲花街校区」，英文「Henan University of Technology Lianhua Street Campus」。
- 校区面源数据中14个坐标（13个不重复顶点加闭合点），保持原形。
- 导出文件：`../src/data/campus-base.json`，GeoJSON FeatureCollection，WGS84经度、纬度顺序 [longitude, latitude]，无GCJ-02/BD-09转换，未四舍五入或简化坐标。
- 转换脚本：`prepare-campus-data.py`；在项目根目录执行 `python data/prepare-campus-data.py` 可从保存的原始JSON重新生成。

GeoJSON属性保留原始分类标签，附加 `kind`, `osm_type`, `osm_id`, `name`（原图无名称时null）, `source=OpenStreetMap`, `source_url`, `upstream_source`。原OSM `source` 标签已移至 `upstream_source`，部分道路为 Maxar Premium Imagery，这表示社区绘制时所用影像来源，不表示本项目获得Maxar影像或实测精度。

实际获取请求URL：
https://overpass.openstreetmap.fr/api/interpreter?data=%5Bout%3Ajson%5D%5Btimeout%3A45%5D%3Bway%28738060180%29%3Bmap_to_area-%3E.campus%3B%28way%28738060180%29%3Bway%28area.campus%29%5Bhighway%5D%3Bway%28area.campus%29%5Bbuilding%5D%3Bway%28area.campus%29%5Bnatural%5D%3Bway%28area.campus%29%5Bleisure%5D%3Bway%28area.campus%29%5Bamenity%5D%3B%29%3Bout%20tags%20geom%3B

## 补充关系查询

- 原始响应：`campus-relations-raw.json`，保留唯一校内关系relation/10206589的成员角色和完整坐标。
- 补充数据库时间戳：2026-12-02T09:33:48Z；基础103个way保持原始响应时间戳。
- 完整关系查询：https://overpass.openstreetmap.fr/api/interpreter?data=%5Bout%3Ajson%5D%5Btimeout%3A25%5D%3Bway%28738060180%29%3Bmap_to_area-%3E.campus%3Brel%28area.campus%29%3Bout%20body%20geom%3B
- 校内建筑关系与医院核验查询：https://overpass.openstreetmap.fr/api/interpreter?data=%5Bout%3Ajson%5D%5Btimeout%3A25%5D%3Bway%28738060180%29%3Bmap_to_area-%3E.campus%3B%28rel%28area.campus%29%5Bbuilding%5D%3Bnwr%28area.campus%29%5Bamenity%3Dhospital%5D%3B%29%3Bout%20tags%20geom%3B
- 转换脚本自动读取基础响应与补充响应，重新生成104个要素；关系的四个inner保留为孔洞，未填满或重画成建筑。

## 中心、边界、数量

- 建议显示中心（由OSM边界包围盒中心推导，非实测校中心）：[113.5437452, 34.83231935]。
- 边界bbox：[113.5364748, 34.8284296, 113.5510156, 34.8362091]，顺序west, south, east, north。
- Leaflet中心：[34.83231935, 113.5437452]；边界fitBounds：[[34.8284296,113.5364748],[34.8362091,113.5510156]]。
- 共104个要素：1个校区边界面、52条道路、19个建筑面、2个水面、28个运动场地面、1个医院设施面、1个带4个内洞的步行区域面。
- 所有52条道路无name标签，50条highway=service、2条highway=footway。不能依据形状赋予真实路名。
- 建筑包含图书馆（amenity=library但无原name标签）、机电工程学院、3号教学楼、5号教学楼、4号楼、6号楼、9号楼、若干宿舍区。

## 可供业务绑定的六条校内路段

全部为OSM真实highway=service，均无name标签。演示名称为业务别名，不是OSM道路名称。几何均完整保存在GeoJSON。

|建议业务ID|业务别名|OSM way ID|点数|
|---|---|---:|---:|
|r1|演示路段A|738060207|5|
|r2|演示路段B|738060208|4|
|r3|演示路段C|738060210|3|
|r4|演示路段D|738060212|8|
|r5|演示路段E|738060214|7|
|r6|演示路段F|738060228|50|

已核验共享原始坐标连接：207–208、208–210、208–212、210–214、212–228、214–228。六路段的所有顶点都位于校区面内部，它们不是围墙或校外周边道路。OSM路段较长，业务展示可沿真实顶点分段，但应保留来源ID，且不能声称这些路段已有积水传感器数据。

## 数据缺口与使用范围

1. OSM是社区编辑的地理底图，无已证实的测绘精度、逐栋完整性或实时性。不得宣称米级实测。源标签、位数不等于精度。
2. 多个宿舍区在OSM中以较大的building=apartments多边形表达（如宿舍A/B/C/D/E区），可能是概括的建筑群范围，不宜宣传为逐栋准确轮廓。教学楼也可能是概括面，应按原数据保留并在需要精细定位时现场核验。
3. 本次导出以校区area内匹配的ways为主，不含点POI。补查relation/10206589后确认其真实标签为area=yes、highway=pedestrian、type=multipolygon，是中央南侧步行区域，不能称为建筑；已按kind=pedestrian_area导出1个Polygon（1个outer、4个inner），保留关系ID。校区area内的relation[building]查询返回0；本次可用19个建筑面并不等于全校建筑总数。
   补查医院way/1042548812仍仅有amenity=hospital、healthcare=hospital，无name标签。可将原面作为OSM医院设施展示，但无法从此数据确认医院正式名称；其bbox中心[113.5505667,34.8306445]仅供视图定位，不是实测入口或服务点。
4. Overpass area筛选会包含与校区相交但延伸到校外的完整way，导出未裁切；校门外少数道路会越过边界。地图上应依校区边界聚焦，六条推荐业务路段均在内部。
5. 无积水、水深、排水能力、坡度、通行权限、施工封闭和无障碍真实性资料。雨情/告警/路线权重仍应明确标识为模拟，不可由底图推断实况。
6. 推荐先用保存的GeoJSON形成无需网络的校园矢量底图；按需加载在线瓦片作背景。后续通过校方授权GIS、实地采集或合规OSM编辑补齐逐栋和道路名称。不要拿百度/高德GCJ-02/BD-09数值直接叠加WGS84底图。

## OSM数据署名及瓦片政策

官方资料：
- 瓦片政策：https://operations.osmfoundation.org/policies/tiles/
- 署名指南：https://osmfoundation.org/wiki/Licence/Attribution_Guidelines
- 数据许可说明：https://www.openstreetmap.org/copyright
- ODbL 1.0：https://opendatacommons.org/licenses/odbl/1-0/

本数据的公开使用应署名OpenStreetMap，并链接许可说明；本目录和GeoJSON元数据提供来源及许可。推荐地图角落始终可见：`© OpenStreetMap contributors`，链接 `https://www.openstreetmap.org/copyright`。不要被其他界面遮住。

如使用OSMF标准栅格瓦片：
- URL仅用 `https://tile.openstreetmap.org/{z}/{x}/{y}.png`。
- 允许普通用户当前视口的交互浏览；禁止批量下载、离线打包、全校多级预取及自动扫图。本任务未下载任何瓦片。
- 网页保留有效Referer；不要设置会完全去除Referer的Referrer-Policy。浏览器按浏览器默认User-Agent；原生客户端应设置可识别的应用User-Agent。
- 遵循HTTP缓存头；不能读取缓存头时至少缓存7天。不要默认发送no-cache头。
- 公共瓦片服务没有SLA，可能限流或阻断。发布时需要稳定可用性，推荐可切换服务商且符合其许可；需要离线则用本地GeoJSON、自托管或明确允许离线的提供方。

2026-12-02核验，政策可能更新；部署前应重读官方政策。

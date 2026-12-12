# CCAC 首页截图准备说明

本文用于准备 GitHub 仓库首页/组织首页中的 CCAC 界面截图。

## 当前选用情况

已放入 `docs/images/` 并用于首页“界面预览”：

| 文件名 | 用途 |
|---|---|
| `ccac-overview.png` | 设备总览 |
| `ccac-realtime.png` | 设备实时监视（局放） |
| `ccac-history.png` | 历史数据查询（光纤测温） |
| `ccac-alarms.png` | 告警查询与统计 |

暂不公开，已移至 `docs/images/_drafts/`：

| 文件名 | 原因 |
|---|---|
| `ccac-config.png` | 界面包含内部协议标识和模型字段，建议脱敏后再使用 |
| `ccac-debug.png` | 包含调试日志、设备 ID、IP、原始报文等，不适合公开 |
| `ccac-cid.png` | 包含本地文件路径、XML 内容和示例 IP，建议重新截取脱敏版本 |
| `ccac-dga.png` | 当前页面数据为空，建议补充演示数据后重拍 |
| `mb.png` | 暂未使用，可作为通用 Modbus 页面后续补充 |

> `_drafts` 目录已通过 `.gitignore` 排除，并带有“暂不公开”说明。请勿强制添加到公开仓库或发布包。

## 1. 推荐截图清单

建议优先准备 6 张，首页展示 4～6 张即可，避免图片过多影响加载。

| 序号 | 建议文件名 | 页面 | 重点展示内容 | 优先级 |
|---:|---|---|---|---|
| 1 | `ccac-overview.png` | 总览页 | 设备卡片、在线/预警/告警/离线状态、左侧设备树、告警提示 | 必须 |
| 2 | `ccac-realtime.png` | 设备实时页 | 实时数据表格、曲线/仪表、通信状态、更新时间 | 必须 |
| 3 | `ccac-dga.png` | 油色谱设备页 | 九组分柱状图、总烃趋势、三比值/大卫三角、谱图 | 推荐 |
| 4 | `ccac-history.png` | 历史查询页 | 时间范围、设备/通道选择、历史表格与趋势曲线 | 必须 |
| 5 | `ccac-alarms.png` | 告警页/告警弹窗 | 预警/告警等级、设备、测点、当前值、超限信息 | 必须 |
| 6 | `ccac-config.png` | 配置页面 | 监测单元/设备/通道/测点配置、模板、阈值、转发开关 | 推荐 |
| 7 | `ccac-debug.png` | 报文调试台 | 发送帧、接收帧、解析结果、指令下发 | 可选 |
| 8 | `ccac-cid.png` | 模型/CID 生成 | IED 名称、模型参数、生成结果 | 可选 |

如条件允许，可额外准备一张局放 PRPD/PRPS 页面截图，文件名建议为 `ccac-pd.png`。

## 2. 图片规格

- 分辨率：建议 `1920 × 1080` 或 `2560 × 1440`，统一为 16:9。
- 格式：优先 PNG；如文件过大可转为高质量 JPG/WebP。
- 单张大小：建议控制在 500 KB～1 MB 以内。
- 主题：统一使用深色工业风主题，避免同一组截图深浅主题混用。
- 语言：统一中文或统一英文，不要中英文混排。
- 浏览器：建议只保留页面内容，裁掉浏览器标签栏、地址栏、书签栏和任务栏。
- 缩放：保持 100% 或统一缩放比例，避免字体大小不一致。
- 边框：可加细边框或轻微阴影，但不要添加大面积水印。

## 3. 脱敏要求

截图用于公开仓库，必须使用演示数据或完成脱敏：

- 不出现真实变电站名称、客户名称、项目名称。
- 不出现真实设备名称、设备编号、传感器编号。
- 不出现内网 IP、端口拓扑、主机名、域名、CAG 地址。
- 不出现授权码、主机标识、数据库地址、数据库用户名和口令。
- 不出现浏览器书签、历史记录、下载记录、通知、即时通讯消息。
- 不出现开发者工具、日志中的密钥、配置文件绝对路径。
- 建议统一使用“演示站”“示例设备”“192.0.2.x”等测试信息。

## 4. 文件放置位置

### 如果 README 位于独立仓库根目录

```text
ccac/
├── README.md
└── docs/
    └── images/
        ├── ccac-overview.png
        ├── ccac-realtime.png
        ├── ccac-dga.png
        ├── ccac-history.png
        ├── ccac-alarms.png
        ├── ccac-config.png
        └── ccac-debug.png
```

README 中使用：

```markdown
![CCAC 总览](docs/images/ccac-overview.png)
```

### 如果 README 是组织首页 `.github/profile/README.md`

建议放到：

```text
.github/
└── profile/
    ├── README.md
    └── images/
        ├── ccac-overview.png
        └── ...
```

README 中使用：

```markdown
![CCAC 总览](images/ccac-overview.png)
```

### 如果使用单仓库发布 5 个程序

```text
microgrid-monitoring-system/
├── README.md
└── docs/
    └── images/
        └── ccac-*.png
```

## 5. 首页布局建议

推荐结构：

```markdown
## 界面预览

> 以下截图使用演示数据，已隐去现场信息。

![CCAC 总览](docs/images/ccac-overview.png)

| 设备实时监视 | 历史与告警 |
| --- | --- |
| ![设备实时监视](docs/images/ccac-realtime.png) | ![历史与告警](docs/images/ccac-history.png) |

| 配置管理 | 报文调试 |
| --- | --- |
| ![配置管理](docs/images/ccac-config.png) | ![报文调试](docs/images/ccac-debug.png) |
```

如需展示油色谱或局放页面，可再加一行两列图片。

## 6. 可选：动态演示

- 实时刷新、告警弹窗等可制作 5～10 秒 GIF/WebP。
- 建议宽度不超过 1280 px，文件不超过 5 MB。
- 动态图只放 1 张，避免首页过重。

## 7. 交付前检查

- [ ] 图片名称与 README 引用路径一致。
- [ ] 所有截图均为演示数据，无真实站点和客户信息。
- [ ] 无授权码、数据库口令、内网 IP、主机标识。
- [ ] 图片宽度一致，主题一致，语言一致。
- [ ] 单张图片大小已压缩。
- [ ] 在 GitHub 预览中检查图片是否正常显示。

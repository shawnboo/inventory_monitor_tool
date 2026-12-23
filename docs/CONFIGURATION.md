# 配置说明

[返回项目首页](../README.md)

## 1. 原 v14 与推荐发布版的区别

| 配置 | 原 v14 实际行为 | 建议发布行为 |
|---|---|---|
| 数据库用户名 / 密码 | `USER` / `PASSWORD` 在脚本中硬编码 | 移除明文，改为读取进程环境变量 |
| Host / Service | 支持环境变量，但有环境专用默认值 | 删除内网默认值，要求明确配置 |
| Port | 支持 `IKEA_DB_PORT`，默认 1521 | 可保留通用默认端口 |
| `.env` 文件 | 不会自动读取 | 示例文件不等于加载功能；通过系统环境配置即可 |
| Oracle Client | `ORACLE_CLIENT_LIB_DIR` | 使用本机安装路径，不提交客户端文件 |
| 本地数据目录 | `IKEA_DASHBOARD_DATA_DIR` | 使用获批可写目录，禁止提交运行数据 |

**本资料包没有修改原脚本。以下是维护者发布前需应用的代码片段，不是原版本已支持的行为。**

## 2. 推荐凭据改造

将原脚本顶部的 Host、Service、User、Password 配置替换为下面的环境变量配置；不要复制原来的默认值：

```python
HOST = os.environ["IKEA_DB_HOST"]
SERVICE = os.environ["IKEA_DB_SERVICE"]
PORT = int(os.environ.get("IKEA_DB_PORT", "1521"))
USER = os.environ["IKEA_DB_USER"]
PASSWORD = os.environ["IKEA_DB_PASSWORD"]
```

这样缺失配置会明确失败，不会意外连接原内网地址。同步修改凭据校验的报错文案，使其提示配置环境变量，而非填写代码。

### Windows PowerShell：运行环境示例

以下均为占位示例，不是真实配置。密码只应在受控本机设置；正式使用建议遵循组织的凭据管理方案，避免把真实密码留在共享终端历史中。

```powershell
$env:IKEA_DB_HOST = "db.example.invalid"
$env:IKEA_DB_SERVICE = "WAREHOUSE_SERVICE"
$env:IKEA_DB_PORT = "1521"
$env:IKEA_DB_USER = "READ_ONLY_USER"
$env:IKEA_DB_PASSWORD = "REPLACE_WITH_LOCAL_SECRET"
# 仅需要 Thick 模式时配置本机路径：
# $env:ORACLE_CLIENT_LIB_DIR = "C:\Oracle\instantclient"
# 可选：
# $env:IKEA_DASHBOARD_DATA_DIR = "C:\WarehouseDashboardData"
python dashboard.py
```

### macOS / Linux：运行环境示例

```bash
export IKEA_DB_HOST='db.example.invalid'
export IKEA_DB_SERVICE='WAREHOUSE_SERVICE'
export IKEA_DB_USER='READ_ONLY_USER'
export IKEA_DB_PASSWORD='REPLACE_WITH_LOCAL_SECRET'
python dashboard.py
```

环境变量名保留现有项目兼容前缀；它们并不表明企业官方背书。若维护者统一改名，需同时更新源码与文档。

## 3. 管理规则

默认值是试运行参数，不是行业通用标准：

| 规则 | 默认值 | 含义 |
|---|---:|---|
| 高覆盖阈值 | 26 周 | 历史支持销售周数超过此值生成检查项 |
| 长期在库阈值 | 90 天 | 仅非 PICKING，且首次入库日期已确认 |
| 拣货区覆盖阈值 | 3 天 | 用历史周均拣货换算参考覆盖天数 |
| 低装载检查阈值 | 0.3 m³ / 托盘 | 结合完整托盘、同商品多托盘及区域限制 |
| 数据过期阈值 | 15 分钟 | 距上次成功刷新超过此值时提示 |
| 已确认首次入库日期 | 否 | 默认关闭正式库龄监控，先确认 `g08pdate` 含义 |
| 容量记录 | `[]` | 未配置人工容量 |

旧存储结构中仍可有 `return_days` 兼容字段；退货在库超阈值已从当前监控与设置界面移除，不应描述为有效规则。

## 4. 容量 JSON 是什么

容量 JSON 用于「趋势与容量」下的**人工区域容量表**：

- 剩余容量 = `total - occupied`
- 占用率 = `occupied / total × 100%`

它不改动 Oracle 库存，不改变 NetVol 或告警，也不会从载具数自动推算库位占用。自动刷新库存不会更新人工填写的占用数量。

### 字段说明

| 字段 | 填写方式 |
|---|---|
| `area` | 区域名称；最好与租赁区域筛选值完全一致 |
| `total` | 该区域可使用的总容量，必须大于零 |
| `occupied` | 实际已占用数量；必须介于零和总容量之间 |
| `unit` | 如 `存储位`、`托盘位`；分子与分母单位必须相同 |
| `as_of` | 这组人工数据的真实采集时间，建议 `YYYY-MM-DD HH:mm` |

每个区域只能填写一条记录。以下为演示值，必须替换为现场数据：

```json
[
  {
    "area": "SILO",
    "total": 1000,
    "occupied": 800,
    "unit": "存储位",
    "as_of": "2026-12-23 09:00"
  },
  {
    "area": "Contract_Area",
    "total": 500,
    "occupied": 350,
    "unit": "托盘位",
    "as_of": "2026-12-23 09:00"
  }
]
```

第一条剩余 200 个存储位、占用率 80%；第二条剩余 150 个托盘位、占用率 70%。不同单位和存储系统不要直接合并解释。

不使用容量管理时保留 `[]`。修改后点击「保存管理设置」。设置保存到本机 SQLite，不会自动同步其他电脑。

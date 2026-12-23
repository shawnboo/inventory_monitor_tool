# 安装与启动

[返回项目首页](../README.md)

## 1. 前置条件

1. 持有数据库访问和源代码发布的合法授权。
2. 安装适合当前 `python-oracledb` 与 Oracle 环境的 Python。源码使用 Python 3.9+ 语法，但驱动的具体版本支持范围应以其官方文档和现场验证为准。
3. 能通过公司批准的网络方式访问数据库，不绕过 VPN、防火墙或权限控制。
4. 需要 Thick 模式时安装与 Python 位数匹配的 Oracle Instant Client。
5. 允许浏览器加载 ECharts、Tailwind 与项目字体资源，或由维护者合法替换为本地资源。
6. 脚本目录或指定数据目录可写。

## 2. 创建环境

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

若组织的执行策略禁止激活脚本，可不修改系统策略，直接使用虚拟环境解释器：

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe dashboard.py
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## 3. 配置与运行

本模板没有应用源码；将经过审查的公开版本放为 `dashboard.py` 后再运行。账号配置请先阅读 [配置说明](CONFIGURATION.md)。

```bash
python dashboard.py
```

脚本会安装缺失的 `oracledb` 驱动，但建议在运行前主动安装，避免启动时等待软件源。模板 `requirements.txt` 未锁定版本，维护者应在验证后固定兼容版本以便复现。

启动后：

1. 控制台显示本机页面地址，浏览器自动打开。
2. 首次进入页面会执行库存与周数查询。
3. 成功后可进行筛选、查看图表、管理任务及导出。
4. 保持 Python 进程运行；按 `Ctrl+C` 停止服务。

如果浏览器未自动打开，将控制台显示的地址粘贴到同一台电脑的浏览器。不要使用固定示例端口代替实际端口。

## 4. 本地运行数据

默认在脚本旁创建：

```text
warehouse_dashboard_data/
└── management.sqlite3
```

这里保存人工规则、任务及变更历史、每日库存快照。关闭程序后数据仍保留；删除或更换目录会导致新的实例不再看到旧数据。

可通过 `IKEA_DASHBOARD_DATA_DIR` 指定公司批准的可写目录。备份时建议先停止程序，并避免将备份上传 GitHub。

## 5. 依赖范围

- 外部 Python 包：`oracledb`。
- Python 标准库：HTTP 服务、SQLite、ZIP / XML、线程、JSON、Decimal 等。
- 浏览器：JavaScript、Web Worker、ResizeObserver 等；后台线程不可用时有索引模式降级。
- Excel 导出由标准库构建 `.xlsx`，运行时不需要 pandas 或 openpyxl。

当前交付不包含 Docker、Streamlit、云端部署、登录认证、示例数据库或自动化 CI。不要把这些能力当作已提供功能。

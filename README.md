# Warehouse Stock Dashboard

**仓储库存分析与运营行动看板 · Python + Oracle + 浏览器交互**

将净库存体积、历史支持销售周数、库龄、补货检查与异常任务放在同一界面中，支持点击钻取、Excel 导出和周期性数据库刷新。

> **发布前必读**：当前本地 v14 脚本含硬编码数据库账号和密码，以及特定环境连接与 SQL 配置。**不要直接上传原脚本**。本资料包只提供文档和仓库模板，不含应用源码、库存截图或本地数据库。请先完成 [发布检查清单](docs/PUBLISHING.md)，再添加经过审查的源码。
>
> 本项目为独立开发的仓储辅助工具，不代表任何企业官方产品。代码、SQL、商标、字体、截图及业务资料的发布权限须由仓库维护者确认。

## 文档导航

| 文档 | 内容 |
|---|---|
| [安装与启动](docs/INSTALLATION.md) | Python、Oracle 驱动、客户端及启动方式 |
| [配置说明](docs/CONFIGURATION.md) | 原版本配置、发布版凭据改造、容量 JSON |
| [使用指南](docs/USER_GUIDE.md) | 模块分组、图表联动、异常处理和导出 |
| [指标与规则](docs/METRICS.md) | NetVol、周数、库龄、监控范围及显示精度 |
| [技术架构](docs/ARCHITECTURE.md) | 本机 HTTP、Oracle、SQLite、Web Worker |
| [排障指南](docs/TROUBLESHOOTING.md) | 连接、刷新、页面冻结、图表及持久化问题 |
| [发布检查](docs/PUBLISHING.md) | 脱敏、权限、Git 历史、许可证与发布步骤 |
| [版本记录](CHANGELOG.md) | 当前能力及迭代摘要 |
| [贡献指南](CONTRIBUTING.md) | 修改流程和验证清单 |
| [安全策略](SECURITY.md) | 凭据、本地数据及漏洞报告 |

## 功能总览

### 组一 · 库存分析

- **库存总览**：NetVol、载具数、商品数、主数据完整性；租赁区域、RACK、区域类型、入库类型和 RangeType 图表。
- **库存支持销售周数**：Parcel / Truck 堆叠柱图、区间占比饼图及 RangeType × 周数矩阵。
- **库龄分析**：细分库龄、RangeType 堆叠柱图、库龄占比饼图；缺失日期与未来日期单独提示。
- **趋势与容量**：每日最后一次成功刷新快照；人工区域容量与占用率。
- **库存明细**：搜索、排序、分页、筛选全部记录的 `.xlsx` 导出。

### 组二 · 运营行动

- **今日关注与补货**：高覆盖、近 35 天无有效拣货、长期在库、低装载合托检查、数据异常分别呈现。
- 异常表可折叠、按重要性排序，左侧目录快速跳转。
- 补货检查独立展示，避免重复列入其他异常表；与任务闭环共用处理记录。
- 支持负责人、状态、备注和变更历史；各类异常可单独导出。
- 右下角提供快速返回模块导航按钮。

### 组三 · 数据与配置

- **数据可信度**：字段完整率、异常记录、候选业务键重复组和两份查询的全仓对账。
- **管理设置**：可调试运行阈值、首次入库日期确认及人工容量 JSON。

### 通用体验

- 顶部蓝色区域固定，刷新入口和时间保持可见。
- 手动强制刷新、每 5 分钟自动刷新，可暂停。
- 查询失败保留上次成功快照；提示过期数据。
- Web Worker 后台分析、货号 / 托盘索引和结果缓存。
- 计算保留原精度；页面及 Excel 最终数值使用两位小数四舍五入。

## 快速开始

**此模板不含 `dashboard.py`，不能直接运行。** 先审查并脱敏本地 v14 源码，再将发布用脚本命名为 `dashboard.py` 放在仓库根目录。该名字只是建议的公开入口名，并非已提供的文件。

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS / Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python dashboard.py
```

- 当前脚本自身使用 Python 3.9+ 语法；**实际 Python / python-oracledb / Oracle Client 组合须在目标环境验证**。
- 需要合法授权的 Oracle 只读账号及可访问的业务数据库。
- 原 SQL 依赖特定 WMS 表和字段，不是适用于任意 Oracle 数据库的通用示例。
- 浏览器自动打开本机页面；保持 Python 进程运行。控制台输出实际端口，端口不是固定值。
- 某些 Oracle 版本、认证或网络加密配置可能需要 Thick 模式和 Oracle Instant Client。

> 原 v14 **不读取用户名 / 密码环境变量，也不自动加载 `.env`**。模板中的 `.env.example` 只说明发布版建议配置；必须按 [配置说明](docs/CONFIGURATION.md) 修改源码并设置进程环境变量后才有效。

## 建议仓库结构

```text
warehouse-stock-dashboard/
├── README.md
├── dashboard.py                 # 审查、脱敏后由维护者添加；本资料包不包含
├── requirements.txt
├── .env.example                 # 仅示例，原脚本不会自动读取
├── .gitignore
├── .gitattributes
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── docs/
│   ├── INSTALLATION.md
│   ├── CONFIGURATION.md
│   ├── USER_GUIDE.md
│   ├── METRICS.md
│   ├── ARCHITECTURE.md
│   ├── TROUBLESHOOTING.md
│   ├── PUBLISHING.md
│   └── screenshots/
│       └── README.md
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    └── pull_request_template.md
```

## 数据与安全边界

- 应用只监听本机回环地址；**不是具有账户、角色权限和审计体系的多人 Web 服务**。
- Oracle 查询使用只读事务；人工规则、日快照和任务写入本机 SQLite。
- 不执行自动移库、合托、补货或库存处置。
- 本地数据、Excel、日志和截图可能包含敏感业务信息，不应提交到 Git。
- 展示使用外部图表 / 样式 / 字体资源；公开发布前须审查可用性、许可及企业域名依赖。
- 本工具不能替代 WMS、实物盘点或正式补货执行系统。

## 验证状态

开发过程中执行过 Python / JavaScript 语法检查、计算一致性、Worker 与缓存、Excel 读回、导航及图表联动测试；使用合成数据检查了大批量记录。

这些结果不代表已建立 GitHub CI，也不等同于在所有浏览器、操作系统和 Oracle 环境完成验收。发布前需在授权目标环境做连接、口径、性能和界面测试。

## 截图

本模板未包含真实业务截图。请参考 [截图规范](docs/screenshots/README.md)，只添加合成或经过授权脱敏的图片。

## 许可证

**尚未指定开源许可证。** 文档包不附带 `LICENSE`，也不宣称企业代码或素材已获准开源。取得权利人批准后，维护者再选择适当许可证并在仓库添加 `LICENSE`。详见 [发布检查](docs/PUBLISHING.md)。

## 工具预览

- 首页
![首页](./工具预览/首页.png)

- 库存支持销售周数
![库存支持销售周数](./工具预览/库存支持销售周数.png)

- 库龄结构
![库龄结构](./工具预览/库龄结构.png)

- 运作关注页
![运作关注页](./工具预览/运作关注页.png)

![运作关注页-明细](./工具预览/运作关注页-明细.png)

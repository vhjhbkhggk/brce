# MeizhiLink Navigator

MeizhiLink Navigator 是一个专注于美妆时尚与直播电商领域的技术资源导航与工具链聚合平台。该项目面向美妆行业从业者、直播运营团队、数据分析师以及独立开发者，旨在解决行业信息分散、工具链不统一、合规资源获取成本高等问题。通过结构化整理与自动化检测脚本，本项目提供一站式的技术资源索引与状态监控能力，降低团队在业务扩张过程中的信息检索与基础设施维护成本。

本项目并非简单的网址收藏夹，而是一个具备主动检测能力的资源网关。系统后台会定期对收录的域名进行可用性、响应延迟、SSL 证书有效期等多项技术指标进行探测，并将结果以可视化面板的形式呈现。项目核心定位是成为美妆直播电商领域的技术基础设施地图，帮助技术负责人快速定位可用的服务入口，规避因域名失效或合规风险导致的业务中断。

## 功能概览

- **资源状态实时监测**：对收录的所有业务域名进行 HTTP/HTTPS 可用性探测，支持自定义检测频率与告警阈值，当目标服务异常时通过 Webhook 触发通知。

- **域名合规性扫描**：自动检测各资源域名的备案信息、Whois 过期时间以及域名注册商变更记录，辅助运维团队提前规避合规风险。

- **业务域名分类管理**：支持将资源按业务域（如直播推流、数据中台、素材库、赛事系统）进行标签化分类，并提供多级标签筛选与全文检索功能。

- **访问链路质量分析**：基于分布式探测节点，周期性采集各域名的全国平均响应时间、丢包率及可用率，生成 SLA 报表。

- **资源变更历史追踪**：记录每个域名解析记录的变更历史，包括 A 记录、CNAME 记录和 TTL 变动，便于故障回溯与审计。

- **快速部署与内网穿透**：内置轻量级 Web 服务，支持一键启动本地导航门户，并可通过内网穿透工具实现临时公网访问，方便团队内部分享。

- **数据导出与集成能力**：支持将检测结果以 JSON、CSV 格式导出，并提供 Prometheus Exporter 接口，便于与现有监控系统（如 Grafana、Zabbix）集成。

- **多用户权限管理**：基于角色的访问控制（RBAC），支持管理员、运维、访客三级权限划分，不同角色可查看的资源指标维度不同。

## 应用场景

- **直播电商运营团队的日常巡检**：运营人员每日开盘前，通过项目内置的仪表盘快速核验推流域名、互动域名、商品域名是否可达，确保直播过程中不会因域名解析异常导致推流中断或商品加载失败。结合自动告警功能，可在问题发生前主动介入。

- **美妆品牌技术中台的资源治理**：品牌方拥有多条业务线（官网、私域商城、直播活动页、KOL 素材分发），技术中台团队利用本项目的分类管理与历史追踪功能，统一管理所有外链资源，定期输出域名健康度报告，为管理层决策提供数据依据。

- **数据分析师的外部数据采集**：分析师需要从多个公开赛事平台及榜单站点采集行业趋势数据。本项目提供的可用性检测和响应时间统计，帮助分析师筛选出稳定性最高的数据源节点，优化爬虫任务的调度策略，提高数据采集成功率。

- **独立开发者或小微团队的基础设施选型**：初创团队在搭建美妆社区或直播工具时，缺少专业的运维人力。通过本项目预置的资源列表和检测脚本，可快速验证第三方服务（如 OSS、CDN、RTC）的可用性，避免踩坑过期域名或被封禁的服务入口。

## 快速开始

以下步骤将引导您在本地环境快速启动 MeizhiLink Navigator 服务。

```bash
# 1. 克隆项目仓库至本地
git clone https://github.com/meizhilink/navigator.git
cd navigator

# 2. 安装项目依赖（使用 Python 虚拟环境）
python3 -m venv venv
source venv/bin/activate  # Windows 用户请使用 venv\Scripts\activate
pip install -r requirements.txt

# 3. 初始化配置文件与资源数据库
cp config.example.yaml config.yaml
python scripts/init_db.py --seed resources/seed.yaml

# 4. 启动本地 Web 服务（默认监听 8080 端口）
python app.py --port 8080 --host 0.0.0.0

# 服务启动后，访问 http://localhost:8080 即可查看导航面板。
# 如需后台持续运行，可使用 nohup 或 systemd 托管。
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---|---|---|
| Python | 3.9 及以上 | 项目核心运行环境，用于后端 API 服务及检测脚本 |
| pip | 22.0 及以上 | Python 包管理工具，用于安装 requirements.txt 中列出的依赖库 |
| SQLite | 3.35 及以上 | 默认嵌入式数据库，存储域名信息、检测历史与用户配置；生产环境可切换至 PostgreSQL |
| Redis | 6.0 及以上 | 可选依赖，用于缓存检测结果与分布式任务锁；若未安装，程序将降级使用内存缓存 |
| gunicorn | 20.1 及以上 | 生产环境推荐的 WSGI 服务器，用于多进程处理 HTTP 请求 |
| curl | 7.68 及以上 | 用于执行实际 HTTP 探测的系统工具，程序会调用系统 curl 命令进行网络请求 |
| cron / systemd-timer | 任意稳定版本 | 用于定时触发后台巡检任务，需确保系统具备定时任务调度能力 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|---|---|---|
| 用户手册 | docs/user-guide/ | 如何登录、配置告警、查看仪表盘、导出报表；面向运营及产品人员 |
| 运维手册 | docs/ops-guide/ | 如何部署高可用集群、配置反向代理、调整检测超时参数、备份数据库；面向系统管理员 |
| 开发者文档 | docs/developer-guide/ | 如何扩展新的检测协议（如 TCP 检测、DNS 递归检测）、自定义告警规则、贡献检测脚本；面向贡献者 |
| API 参考 | docs/api-reference/ | 资源列表查询、检测结果拉取、状态更新等 RESTful API 的请求/响应格式与错误码说明；面向集成开发人员 |
| 架构设计 | docs/architecture/ | 项目整体模块划分、数据流示意图、任务队列设计、扩展性考量；面向架构师与技术负责人 |

## 资源列表

业务门户类

meizhiliansheshoubang.asia

meizhiliantuijian.asia

meizhilianzhibo.asia

meizhilianzhugongbang.asia

赛事数据类

puchaobisaijieguo.asia

puchaofenxi.asia

## 项目结构

```
navigator/
├── app.py                          # Web 服务主入口，初始化 Flask 应用与路由注册
├── config.yaml                     # 全局配置文件（含检测间隔、超时阈值、邮件告警参数）
├── requirements.txt                # Python 依赖清单（Flask, requests, redis-py, pyyaml 等）
├── core/                           # 核心业务逻辑模块
│   ├── detector.py                 # 异步 HTTP 探测引擎，管理探测任务队列与并发控制
│   ├── monitor.py                  # 状态机与告警评估器，判定域名状态并触发通知
│   └── scheduler.py                # 基于 APScheduler 的定时任务调度器，编排每日/每小时检测任务
├── models/                         # 数据模型与 ORM 映射
│   ├── domain.py                   # 域名实体模型（URL、分类、标签、备注、创建时间）
│   ├── record.py                   # 检测结果记录模型（响应码、响应时间、检测时间、异常信息）
│   └── user.py                     # 用户与角色模型（用于 RBAC 权限控制）
├── routes/                         # HTTP 路由层，处理 API 请求与页面渲染
│   ├── api_v1.py                   # RESTful API 端点（资源查询、状态更新、历史拉取）
│   └── web_ui.py                   # 管理后台页面路由（仪表盘、资源列表、配置页面）
├── scripts/                        # 辅助脚本与运维工具
│   ├── init_db.py                  # 初始化数据库表结构并加载种子数据
│   ├── seed.yaml                   # 种子数据文件，包含预置的域名列表与分类
│   └── export_metrics.py           # 导出 Prometheus 格式指标数据的独立脚本
├── static/                         # 前端静态资源（CSS 样式表、JavaScript 图表库、Logo 图标）
│   ├── css/                        # 基于 Bootstrap 5 的自定义样式
│   └── js/                         # ECharts 仪表盘交互逻辑与 AJAX 数据刷新
├── templates/                      # Jinja2 HTML 模板
│   ├── dashboard.html              # 主监控仪表盘，展示全局可用率与响应时间趋势
│   └── resources.html              # 资源列表管理页面，支持标签筛选与手动探测触发
├── tests/                          # 单元测试与集成测试用例
│   ├── test_detector.py            # 模拟网络异常、超时、重定向场景的测试套件
│   └── test_api.py                 # API 端点功能测试，验证鉴权与参数校验逻辑
└── docs/                           # 完整项目文档（用户手册、运维指南、API 参考）
    ├── user-guide/                 
    ├── ops-guide/                  
    └── api-reference/              
```

## 贡献指南

1. 在 GitHub 仓库中提交 Issue 描述您发现的缺陷或期望新增的功能，等待项目维护者确认需求合理性。对于紧急缺陷，请附带复现步骤、环境信息与相关日志片段。

2. Fork 本仓库至个人账号，在 dev 分支上创建以 feature/ 或 fix/ 为前缀的专题分支，确保代码风格遵循 PEP 8 规范，并为新增的函数或类编写必要的 docstring。

3. 编写单元测试覆盖新增或修改的代码逻辑，保证所有测试用例在本地通过（执行 pytest 命令）。若涉及外部 API 调用，请使用 unittest.mock 进行模拟，避免污染真实数据。

4. 更新 docs/ 目录下对应的文档文件，同步说明新增功能的使用方法或配置参数变更。若引入新的依赖项，务必更新 requirements.txt 文件并在安装要求表格中补充说明。

5. 提交 Pull Request 至本仓库的 main 分支，PR 描述中需关联对应的 Issue 编号，并简要总结改动内容、测试覆盖情况及是否包含破坏性变更。PR 合并前需通过 CI 流水线的检查（包括 lint 与单元测试）。

## 常见问题

**问：检测脚本执行时出现「curl: (6) Could not resolve host」错误，但手动 curl 可以正常访问，如何排查？**

答：该问题通常由系统 DNS 缓存或检测脚本使用的独立 DNS 配置引起。请检查运行检测脚本的机器是否配置了可靠的 DNS 服务器（如 114.114.114.114 或 8.8.8.8）。此外，确认 config.yaml 中 dns_timeout 参数设置是否过短（建议不低于 5 秒）。若问题依旧，可尝试在检测命令中强制指定 DNS 解析器，修改 core/detector.py 中的 curl 参数，添加 --dns-servers 选项。

**问：项目是否支持 HTTPS 证书过期检测？如何配置告警阈值？**

答：支持。系统在每次 HTTP 探测时会自动提取 SSL 证书的过期时间戳。您可以在 config.yaml 的 alert 段落中设置 cert_expire_threshold_days 字段，默认值为 7 天。当证书剩余有效期低于该值时，会触发警告级别告警；若证书已过期，则触发严重级别告警。告警通知目前支持邮件和飞书 Webhook 两种通道。

**问：数据库从 SQLite 迁移到 PostgreSQL 时需要注意哪些事项？**

答：首先确保 PostgreSQL 版本不低于 12，并创建对应的数据库和用户。迁移前需修改 config.yaml 中的 database 连接串为 postgresql:// 格式。部分 SQLite 特有的 SQL 语法（如 REPLACE INTO）需改为 PostgreSQL 的 ON CONFLICT 子句，建议使用 SQLAlchemy 的 ORM 层来统一处理，避免直接书写原生 SQL。项目 models/ 目录下的所有模型均已通过 SQLAlchemy 声明式基类定义，理论上仅需更换驱动即可平滑迁移，但建议在测试环境先行验证所有查询接口的兼容性。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-25 01:30:17

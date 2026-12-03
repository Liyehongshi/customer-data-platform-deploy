# customer-data-platform-deploy

客户数据中台一键部署包，含教务演示、自动血缘采集和 OpenMetadata 中文语义搜索。

[下载部署包 ZIP](./customer-platform-release-om2.1.1-semantic.zip) · [查看提交记录](https://github.com/Liyehongshi/customer-data-platform-deploy/commits/main/)

在 GitHub 文件页点击右上角的下载按钮。解压 ZIP 后，进入包含 `README.md`、`scripts` 和 `compose.apps.yaml` 的 `customer-platform-release` 目录。包内的 `README.md` 还包含 Linux 现场安装、Doris 跨主机部署和内网访问的完整配置。

## 组件与分工

| 组件 | 版本 | 在这套部署中的用途 |
| --- | --- | --- |
| Apache SeaTunnel | 3.1.0 | 运行在 DolphinScheduler Worker 中，将教务文件导入 Doris |
| Apache DolphinScheduler | 3.4.3 | 调度导入和 SQL 任务，查看工作流实例与日志 |
| Apache Doris | 3.0.8 | 存储教务明细，执行 SQL 加工并给报表提供查询 |
| OpenMetadata | 2.1.1 | 采集表结构，查看目录和血缘，测试数据源连接 |
| Apache Superset | 6.1.0 | 连接 Doris，基于加工后的数据建图表和报表 |
| Airflow | 随 OpenMetadata 2.1.1 配套 | 执行 OpenMetadata 网页发起的连接测试和采集任务 |

## 本机快速启动

准备 Docker Desktop 或 Docker Engine、Docker Compose **2.24.4+** 和 Python **3.10+**。确保 Docker 已运行，首次安装可联网拉取镜像。Windows 下使用 Linux 容器。语义搜索模式当前按 Linux x86-64 容器配置。

在解压后的发布包目录运行：

```powershell
python scripts/deploy-fresh-local.py
```

Linux 如果使用 `python3`，把命令里的 `python` 换成 `python3`。首次运行会初始化该 Compose 项目专用的数据卷和凭据，再导入示例、运行工作流并采集元数据。也可以在首次部署时加 `--empty`，启动空环境。

### 本机访问地址

| 入口 | 默认地址或端口 |
| --- | --- |
| DolphinScheduler | [127.0.0.1:12345/dolphinscheduler/ui](http://127.0.0.1:12345/dolphinscheduler/ui) |
| OpenMetadata | [127.0.0.1:8585](http://127.0.0.1:8585) |
| Superset | [127.0.0.1:8088](http://127.0.0.1:8088) |
| OpenMetadata Airflow | [127.0.0.1:8080](http://127.0.0.1:8080) |
| Doris FE SQL | `127.0.0.1:9030` |
| Doris FE Stream Load | `127.0.0.1:8030` |

默认项目名为 `customer-platform-fresh31`，配置位于 `local-instances/customer-platform-fresh31/`。Superset 的 `admin` 密码在 `superset-admin-password.txt`。Airflow 的 `admin` 密码为 `airflow.env` 中的 `OM_AIRFLOW_PASSWORD`。日常从 OpenMetadata 操作采集时无需登录 Airflow。默认入口绑定本机回环地址。

## 自动补血缘与教务账号

新建 OpenMetadata Doris 服务时，服务名可自定义。同一个部署内请填写 `doris-fe:9030`。采集完 `school_file_demo` 的目标表和上游表后，血缘采集器会把已保存的 DolphinScheduler SQL 血缘补到新服务。无需修改服务映射或重跑已采集的工作流。结果通常在下一轮轮询后出现。

采集项目使用 `doris_host_port` 配置 Doris 连接地址，并发现具有相同地址的 OpenMetadata Doris 服务。内网域名、宿主机地址等不同连接地址需要使用统一地址再做自动发现。旧的 `service` 配置仍可按原方式运行。升级首次启用自动发现时，会回查配置的 `lookback_hours` 窗口，默认 24 小时。已保存的 SQL 随血缘状态卷保留，之后新增服务也可以补采。

新实例的教务只读账号为 `school_read`，写入账号为 `school_write`。每个实例分别生成 12 位随机十六进制密码，保存在 `local-instances/<项目名>/school-demo-doris.json` 中的 `reader` 和 `writer` 字段。已有实例保留原有账号和凭据。生产环境使用现场管理的服务账号。

## 教务演示验收

1. **DolphinScheduler**。打开教务项目，查看工作流实例，确认 SeaTunnel 导入和 Doris SQL 节点成功。
2. **Doris**。检查 `school_file_demo`。示例包含 4 名学生、3 名老师、3 门课程和 58 条成绩，`ads_student_course_scores` 联合表应有 58 行。
3. **OpenMetadata**。搜索 `ads_student_course_scores`，打开「血缘关系」，确认有 4 条上游表级血缘。集中采集器读取已成功的 DolphinScheduler SQL 节点并调用 OpenMetadata SDK。
4. **Superset**。连接 Doris 后，把 `ads_student_course_scores` 添加为数据集，可以按课程、授课老师或班级制作成绩图表。

要验证网页采集，在 OpenMetadata 打开「设置 → 服务 → 数据库 → Doris 服务 → 连接」，点击「测试连接」。同一套 Compose 内连接 Doris 用 `doris-fe:9030`。到服务的「代理」页可新增元数据代理，选择手动运行或定时运行。

## 启用中文语义搜索

```powershell
python scripts/deploy-fresh-local.py --semantic-search
```

启用后使用 OpenSearch 3.4.0 和本地 CPU 多语言嵌入模型。首次启动需要下载公开模型，之后复用本项目的模型缓存。目录描述和搜索词在本地服务之间处理，无需云模型 API Key。该开关用于目录检索，上下文中心的记忆提取需要单独配置模型服务。

- **新项目**。新采集或更新的资产由 OpenMetadata 自动索引。可通过语义搜索 API `POST /api/v1/search/vector/query` 查询，也可安装和配置 OpenMetadata MCP Server 应用后由 AI 客户端调用。
- **已有项目**。更新原部署目录中的发布文件并保留 `local-instances`，使用相同项目名启用。启动后到「设置 → 应用 → Search Indexing」执行全量重建，为旧资产生成向量。
- **切回关键词搜索**。在同一项目运行 `python scripts/deploy-fresh-local.py --keyword-search`，然后对已有目录执行重建索引。

验收时可试搜「按任课老师和科目查孩子的测验表现」。这个查询在独立测试目录中将成绩明细表排在第一位。客户实际目录的搜索效果取决于表名、中文描述和标签。

## 客户现场部署与升级

| 场景 | 拓扑与配置 |
| --- | --- |
| 单机客户 | 1 个 Doris FE、1 个 BE，应用和数据卷部署在同一台 Linux 主机 |
| 跨主机客户 | Doris 建议至少分布在 3 个独立故障域，部署 3 个 FE、3 个 BE，表配置 3 副本。应用层依赖按包内说明部署 |
| 生产接入 | 在现场填写 Doris 地址、服务账号、内网域名和 TLS。集中血缘配置现场的项目编号、目标 schema 和专用令牌 |

同一项目重复部署会继续使用现有数据卷。并行部署第二套时使用不同的 `--project`、`--subnet` 和宿主机端口。升级前备份 PostgreSQL、Doris 数据和已生成的配置、密钥。本仓库的 ZIP 提供配置模板和合成教务示例，现场凭据、业务数据和本地实例目录单独管理。

## 常见问题

- **为什么网页测试连接还没完成？** 检查 OpenMetadata、`openmetadata-ingestion` 和 `airflow-db` 的容器状态，初次部署先等健康检查完成。测试仍失败时检查 Doris 地址和采集账号权限。
- **Doris 新表怎么出现在目录里？** 在对应 Doris 服务的「代理」页运行元数据采集，或为代理设置调度。同步表删除时，可按现场策略开启 `Mark Deleted Tables`。
- **为什么成绩表没有血缘？** 先确认来源表和联合表已采集，再检查 DolphinScheduler 的 SQL 节点是否成功，以及集中采集器是否监控该项目和 schema。
- **为什么语义搜索找不到旧资产？** 确认已启用 OpenSearch 语义搜索并完成一次全量重建，同时补充资产的业务描述。

## 参考资料

- [OpenMetadata Doris 连接器](https://docs.open-metadata.org/v1.12.x/connectors/database/doris)
- [OpenMetadata 语义搜索](https://docs.open-metadata.org/v1.12.x/deployment/semantic-search)
- [Doris 3.x 集群规划](https://doris.apache.org/docs/3.x/install/preparation/cluster-planning/)

---
title: 阿里 Agent 产品全景
description: 官方 Agent 服务目录之外的阿里 Agent 运行时、框架、平台、治理与运维产品，以及它们与运维 Agent 生命周期的关系。
owner: "Content Lead"
last_verified: "2026-11-28"
review_by: "2027-02-25"
content_status: "reviewed"
---

# 附录：阿里 Agent 产品全景

> 阿里官方 Agent 服务目录是“可即用产品”的导航层，不是阿里 Agent 产品的全部。做运维 Agent 选型时，先分清你买的是“Agent 产品”“Agent 运行时”“Agent 框架”还是“Agent 治理平台”。目录数量具有时点性，本轮未重新计数，不再把历史数量写成当前事实。
>
> 最后核实：**2026-11-28**；复核截止：**2027-02-22**。官方文档、项目仓库与公开报道分开登记。
>
> 全球与中国主要厂商的横向地图见[厂商与产品全景](../vendors/)。本文只深潜阿里。

## 先分清五层

| 层 | 是什么 | 典型代表 | 对运维 Agent 的意义 | source_id |
| --- | --- | --- | --- | --- |
| **可即用 Agent 产品** | 官方目录中的产品导航（ALI-01） | 官方 Agent 服务目录 | 快速检索；目录数量与产品状态须按快照日核实 | SRC-ALI-CATALOG-001 |
| **Agent 运行时/基础设施** | 让 Agent 跑起来、隔离、观测 | AgentRun（ALI-02）、Agent Sandbox（ALI-03）、AgentBay（ALI-05） | 承载长任务、沙箱、弹性与执行边界 | SRC-ALI-AGENTRUN-001、SRC-ALI-SANDBOX-001、SRC-ALI-AGENTBAY-001 |
| **Agent 开发框架** | 用代码构建 Agent/多 Agent | AgentScope（ALI-06）、Spring AI Alibaba（ALI-08）、Qwen-Agent（ALI-07） | 自建、深度集成、可控编排 | COM-AGENTSCOPE-001、COM-SPRING-AI-ALIBABA-001、COM-QWEN-AGENT-001 |
| **Agent 开发/低代码平台** | 可视化/低代码构建 Agent、RAG、工具 | 百炼 / Model Studio（ALI-14） | 快速验证标准场景 | 模型计费与 Agent 安全防护有官方文档；完整运维场景需 POC |
| **Agent 治理/观测/协作** | 多 Agent 治理、可观测、评估优化 | AgentLoop、AgentTeams、AgentCore（ALI-09–11）；STAROps（ALI-16，AI 原生全域运维） | 前四者均有官方能力/计费/区域文档；STAROps 另有数据安全与跨境流向说明 | SRC-ALI-AGENTLOOP-BILLING-001；SRC-ALI-AGENTTEAMS-OVERVIEW-001；SRC-ALI-AGENTCORE-OVERVIEW-001；SRC-ALI-STAROPS-OVERVIEW-001 |

## 产品清单

> “官方文档/产品页”只支持页面明确写出的能力；“社区项目”支持项目自述；“公开报道”只支持报道口径。三者不能互相升级。

| 产品 | 类别 | 提供什么（claim） | 与运维 Agent 的关系 | 证据类型 / source_id |
| --- | --- | --- | --- | --- |
| **官方 Agent 服务目录**（ALI-01） | 可即用 Agent | 官方目录入口存在；本轮未重新计数 | 检索运维/数据库/安全/网络等 Agent 的导航 | official_doc / SRC-ALI-CATALOG-001 |
| **AgentRun**（ALI-02、ALI-04） | 运行时/基础设施 | Serverless Runtime、模型治理、Sandbox、MCP/Function Call、凭证、OpenTelemetry Trace 与 Token 成本归因；Computer/Mobile Use 是规划方向 | 承载自建运维 Agent；长任务、会话、弹性 | official_doc / SRC-ALI-AGENTRUN-001 |
| **Agent Sandbox**（ALI-03） | 执行隔离 | 安全隔离执行环境，提供代码执行、进程运行、文件操作、网络访问与状态管理；兼容 E2B 与 Kubernetes API | 运维 Agent 执行脚本/工具的安全沙箱；按官方版本验证兼容性 | official_doc / SRC-ALI-SANDBOX-001；SRC-ALI-SANDBOX-OVERVIEW-001；SRC-ALI-SANDBOX-BILLING-001；SRC-ALI-SANDBOX-REGIONS-001 |
| **AgentBay**（ALI-05） | 执行隔离 | Browser、Computer、Code、Mobile 四类环境；SDK/MCP 接入；独立沙箱与数据隔离，支持数据持久化与状态连续性 | 需要操作 GUI 的运维 Agent；按会话隔离与权限策略验证 | official_doc / SRC-ALI-AGENTBAY-001；SRC-ALI-AGENTBAY-OVERVIEW-001；SRC-ALI-AGENTBAY-BILLING-001；SRC-ALI-AGENTBAY-ENDPOINTS-001 |
| **AgentScope**（ALI-06） | 开源框架 | 项目 README 描述 Agent Service、TeamPipeline 委派与 ModelRouterMiddleware；voice/SOP 为 Experimental | 自建多 Agent；项目“production-ready”自述不是独立生产验证 | community / COM-AGENTSCOPE-001 |
| **Qoder Cloud Agents**（ALI-15） | 托管运行时 | 官方文档确认全托管 Agent 运行平台、API/SDK/MCP 接入、Session 隔离容器、环境销毁清数据；模型与沙箱运行消耗 Credits | 长任务/异步运维；按 Credits 与存储限免规则评估 | official_doc / SRC-ALI-QODER-CLOUDAGENTS-OVERVIEW-001；SRC-QODER-CLOUDAGENTS-BILLING-001 |
| **百炼 / Model Studio**（ALI-14） | 开发平台 | 官方文档确认模型服务与 Agent 安全默认/高级防护（身份签发、内容安全、供应链扫描、凭证隔离、会话治理、高级策略与风险审计） | 标准运维流程、知识库问答（场景建议） | official_doc / SRC-ALI-MODELSTUDIO-PRICING-001；SRC-ALI-AGENT-SECURITY-BILLING-001 |
| **AgentLoop**（ALI-09） | 观测/评估 | 官方文档确认 Agent 观测、评估、实验、审计、记忆库/经验库与优化任务；按量计费与 7 区域清单齐全 | Trace、评测、持续优化 | official_doc / SRC-ALI-AGENTLOOP-BILLING-001；SRC-ALI-AGENTLOOP-REGIONS-001 |
| **AgentTeams**（ALI-10） | 多 Agent 协作/治理 | 官方文档确认 AI Worker 统一管理、多模型/MCP、团队权限与监控；公测免费但 9 项依赖另计，已提供迁移至 AgentCore 指南 | 多 Agent 事故指挥、跨域协作；按迁移范围评估 | official_doc / SRC-ALI-AGENTTEAMS-OVERVIEW-001；SRC-ALI-AGENTTEAMS-BILLING-001；SRC-ALI-AGENTTEAMS-MIGRATE-001 |
| **AgentCore**（ALI-11） | 构建/治理平台 | 官方文档确认构建运行、协作治理、可观测评估全生命周期；模型/Skill/MCP/凭证/Team 管理；按 CU 计费与 5 区域清单 | 构建、治理、观测；依赖产品另计 | official_doc / SRC-ALI-AGENTCORE-OVERVIEW-001；SRC-ALI-AGENTCORE-BILLING-001；SRC-ALI-AGENTTEAMS-MIGRATE-001 |
| **Agentic OS**（ALI-17） | Agent-first OS | 官方文档确认 cosh、OS Skills、AgentSecCore、AgentSight、Tokenless、AgentMemory、工作区快照与 SkillFS；AW 为技术预览 | 主机级运维 Agent、系统诊断、自然语言 Shell；切换系统盘前必须快照 | official_doc / SRC-ALI-AGENTICOS-001；SRC-ALI-AGENTICOS-FAQ-001；SRC-ALI-AGENTICOS-GETTINGSTARTED-001 |
| **STAROps**（ALI-16） | 全域智能运维平台 | 官方文档确认自然语言目标、Agent 自主规划/安全执行/结果验证、7×24 运维、诊断报告与 Mission；公开计费、区域与数据安全说明齐全 | 云上运维数据、根因分析、容器巡检、数字员工协作 | official_doc / SRC-ALI-STAROPS-OVERVIEW-001；SRC-ALI-STAROPS-BILLING-001；SRC-ALI-STAROPS-PAYG-001；SRC-ALI-STAROPS-REGIONS-001；SRC-ALI-STAROPS-SECURITY-001 |
| **Spring AI Alibaba**（ALI-08） | Java 框架 | 项目站点描述 Agent Framework、Graph、Studio、Admin | Java 生态的运维 Agent 集成 | community / COM-SPRING-AI-ALIBABA-001 |
| **Qwen-Agent**（ALI-07） | Python 框架 | README 描述 instruction following、tool usage、planning、memory、Function Calling、MCP、RAG、Code Interpreter 等 | 快速构建 Qwen 生态 Agent；本地 Python executor 未沙箱化，仅限本地测试 | community / COM-QWEN-AGENT-001 |
| **Qoder CN 家族**（ALI-18） | Agent 产品族 | 官方页面描述编码、办公、IDE/JetBrains/CLI 等形态与国内部署；QoderWork CN 将于 2027-09-05 停运，桌面版可导入任务记录/技能/记忆 | 研发/办公 Agent；按产品线核验导出与迁移 | official_doc / SRC-ALI-QODER-CN-001；SRC-ALI-QODER-CN-BILLING-001；SRC-ALI-QODERWORK-CN-001 |

## 关于 AgentScope 与 Agent Runtime

这两个名字最容易被混在一起：

- **AgentScope**：项目仓库自述的 Agent 框架，提供 Agent Service 与 TeamPipeline 等能力（ALI-06；COM-AGENTSCOPE-001）。它本身不是“一个可即用的运维 Agent”；Experimental 功能不得视为 GA。
- **Agent Runtime**：阿里云的运行时能力产品化落在 **AgentRun**（ALI-02；SRC-ALI-AGENTRUN-001）。官方文档描述 Serverless Runtime、模型治理、Sandbox、工具、凭证与观测；Computer/Mobile Use 仍为规划方向（ALI-04；SRC-ALI-AGENTRUN-001）。
- 因此，自建运维 Agent 的运行底座看 AgentRun/Agent Sandbox/AgentBay；现成产品导航看官方 Agent 服务目录；全域运维闭环可评估 STAROps，主机级 Agent 运行环境可评估 Agentic OS。

## 映射到运维 Agent 生命周期

| 阶段 | 可用能力 / 候选方向 | 证据边界 |
| --- | --- | --- |
| **Plan** | 官方目录检索（ALI-01）；AgentRun/Model Studio 快速原型 | Model Studio 能力未核实 |
| **Design** | AgentScope/Spring AI Alibaba 编排；AgentBay/Agent Sandbox 执行边界 | 社区项目自述；需 POC |
| **Build** | AgentRun 代码/容器运行时、MCP/OpenAPI 工具 | 官方文档；Computer/Mobile Use 尚为规划 |
| **Validate** | AgentRun Sandbox、历史回放、影子/灰度；AgentLoop 评估；STAROps 结果验证 | AgentLoop/STAROps 能力有官方文档；生产效果仍需 POC |
| **Release** | AgentRun 版本/Endpoint/灰度；Qoder Cloud Agents 为候选 | Qoder 商业细节仍需按合同核验 |
| **Operate** | AgentRun 观测与 Token 成本归因；STAROps 全域运维；Agentic OS 主机级运维 | STAROps/Agentic OS 有官方文档；地域、驻留与效果需按场景复核 |
| **Improve** | AgentLoop/AgentTeams 评估与协作；STAROps 诊断与 Mission | 官方能力不等于独立评测；需建立自有数据集 |

## 商业字段证据卡

| claim_id / 产品 | 状态 | 区域 | 许可/计费单位 | 最低消费 / 超额 | 数据驻留 | 导出 / 退出 |
| --- | --- | --- | --- | --- | --- | --- |
| ALI-01 官方目录 | 未核实 | 未核实 | 未核实 | 未核实 | 未核实 | 未核实 |
| ALI-02、ALI-04 AgentRun | 未核实；Computer/Mobile Use 为规划方向 | 未核实；控制台链接不等于区域清单 | 未核实 | 缩容到 0、浅休眠计费有描述；具体价格/超额未核实 | VPC/IDC、PrivateLink、核心数据私有化为文档宣称；具体配置未核实 | 未核实 |
| ALI-03 Agent Sandbox | 官方商业产品；极速版/容器版在售 | 极速版 10 区域；容器版公共云 29 区域（另列金融/政务云）；创建后不可换地域 | 按量秒级；内地 vCPU 0.060/0.078/0.120 元/小时（Economy/Default/Performance），内存 0.030/0.039/0.060；海外对应 0.08/0.12/0.18 与 0.04/0.06/0.09 | 活跃/浅休眠 15GiB 磁盘免费；深休眠/快照无免费额度；模板预热自 2026-11-15 收费；欠费可能停用 | 未核实 | 销毁释放全部资源并停费；全量导出与合同退出未核实 |
| ALI-05 AgentBay | 官方商业产品；Basic/Pro/Ultra + 后付费 | SDK 网关上海（默认）/新加坡；新加坡需国际站 API Key | Basic 免费；Pro 999 元/月、Ultra 1499 元/月；后付费 CPU 0.12 元/核/小时、内存 0.05、Credits 0.05、带宽 0.8 元/GB、超额存储 0.0002 元/GiB/小时 | 并发 10/200/200；Ultra 扩容 10 元/并发/月；额度耗尽自动后付费；欠费停用 | 未核实 | 会话用完释放；降级后镜像保留 3 个月再删除；全量导出与退出未核实 |
| ALI-06 AgentScope | Experimental 功能不视为 GA；整体商业状态未核实 | 不适用/未核实 | README 称 Apache-2.0；服务条款另核 | 不适用/未核实 | 不适用/未核实 | 按具体仓库版本与许可证另核 |
| ALI-08 Spring AI Alibaba | 未核实 | 不适用/未核实 | 许可证未核实 | 不适用/未核实 | 不适用/未核实 | 未核实 |
| ALI-07 Qwen-Agent | 未核实；本地 Python executor 仅限本地测试 | 不适用/未核实 | 许可证未核实 | 不适用/未核实 | 不适用/未核实 | 未核实 |
| ALI-09 AgentLoop | 官方商业服务；按量付费 | 杭州/上海/北京/张家口/深圳/香港/新加坡 7 区域；创建后不可换地域 | AI 积分 0.01 元/积分；存储 0.00004 元/条/天；执行 0.001 元/次 | 新用户 31 天免费包：10000 积分、31000 条/天、2000 次，到期清零；用完后按量 | 未核实 | 未核实 |
| ALI-10 AgentTeams | 公测免费；已提供迁移至 AgentCore 指南 | 杭州/北京/新加坡 | 产品公测免费；OSS/ACS/CMS/AI 网关/AI Registry/PrivateLink/SchedulerX3/ACS Sandbox/SLS 共 9 项依赖独立计费 | 最低消费/超额未核实 | 未核实 | 控制面资源可迁移；运行时数据/记忆/产物/历史会话与用量排除；完整退出未核实 |
| ALI-11 AgentCore | 官方商业平台；按量付费 | 杭州/北京/上海/深圳/新加坡 | 上海 Compute CU 0.0000694 元、Gateway 0.0000015 元、Storage 0.00025 元；协作管控面 3 元/小时；互联网传输 0.8 元/GB；新加坡/香港价格更高 | 按量付费，无公开最低消费；协作管控面可选；CMS/PrivateLink/SchedulerX3 依赖另计 | 未核实 | AT→AC 控制面迁移；运行时数据/记忆/产物/历史排除；完整退出未核实 |
| ALI-15 Qoder Cloud Agents | 官方商业服务；沙箱自 2026-08-10 起正式收费 | 未核实 | 个人空间 Credits 预付费；企业空间 SA 专用资源包；模型调用与沙箱 running 时长消耗 Credits，当前存储限时免费 | Credits 余额不足任务可能无法发起/继续；SA 可设上限；未设公开最低消费 | 未核实 | 环境销毁后数据清除；全量导出与合同退出未核实 |
| ALI-16 STAROps | 官方商业产品；7×24 数字员工运维 | 北京（内地默认）、新加坡（港澳台及海外默认）、法兰克福（工单申请）；服务地域可与资源地域不同 | 包年包月/按量/积分包叠加；普惠版免费 2,500 积分/月；专业版 999 元/月、高级版 3,996、旗舰版 9,990；按量积分 0.01 元、值班费 19 元/人/自然日 | 新用户包 10,000 积分/31 天；月度免费额度不结转；积分用完自动转按量；值班费仅无有效订阅的存量用户缴纳 | 原始数据留云产品地域；会话/报告/Mission 结果存所选服务地域；跨法域查询会传至服务地域并弹合规提示 | Mission 删除后关联事项/报告/会话永久清除；完整导出与合同退出未核实 |
| ALI-17 Agentic OS | 官方镜像文档；核心组件已开源；AW 为技术预览 | 未核实 | 镜像免费；ECS vCPU/内存/存储/带宽/快照与模型调用另计；阿里云认证有免费体验额度，API Key 按服务商定价 | 镜像无单独最低消费；ECS/模型按各自计费规则，具体配额与超额未核实 | 未核实 | 核心组件开源可自部署；切换系统盘会清除原系统盘数据；完整退出流程未核实 |
| ALI-18 Qoder CN 家族 | 官方在售；QoderWork CN 将于 2027-09-05 停运，其他产品不受影响 | 国内部署口径；Enterprise VPC 支持独立实例/存储与专有网络；未公布完整区域清单 | 个人 Pro 59 元/月、Pro+ 169、Ultra 559；Teams 99 元/席位·月、Enterprise 149、VPC 199；Credits 资源包另购 | Enterprise 10 席位起、VPC 50 席位起；资源包到期未用清零且不退款；SA 可按量后付费 | 官方称基于国内主流模型与国内部署；Enterprise VPC 含独立实例/存储、专有网络、访问控制与 IP 白名单 | QoderWork CN 桌面版可导入任务记录/技能/记忆；全量导出与合同退出未核实 |
| ALI-14 百炼 / Model Studio | 官方文档；安全高级防护截至 2026-09 限时免费，正式计费前至少提前 1 个月通知 | 模型价格页列北京/新加坡/弗吉尼亚等条目；完整区域清单未核实 | Agent 安全高级防护正式计费后 ¥0.42/运行席位·小时 + 超额 ¥0.0015/Credit；默认防护免费 | 每席位每日独立 300 Credits、24 小时有效不结转；超额按实际用量 | 未核实 | 未核实 |

## 选型建议

1. **先确定层级**：买“Agent 产品”还是“运行时/框架/平台”？不要拿框架和 Agent 产品做同一张对比表。
2. **先看可移植性**：工具契约、MCP/OpenAPI、Trace、评测集能否导出。
3. **先看运维场景需求**：长任务、沙箱、会话恢复、审批、审计、数据驻留。
4. **先用官方文档核验**：本附录是导航，不是采购建议；产品能力与计费以逐条 claim 的证据为准。
5. **不要被目录数量限制**：目录只是产品层快照；阿里 Agent 生态还包括运行时、框架、平台与治理产品。

## 来源

- SRC-ALI-CATALOG-001：[阿里云 Agent 服务目录](https://agentcatalog.aliyun.com/)
- SRC-ALI-AGENTRUN-001：[AgentRun 是什么](https://help.aliyun.com/zh/agentrun/what-is-agentrun)
- SRC-ALI-SANDBOX-001：[智能体沙箱 Agent Sandbox](https://help.aliyun.com/zh/agent-sandbox/)
- SRC-ALI-AGENTBAY-001：[无影 AgentBay](https://www.alibabacloud.com/en/product/agentbay)
- COM-AGENTSCOPE-001：[AgentScope GitHub](https://github.com/agentscope-ai/agentscope)
- COM-QWEN-AGENT-001：[Qwen-Agent GitHub](https://github.com/QwenLM/Qwen-Agent)
- COM-SPRING-AI-ALIBABA-001：[Spring AI Alibaba](https://spring-ai-alibaba.github.io)
- PUB-ALI-SUMMIT-001：[2026 阿里云峰会 Agent Native 产品报道](https://culture.ifeng.com/c/8tPjCX8bdEh)（公开报道，非官方能力证明）
- SRC-ALI-STAROPS-OVERVIEW-001：[STAROps 产品概览](https://help.aliyun.com/zh/product/3027368.html)
- SRC-ALI-STAROPS-BILLING-001：[STAROps 计费信息](https://help.aliyun.com/zh/starops/product-overview/billing-information)
- SRC-ALI-STAROPS-PAYG-001：[STAROps 按量付费说明](https://help.aliyun.com/zh/starops/product-overview/pay-as-you-go-instructions)
- SRC-ALI-STAROPS-REGIONS-001：[STAROps 支持地域](https://help.aliyun.com/zh/starops/product-overview/supported-regions-of-starops)
- SRC-ALI-STAROPS-SECURITY-001：[STAROps 数据安全合规说明](https://help.aliyun.com/zh/starops/security-and-compliance/data-security-compliance-instructions)
- SRC-ALI-AGENTICOS-001：[Agentic OS 产品概览](https://help.aliyun.com/zh/alinux/agentic-os)
- SRC-ALI-AGENTICOS-FAQ-001：[Agentic OS FAQ](https://help.aliyun.com/zh/alinux/faq)
- SRC-ALI-AGENTICOS-GETTINGSTARTED-001：[Agentic OS 快速入门](https://help.aliyun.com/zh/alinux/agentic-os-getting-started)

最后核实：**2026-11-28**；复核截止：**2027-02-22**。完整字段与快照说明见[来源注册表](./source-registry)。

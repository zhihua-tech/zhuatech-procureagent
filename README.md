# ProcureAgent · 知华科技采购智能体

## 寻源任务台账与执行历史

通过正式工作台下达、查询和反馈寻源任务。进度取自真实数据；按部门隔离，提交支持回执重放与并发冲突检查。详情关联同部门同编号的核算异常。升级先执行 Flyway V3。[操作和回执说明](docs/EXECUTION.md)。

## 采购MOQ与包装批量成本：异常处理与独立复核

在 [专项核算工作台](docs/REVIEW-DESK.md) 查看结果，选择异常条目登记、修正和提交复核。填写供应商报价单和起订量、包装规格变更依据。支持退回重提、逾期筛选和逐版查阅，提交人不能复核自己的记录。执行核算不写库，确认登记后保存选中记录及处置历史。升级需执行 Flyway V2。

## 本次升级：采购MOQ与包装批量成本

先按净需求和最小起订量取大，再按包装倍数向上取整，计算多买数量、到岸成本和预算占用。不下单、不推送供应商。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

**单独执行核算**时：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 本次功能更新：完整报价含税成本比较

按需求物料逐行校验完整报价，计算货值、运费与税后成本，同币种稳定排序，缺项不参与排名；不自动定标。 登录后从「业务计算工具」进入，支持真实后端校验与结果导出。详见[接口、示例与边界说明](docs/AI_BUSINESS_UPGRADE_20261023.md)。本次不改变既有许可及联系方式。

[简体中文](README.md) | [English](README.en.md)

> 采购智能体整理证据，采购团队掌握谈判与定标。
>
> [知华科技（上海如静知华信息科技有限公司）官网](https://www.zhuatech.cn/) · 企业 AI 转型、Agent 定制、私有化部署与软件项目外包

面向采购运营、战略寻源和品类经理的 AI Agent 社区源码项目，覆盖需求澄清、供应商研究、询报价、多维比价、谈判准备、风险核验和定标审批。

## 从需求到定标

1. 明确需求范围、规格、数量、预算与交付条件。
2. 研究供应市场并建立有依据的候选池。
3. 归集报价和条款，按公开权重进行多维比较。
4. 核验关联、合规、履约与数据风险。
5. 由采购负责人或委员会完成谈判和定标决策。

## 产品界面

![采购智能体运营中心](docs/images/procureagent-operations.png)

采购智能体运营中心提供跨团队任务、风险、建议评测和数据工具的运营视角。

![采购经理协同工作台](docs/images/procureagent-workspace.png)

采购经理协同工作台面向一线业务角色，保留证据、建议、人工确认和结果回写的完整链路。

## 主要能力

- 采购需求澄清与规格检查
- 供应市场和候选供应商研究
- 报价、条款与总成本对照
- 供应商关联与合规风险提示
- 谈判问题清单与边界建议
- 定标结论强制人工审批

## 工程实现

| 层次 | 技术与职责 |
| --- | --- |
| H5 / Web | Vue 3、Pinia、Vue Router、Axios、Vite，响应式适配桌面与移动端 |
| Java API | Java 21、Spring Boot、Spring Security、JWT、JPA、Bean Validation |
| Agent 边界 | AgentRuntime 可替换，默认只运行本地演示，不调用真实模型或业务系统 |
| 领域策略 | BidEvaluationService 提供可测试、可解释的业务安全规则 |
| 数据 | MySQL 8、Flyway；测试环境使用 H2 |
| 交付 | Docker Compose、Nginx、CI、API、架构、数据库和部署文档 |

公开价格、质量、交付和合规权重，输出候选建议但不会自动邀请、淘汰供应商或完成定标。

## 本地体验

仅查看演示界面：

~~~bash
cd frontend
npm install
npm run dev:demo
~~~

访问 http://localhost:5173。管理端使用 **planner / Demo@2026**，业务协同端使用 **operator / Demo@2026**。

完整部署参数见 [deploy/README.md](deploy/README.md)，接口见 [docs/api.md](docs/api.md)，架构边界见 [docs/architecture.md](docs/architecture.md)。

## 使用许可与商业授权

本工程采用知华科技社区源码许可，**仅限个人学习、研究和非商业技术交流，不得商用**。企业内部使用、生产部署、项目交付、SaaS、收费服务、二次销售、品牌替换或其他商业用途，必须事先取得上海如静知华信息科技有限公司书面授权。完整条款以 [LICENSE](LICENSE) 为准。

深度定制、私有化部署、商业授权、AI Agent 咨询和软件项目外包，可访问[知华科技官网](https://www.zhuatech.cn/)或扫码咨询。

| 商务与技术咨询 | 项目合作咨询 |
| --- | --- |
| ![知华科技微信二维码一](docs/images/zhuatech-wechat-consulting.png) | ![知华科技微信二维码二](docs/images/zhuatech-wechat-consulting-2.png) |

SEO 关键词：Procurement Agent,采购智能体,智能寻源,供应商比价 AI,SRM Agent,Java Vue 采购系统，知华科技，上海如静知华信息科技有限公司。

## 企业级智能寻源推荐审批

新增 `POST /api/enterprise/procureagent/sourcing-recommendation-approval`，覆盖需求、准入、利益冲突、投标保密、合规、评分、预算、价格和合同，返回 `AWARD / NEGOTIATE / BLOCKED`。详见 [寻源审批说明](docs/ENTERPRISE_SOURCING_APPROVAL.md)。

## 输入对照与版本化快照

在既有「采购MOQ与包装批量成本」基础上，新增 `/comparison.html`：基准与候选两组数据都由当前真实算法重算，按编号展示新增、移除、逐字段变化和精确数值差，支持筛选、分页和全量导出。原核算入口可导出输入快照，对照页经后端完整校验后整体导入；失败不覆盖当前输入。

快照区分项目、字段契约及算法版本。建议较宽松不代表风险已下降，输入摘要不是签名；操作人和时间仅为响应元数据，不是持久化审计。本次未新增模型调用或业务写入，也不代表全系统生产认证。详见[输入对照操作与接口说明](docs/INPUT-COMPARISON.md)。

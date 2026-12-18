# DevFlow AI 需求追溯矩阵 v0

矩阵覆盖 SRS §3–6 的 89 项已编号需求。功能需求对应承载它的用例，界面、接口、非功能和数据需求对应适用或可验证的代表性用例。下列 `UC` 编号依据现有 SRS、项目设计和用户故事拟定，供用例图和后续分析模型沿用。 [第 03 课任务](./任务/第03课-项目需求讲解与SRS定稿.md) · [软件需求规格说明书](./DevFlow-AI-软件需求规格说明书SRS.md) · [用户故事清单](./DevFlow-AI-用户故事.md) · [SRS §2.6 用例图](./DevFlow-AI-软件需求规格说明书SRS.md#26-用例图)

## 用例清单

| 用例编号 | 用例名称 | 主要参与者 | 用例结果 | 关联用户故事 | 用例图 |
| --- | --- | --- | --- | --- | --- |
| <a name="uc-01"></a>`UC-01` | 审查 PR 并获取合入建议 | 开发者、PR 评审人 | 汇总改动、关联 Issue、当前提交的 CI 和评审证据，给出合入建议和待确认项 | [US-01](https://github.com/pyz2190/devflow-ai/issues/1)、[US-02](https://github.com/pyz2190/devflow-ai/issues/2) | [仓库接入与研发分析](./models/use-cases-repository-delivery.png) |
| <a name="uc-02"></a>`UC-02` | 接入 GitHub 仓库 | 平台管理员 | 校验仓库与凭据，返回接入结果 | [US-04](https://github.com/pyz2190/devflow-ai/issues/4) | [仓库接入与研发分析](./models/use-cases-repository-delivery.png) |
| <a name="uc-03"></a>`UC-03` | 同步仓库研发数据 | 平台管理员 | 同步 Issue、PR 和 CI 状态，返回更新结果 | [US-03](https://github.com/pyz2190/devflow-ai/issues/3) | [仓库接入与研发分析](./models/use-cases-repository-delivery.png) |
| <a name="uc-04"></a>`UC-04` | 查看仓库健康总览 | 技术负责人 | 查看仓库状态摘要，按条件筛选并打开具体记录 | [US-05](https://github.com/pyz2190/devflow-ai/issues/5)、[US-06](https://github.com/pyz2190/devflow-ai/issues/6) | [仓库接入与研发分析](./models/use-cases-repository-delivery.png) |
| <a name="uc-05"></a>`UC-05` | 分诊 Issue | 开发者 | 查看分类、优先级、推荐负责人、行动项和待澄清信息 | [US-07](https://github.com/pyz2190/devflow-ai/issues/7)、[US-08](https://github.com/pyz2190/devflow-ai/issues/8) | [仓库接入与研发分析](./models/use-cases-repository-delivery.png) |
| <a name="uc-06"></a>`UC-06` | 排查 CI 失败 | 值班工程师 | 定位失败步骤、查看日志证据和排查建议，可汇总多次失败 | [US-09](https://github.com/pyz2190/devflow-ai/issues/9)、[US-10](https://github.com/pyz2190/devflow-ai/issues/10) | [仓库接入与研发分析](./models/use-cases-repository-delivery.png) |
| <a name="uc-07"></a>`UC-07` | 查询仓库知识与研发信息 | 新人、开发者 | 在选定仓库的会话中提问和追问，查看带出处的回答或取证缺口 | [US-11](https://github.com/pyz2190/devflow-ai/issues/11)、[US-12](https://github.com/pyz2190/devflow-ai/issues/12)、[US-18](https://github.com/pyz2190/devflow-ai/issues/18) | [知识协作与发布检查](./models/use-cases-knowledge-workflows.png) |
| <a name="uc-08"></a>`UC-08` | 执行发布就绪检查 | 技术负责人、值班工程师 | 确认计划并查看进度、风险、分歧及故障下的阶段性结果 | [US-13](https://github.com/pyz2190/devflow-ai/issues/13)、[US-20](https://github.com/pyz2190/devflow-ai/issues/20) | [知识协作与发布检查](./models/use-cases-knowledge-workflows.png) |
| <a name="uc-09"></a>`UC-09` | 预览仓库写操作草稿 | 开发者 | 查看待确认的目标仓库、对象、动作和参数 | [US-14](https://github.com/pyz2190/devflow-ai/issues/14) | [草稿审批与运行追踪](./models/use-cases-approvals-observability.png) |
| <a name="uc-10"></a>`UC-10` | 处理写操作草稿并查看审计 | 授权审批人、平台管理员 | 确认或驳回草稿，查看执行结果及审计记录 | [US-15](https://github.com/pyz2190/devflow-ai/issues/15)、[US-19](https://github.com/pyz2190/devflow-ai/issues/19) | [草稿审批与运行追踪](./models/use-cases-approvals-observability.png) |
| <a name="uc-11"></a>`UC-11` | 追踪平台运行故障 | 平台维护人员 | 从运行记录定位失败任务或工具，视情况重试 | [US-16](https://github.com/pyz2190/devflow-ai/issues/16) | [草稿审批与运行追踪](./models/use-cases-approvals-observability.png) |
| <a name="uc-12"></a>`UC-12` | 管理跨会话经验 | 仓库成员、授权审批人 | 审批或撤销记忆候选，控制经验是否可在后续会话中检索 | [US-21](https://github.com/pyz2190/devflow-ai/issues/22) | [知识协作与发布检查](./models/use-cases-knowledge-workflows.png) |
| <a name="uc-13"></a>`UC-13` | 接入外部工具 | 平台维护人员 | 注册 MCP 工具并验证其可调用及输入校验 | [US-22](https://github.com/pyz2190/devflow-ai/issues/23) | [平台扩展、评测与维护](./models/use-cases-platform-maintenance.png) |
| <a name="uc-14"></a>`UC-14` | 配置和执行可复用流程 | 平台维护人员 | 管理 Skill 版本，运行流程并查看可追溯结果 | [US-23](https://github.com/pyz2190/devflow-ai/issues/24) | [平台扩展、评测与维护](./models/use-cases-platform-maintenance.png) |
| <a name="uc-15"></a>`UC-15` | 生成并沉淀研发周报 | 技术负责人、团队成员 | 查看周期内的进展和风险，将周报写入可检索的知识库 | [US-24](https://github.com/pyz2190/devflow-ai/issues/25) | [知识协作与发布检查](./models/use-cases-knowledge-workflows.png) |
| <a name="uc-16"></a>`UC-16` | 执行平台回归评测 | 平台维护人员、测试人员 | 运行固定评测集并核对指标，按基线判断平台版本是否可发布 | [US-25](https://github.com/pyz2190/devflow-ai/issues/26) | [平台扩展、评测与维护](./models/use-cases-platform-maintenance.png) |
| <a name="uc-17"></a>`UC-17` | 部署和维护 DevFlow AI | 平台维护人员 | 部署平台、管理配置并验证存储备份与恢复 | [US-26](https://github.com/pyz2190/devflow-ai/issues/27) | [平台扩展、评测与维护](./models/use-cases-platform-maintenance.png) |
| <a name="uc-18"></a>`UC-18` | 核对仓库模型用量 | 模型费用负责人，角色待确认 | 按仓库核对模型调用次数和 token 用量 | [US-17](https://github.com/pyz2190/devflow-ai/issues/17) | [草稿审批与运行追踪](./models/use-cases-approvals-observability.png) |

US-21 至 US-26 分别补充 UC-12 至 UC-17 的用户故事和验收标准。`UC-18` 来自项目设计中的用量追踪，已关联 US-17，当前 SRS 没有独立需求编号。该用例暂不纳入本期 SRS 基线。费用审核责任人和用量查看方式留待后续评估。 [项目设计文档 §12.2](./DevFlow-AI-项目设计文档.md#122-可观测能力)

## 需求 ID 与用例编号

| SRS 需求 ID | 用例编号 |
| --- | --- |
| `FR-SYNC-001` | `UC-02` |
| `FR-SYNC-002` | `UC-03` |
| `FR-SYNC-003` | `UC-01`、`UC-07` |
| `FR-SYNC-004` | `UC-01`、`UC-07`、`UC-08` |
| `FR-REPO-001` | `UC-04` |
| `FR-REPO-002` | `UC-04` |
| `FR-ISSUE-001` | `UC-05` |
| `FR-ISSUE-002` | `UC-05` |
| `FR-ISSUE-003` | `UC-05` |
| `FR-PR-001` | `UC-01` |
| `FR-PR-002` | `UC-01` |
| `FR-PR-003` | `UC-01` |
| `FR-CI-001` | `UC-06` |
| `FR-CI-002` | `UC-06` |
| `FR-CI-003` | `UC-06` |
| `FR-CHAT-001` | `UC-07` |
| `FR-CHAT-002` | `UC-07` |
| `FR-CHAT-003` | `UC-07` |
| `FR-CHAT-004` | `UC-07` |
| `FR-CHAT-005` | `UC-07` |
| `FR-WF-001` | `UC-01`、`UC-08` |
| `FR-WF-002` | `UC-01`、`UC-08` |
| `FR-WF-003` | `UC-01`、`UC-08` |
| `FR-WF-004` | `UC-01`、`UC-08` |
| `FR-WF-005` | `UC-01`、`UC-08` |
| `FR-WF-006` | `UC-07` |
| `FR-RAG-001` | `UC-07` |
| `FR-RAG-002` | `UC-07` |
| `FR-RAG-003` | `UC-07` |
| `FR-RAG-004` | `UC-07` |
| `FR-RAG-005` | `UC-07` |
| `FR-RAG-006` | `UC-07`、`UC-15` |
| `FR-MEM-001` | `UC-07` |
| `FR-MEM-002` | `UC-07` |
| `FR-MEM-003` | `UC-12` |
| `FR-MEM-004` | `UC-12` |
| `FR-EXT-001` | `UC-13` |
| `FR-EXT-002` | `UC-14` |
| `FR-RPT-001` | `UC-15` |
| `FR-RPT-002` | `UC-15` |
| `FR-SEC-001` | `UC-09` |
| `FR-SEC-002` | `UC-09`、`UC-10` |
| `FR-SEC-003` | `UC-10` |
| `FR-OBS-001` | `UC-11` |
| `FR-OBS-002` | `UC-16` |
| `UI-001` | `UC-01`、`UC-04`、`UC-07` |
| `UI-002` | `UC-01`、`UC-08` |
| `UI-003` | `UC-07` |
| `UI-004` | `UC-01`、`UC-05`、`UC-06`、`UC-07` |
| `UI-005` | `UC-09`、`UC-10` |
| `UI-006` | `UC-04`、`UC-07` |
| `UI-007` | `UC-02`、`UC-03`、`UC-06`、`UC-07`、`UC-10` |
| `SIR-001` | `UC-01`、`UC-02`、`UC-03`、`UC-06`、`UC-10` |
| `SIR-002` | `UC-05`、`UC-06`、`UC-07`、`UC-08` |
| `SIR-003` | `UC-07`、`UC-12`、`UC-15` |
| `SIR-004` | `UC-13` |
| `SIR-005` | `UC-03`、`UC-04`、`UC-07`、`UC-11`、`UC-17` |
| `CIR-001` | `UC-07`、`UC-08`、`UC-09` |
| `CIR-002` | `UC-02`、`UC-03`、`UC-04`、`UC-10` |
| `CIR-003` | `UC-02`、`UC-07`、`UC-10` |
| `CIR-004` | `UC-07`、`UC-08` |
| `NFR-PERF-001` | `UC-07` |
| `NFR-PERF-002` | `UC-01`、`UC-08` |
| `NFR-PERF-003` | `UC-01`、`UC-08` |
| `NFR-PERF-004` | `UC-04`、`UC-07`、`UC-08`、`UC-17` |
| `NFR-REL-001` | `UC-01`、`UC-07`、`UC-08`、`UC-17` |
| `NFR-REL-002` | `UC-07`、`UC-08` |
| `NFR-REL-003` | `UC-03`、`UC-04` |
| `NFR-REL-004` | `UC-08`、`UC-11` |
| `NFR-SEC-001` | `UC-09`、`UC-10` |
| `NFR-SEC-002` | `UC-02`、`UC-07`、`UC-09`、`UC-10`、`UC-12` |
| `NFR-SEC-003` | `UC-02`、`UC-11` |
| `NFR-SEC-004` | `UC-10` |
| `NFR-SEC-005` | `UC-01`、`UC-05`、`UC-06`、`UC-07`、`UC-09` |
| `NFR-SEC-006` | `UC-03`、`UC-07`、`UC-08`、`UC-17` |
| `NFR-MAINT-001` | `UC-13`、`UC-14`、`UC-17` |
| `NFR-MAINT-002` | `UC-17` |
| `NFR-MAINT-003` | `UC-17` |
| `NFR-MAINT-004` | `UC-01`、`UC-06`、`UC-10`、`UC-16` |
| `NFR-PORT-001` | `UC-17` |
| `NFR-PORT-002` | `UC-07`、`UC-08`、`UC-17` |
| `NFR-PORT-003` | `UC-01`、`UC-04`、`UC-07`、`UC-08`、`UC-10` |
| `NFR-PORT-004` | `UC-17` |
| `DR-001` | `UC-03`、`UC-04` |
| `DR-002` | `UC-07`、`UC-08`、`UC-11` |
| `DR-003` | `UC-07`、`UC-15` |
| `DR-004` | `UC-09`、`UC-10`、`UC-12` |
| `DR-005` | `UC-07`、`UC-12` |
| `DR-006` | `UC-17` |

# P0 · 项目作品集

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**一组从实际需求出发做的系统，多数需求来自塔斯马尼亚。** 这个仓库是作品集的总入口：每个项目对应什么需求、体现什么能力、做到哪一步、在哪里查看。

## 关于这个作品集

模型能回答一个问题，还不等于一个机构能用起来的系统。机构还要知道：适用了哪条规则，依据什么证据，由谁批准，出了错怎么处理。这些项目练的就是这一部分。

我在霍巴特生活和学习，所以多数需求来自本地：塔州的议会和公开数据（P1、P8），农业和塔州雇主要求的工具（P5），本地的学生（P6），还有我自己在一个新城市找工作、建立人脉的需要（P3）。P7 和 P9 对应的需求不限于塔州。

这些项目都没有机构委托。P3 我自己在用，P6 有真实的读者，P7 是已上线的网站，P8 用的是真实的开放数据；P1、P5、P9 用模拟数据。

## 项目一览

| 项目 | 对应的需求 | 体现的能力 | 技术栈（Skills） | 数据和阶段 | 查看 |
|---|---|---|---|---|---|
| **P1** · Rivulet LocalOps（议会服务请求） | 塔州有 29 个议会，多数规模不大。AI 能给服务请求分类，但议会还得说明是哪条规则允许了这个决定、由谁负责。 | 把书面政策变成检查、人工批准和审计记录；在限定范围内把模型部署到云上 | Python · FastAPI · React.js · TypeScript · Microsoft Azure · Amazon Web Services (AWS) · Infrastructure as Code (IaC) · CI/CD · Microsoft Power BI · Large Language Models (LLM) · Responsible AI | 合成的请求；实时演示仅限受邀；没有在议会里验证过 | [仓库](https://github.com/Zeeekrom/rivulet-localops/blob/main/README.zh-CN.md) · [影片](https://zeeekrom.github.io/rivulet-localops/film/) · [回放](https://rivulet.evanh.dev/zh/) |
| **P2** · Crosswalk | 未公开 | — | — | — | — |
| **P3** · LifeOps Atlas（个人运营系统） | 在新城市找工作、建立人脉时，联系人、跟进和机会散落在日历、表格和聊天窗口里。 | 全栈系统设计；把多个来源核对成一份记录；AI 能读、能起草，不能改 | TypeScript · Node.js · PostgreSQL · Docker · REST APIs · ETL · Data Integration · Large Language Models (LLM) · Retrieval-Augmented Generation (RAG) | 一套安装，我自己在用；公开的演示是合成数据 | [仓库](https://github.com/Zeeekrom/lifeops-atlas-showcase/blob/main/README.zh-CN.md) · [影片](https://zeeekrom.github.io/lifeops-atlas-showcase/video/) · [回放](https://lifeops.evanh.dev/zh/) |
| **P4** · Outfitter | 未完待续 | — | — | — | — |
| **P5** · AgriSentry（农场监测） | 小农场的霜冻和病害风险记录散在纸上、表格里和人的脑子里。我抽样的 45 条塔州 IT 招聘广告（2026 年 9 到 11 月）里，9 条点名要 Power Platform 的产品。 | 业务分析；可配置的规则引擎；Power BI 看板；把 AI 限定在讲解 | C# · .NET · Microsoft Power BI · DAX · Data Modeling · Microsoft Azure · Infrastructure as Code (IaC) · CI/CD · Business Analysis · Microsoft Power Platform（只做了设计） | 模拟的读数；实时演示仅限受邀；Power Platform 那一层已设计、还没上线 | [仓库](https://github.com/Zeeekrom/agrisentry/blob/main/README.zh-CN.md) · [影片](https://zeeekrom.github.io/agrisentry/film/) · [讲解动画](https://zeeekrom.github.io/agrisentry/walkthrough/) |
| **P6** · Tasmania Student Notes（塔州学生笔记） | 本地学生用多种语言阅读，而学习、工作和生活的消息分散，又以英文为主。一个小的学生团队没有人手全部查证和翻译。 | 运营一份刊物；把 AI 智能体分成不同岗位，由人类编辑把关；七种语言 | JavaScript · Node.js · Docker · Microsoft Azure · AI Agents · Workflow Automation | 有真实的读者；网站是预览版；AI 编辑部还在试跑 | [仓库](https://github.com/Zeeekrom/tasmania-student-notes-showcase/blob/main/README.zh-CN.md) · [网站](https://tas-stu-notes-preview.azurewebsites.net/) |
| **P7** · Evan.H Portfolio（个人网站） | 作品集有两类读者：只有三十秒的，和想仔细看的。写成两份，内容很快就对不上。 | 前端工程；内容只维护一份；AI 向导只从这份内容里作答 | Next.js · React.js · TypeScript · Front-End Development · Azure Functions · CI/CD · Retrieval-Augmented Generation (RAG) | 已上线，公开 | [仓库](https://github.com/Zeeekrom/evan-huang-portfolio/blob/main/README.zh-CN.md) · [evanh.dev](https://evanh.dev/zh/) |
| **P8** · Parallax（塔州地址数据对账） | 在塔州，地址由议会分配、由州政府发布，双方各自公开一份，却没有人公布过两份差多少。 | 数据工程、数据质量和空间匹配；公布别人可以质疑的结果 | Python · SQL · Data Quality · Data Reconciliation · Geographic Information Systems (GIS) · ETL · Data Integration · Open Data · Test Automation | Launceston 的真实开放数据，只公布汇总 | [仓库](https://github.com/Zeeekrom/parallax-showcase/blob/main/README.zh-CN.md) · [影片](https://zeeekrom.github.io/parallax-showcase/film/) · [报告](https://github.com/Zeeekrom/parallax-showcase/blob/main/docs/report/RECONCILIATION_REPORT.zh-CN.md) |
| **P9** · Payment Reconciliation Engine（支付对账） | 通过多家渠道收款的企业，要凭自己控制不了、可能互相矛盾的报告，定下每一笔付款的状态。 | 对账和状态设计；只读的 AI 助手；独立测试 | Python · FastAPI · AI Agents · Large Language Models (LLM) · Retrieval-Augmented Generation (RAG) · Microsoft Azure · Infrastructure as Code (IaC) · CI/CD · Test Automation | 模拟的渠道；实时演示仅限受邀；没有真实付款 | [仓库](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md) · [影片](https://zeeekrom.github.io/payment-reconciliation-engine/film/) · [回放](https://agent.evanh.dev/zh/) |
| **P12** · 游戏灵感与研发库（Game Research Lab） | 一个人做小游戏，玩法、剧情、美术、程序都得管，同时验证 AI 工具到底能省多少事；学到的先用在子项目 **P12.1 · 《小红帽：后传》**（视觉小说）上。 | 黑盒游戏拆解；AI 风格锚定与开源工具基线评估；八层叙事策划（P12.1） | TypeScript · React · inkjs · AI Image Generation · Game Design | 个人非商业研究（2026-12-16 由原 T8/T8.1 迁入）；拆解做了一半；还没有可玩原型 | [仓库](https://github.com/Zeeekrom/game-research-lab-showcase/blob/main/README.zh-CN.md) |

每个项目自己的页面写明现在能做什么、什么还没做。

## 共同的设计原则

- **模型不做决定。** 用到模型的地方，它只提建议、讲解、起草或回答问题，决定由代码、书面规则或人来做。P8 完全不用模型。
- **由人批准。** 会影响到系统以外的事，都要等人签字。
- **可以核对。** 回放是真实运行的录制，并且照实标明。
- **写明边界。** 模拟数据就写模拟，没做完的就列为没做完。

## 用到的技术研究（[T0](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)）

| 研究 | 项目 | 做了什么 | 仓库 |
|---|---|---|---|
| **T3** · AI 独立测试 | **P9** | 查出人工审核环节的 2 个缺陷，两处修复都已并进主代码 | [ai-verification-evaluation-showcase](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md) |
| **T4** · AI Video Lab | **P1、P3、P5、P6、P9** | 给 P1、P3、P5、P9 做了影片，给 P6 做了三期每周简报 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase/blob/main/README.zh-CN.md) |
| **T5** · AgentOps & DevOps Engineering Lab | **P9** | AI 智能体在单独的副本里做了三件活，都审过；一件已并进主代码，另外两件等人决定 | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase/blob/main/README.zh-CN.md) |

更多 T 系列仓库：[T0 · t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)；C 系列仓库：[C0 · c0-beyond-code](https://github.com/Zeeekrom/c0-beyond-code/blob/main/README.zh-CN.md)

## 联系、状态和条款

有问题，或者想约个通话现场看：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。源代码大多是私有的，可以约代码讲解。

还在开发，最后更新于 2026 年 12 月 16 日。这些是个人的独立项目，不是官方服务，也没有得到任何议会、政府、大学或厂商的认可。每个项目的仓库各有自己的许可和条款。

© 2026 P0 Projects，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。

# P0 · 项目总览

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**做出有人用、有人玩、有人看的成品，上线之后一直维护。** 这个仓库是这个系列的总入口，说明这个系列是什么、现在有哪些项目、每个项目去哪看。

## 这是什么

让 AI 给出一个答案很容易。议会、农场、编辑部、支付团队还得说得清：是谁决定的，凭什么证据，答错了怎么办。

这里每个项目挑一个真实的场景，围着这个问题把整套东西做出来。场景是真的，用户多数是模拟的，下面的表里逐个写明。有真实用户的是两个：**P3** 我自己在用，**P6** 有真实的读者。

编号：**P**（project，项目）从 P1 到 P9，**P0** 就是这个总入口。P2 和 P4 没有公开，所以编号是跳着的。**T**（technology，技术）是我的技术研究，另外放，见 [t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)（T0）。某一项研究用进了哪个项目，两个编号都写出来。

## 现在有哪些

| 编号 | 项目 | 要回答的问题 | 数据和用户 | 去哪看 |
|---|---|---|---|---|
| **P1** | Rivulet LocalOps（议会服务请求） | AI 能不能帮着分诊议会的服务请求，而决定由书面政策做、最后由人批准？ | 合成的请求，没有在议会里验证过 | [仓库](https://github.com/Zeeekrom/rivulet-localops/blob/main/README.zh-CN.md) · [影片 3:43](https://zeeekrom.github.io/rivulet-localops/film/) · [回放](https://rivulet.evanh.dev/zh/) |
| **P3** | LifeOps Atlas（个人运营系统） | 一个人的联系人、跟进和机会，能不能都在一份核对过的记录里，AI 能读、不能改？ | 一套安装，我自己在用；公开的演示是合成数据 | [仓库](https://github.com/Zeeekrom/lifeops-atlas-showcase/blob/main/README.zh-CN.md) · [影片 1:04](https://zeeekrom.github.io/lifeops-atlas-showcase/video/) · [回放](https://lifeops.evanh.dev/zh/) |
| **P5** | AgriSentry（农场监测） | 农场能不能早点收到风险告警，数字全由规则定，AI 只讲解，由人批准？ | 模拟的读数，没有在农场里验证过 | [仓库](https://github.com/Zeeekrom/agrisentry/blob/main/README.zh-CN.md) · [影片 2:37](https://zeeekrom.github.io/agrisentry/film/) · [讲解动画](https://zeeekrom.github.io/agrisentry/walkthrough/) |
| **P6** | Tasmania Student Notes（塔州学生笔记） | 一份学生刊物能不能靠 AI 智能体出七种语言，而每个成果都由人类编辑批准？ | 有真实的读者；网站是预览版，AI 编辑部还在试跑 | [仓库](https://github.com/Zeeekrom/tasmania-student-notes-showcase/blob/main/README.zh-CN.md) · [网站](https://tas-stu-notes-preview.azurewebsites.net/) |
| **P7** | Evan.H Portfolio（个人网站） | 同一份内容能不能既给只有三十秒的人看，又给想四处逛的人看，再配一个只从这份内容里作答的向导？ | 已上线，公开 | [仓库](https://github.com/Zeeekrom/evan-huang-portfolio/blob/main/README.zh-CN.md) · [evanh.dev](https://evanh.dev/zh/) |
| **P8** | Parallax（塔州地址数据对账） | 两级政府对同一批地址的公开记录，到底差多少？ | 真实的开放数据，只公布汇总 | [仓库](https://github.com/Zeeekrom/parallax-showcase/blob/main/README.zh-CN.md) · [影片 0:54](https://zeeekrom.github.io/parallax-showcase/film/) · [报告](https://github.com/Zeeekrom/parallax-showcase/blob/main/docs/report/RECONCILIATION_REPORT.zh-CN.md) |
| **P9** | Payment Reconciliation Engine（支付对账） | 几个支付渠道说法不一时，能不能由代码定下每一笔的状态，AI 只读、只解释、只起草？ | 模拟的渠道，没有真实付款 | [仓库](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md) · [影片 3:57](https://zeeekrom.github.io/payment-reconciliation-engine/film/) · [回放](https://agent.evanh.dev/zh/) |

每个项目自己的页面上写着：现在能做什么，什么还没做，不能把它当成什么。

## 它们的共同点

- **模型不做决定。** 用到模型的地方，它只提建议、讲解、起草或回答问题；决定由代码、书面规则或人来做。
- **由人签字。** 会影响到系统外面的事，都要等人批准。
- **事后查得到。** 回放是真实运行的录制，也照实标明。
- **边界写在明处。** 模拟数据就写模拟，没做完的就列在没做完里。

P8 完全不用模型：每一条判断由固定的规则起草，由人复核。

## 已经用进来的技术研究

| 项目 | 技术 | 做了什么 |
|---|---|---|
| **P9** | **T3** · AI 独立测试 | 查出人工审核环节的 2 个缺陷，两处修复都已并进主代码 |
| **P9** | **T5** · AgentOps & DevOps Engineering Lab | AI 智能体在单独的副本里做了三件活，都审过；一件已并进主代码，另外两件等人决定 |
| **P1、P3、P5、P6、P9** | **T4** · AI Video Lab | 给 P1、P3、P5、P9 做了影片，给 P6 做了三期每周简报 |

细节和研究本身见 [t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

## 联系、状态和条款

有问题，或者想约个通话现场看：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。源代码和代码讲解可以约着看，大部分源代码是私有的。

还在做，最后更新于 2026 年 11 月 29 日。这些是个人的独立项目，不是官方服务，也没有得到这里提到的任何议会、政府、大学或厂商的认可。每个项目的仓库各有自己的许可和条款。

© 2026 P0 Projects，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。

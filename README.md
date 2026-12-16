# P0 · Projects

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A portfolio of systems built from real needs, most of them in Tasmania.** This repository is its front page: the need behind each project, what the project shows, how far it has got, and where to see it.

## About this portfolio

A model that can answer a question is not yet a system an organisation can run. The organisation also has to know which rule applied, what evidence was used, who approved the result, and what happens when it is wrong. These projects are my practice in building that part.

I live and study in Hobart, so most of the needs are local. They come from Tasmanian councils and public records (P1, P8), from farming and the tools Tasmanian employers ask for (P5), from students here (P6), and from my own work of finding a job and building a network in a new city (P3). P7 and P9 answer needs that are not specific to Tasmania.

No organisation commissioned these projects. P3 is used by me, P6 publishes for real readers, P7 is a live website and P8 works on real open data. P1, P5 and P9 run on simulated data.

## Projects

| Project | The need | What it shows | Tech stack and skills | Data and stage | See |
|---|---|---|---|---|---|
| **P1** · Rivulet LocalOps | Tasmania has 29 councils, most of them small. AI can sort a service request; the council still has to show which rule allowed a decision and who is accountable for it. | Turning a written policy into checks, human approval and an audit record; running a model in the cloud within limits | Python · FastAPI · React.js · TypeScript · Microsoft Azure · Amazon Web Services (AWS) · Infrastructure as Code (IaC) · CI/CD · Microsoft Power BI · Large Language Models (LLM) · Responsible AI | Synthetic requests; live demo by invitation; not validated with a council | [Repository](https://github.com/Zeeekrom/rivulet-localops) · [film](https://zeeekrom.github.io/rivulet-localops/film/) · [replay](https://rivulet.evanh.dev/) |
| **P2** · Crosswalk | Not public | — | — | — | — |
| **P3** · LifeOps Atlas | Looking for work and building a network in a new city, with contacts, follow-ups and opportunities spread over a calendar, a spreadsheet and chat windows. | Full-stack system design; one checked record from several sources; AI that can read it and draft, but not change it | TypeScript · Node.js · PostgreSQL · Docker · REST APIs · ETL · Data Integration · Large Language Models (LLM) · Retrieval-Augmented Generation (RAG) | One installation, used by me; the public demo is synthetic | [Repository](https://github.com/Zeeekrom/lifeops-atlas-showcase) · [film](https://zeeekrom.github.io/lifeops-atlas-showcase/video/) · [replay](https://lifeops.evanh.dev/) |
| **P4** · Outfitter | To be continued | — | — | — | — |
| **P5** · AgriSentry | A small farm's records of frost and disease risk sit on paper, in spreadsheets and in people's heads. Of 45 Tasmanian IT job ads I sampled (September to November 2026), 9 named a Power Platform product. | Business analysis; a configurable rule engine; a Power BI dashboard; AI limited to explaining | C# · .NET · Microsoft Power BI · DAX · Data Modeling · Microsoft Azure · Infrastructure as Code (IaC) · CI/CD · Business Analysis · Microsoft Power Platform (design only) | Simulated readings; live demo by invitation; the Power Platform layer is designed, not yet live | [Repository](https://github.com/Zeeekrom/agrisentry) · [film](https://zeeekrom.github.io/agrisentry/film/) · [walkthrough](https://zeeekrom.github.io/agrisentry/walkthrough/) |
| **P6** · Tasmania Student Notes | Students here read in many languages, while news about study, work and local life is scattered and in English. A small student team cannot research, check and translate all of it. | Running a publication; organising AI agents into separate roles with a human editor; seven languages | JavaScript · Node.js · Docker · Microsoft Azure · AI Agents · Workflow Automation | Real readers; preview website; the agent newsroom is still in trials | [Repository](https://github.com/Zeeekrom/tasmania-student-notes-showcase) · [website](https://tas-stu-notes-preview.azurewebsites.net/) |
| **P7** · Evan.H Portfolio | A portfolio has two readers: one with thirty seconds, and one who wants to look around. Written twice, the two copies drift apart. | Front-end engineering; one source of content; an AI guide that answers only from it | Next.js · React.js · TypeScript · Front-End Development · Azure Functions · CI/CD · Retrieval-Augmented Generation (RAG) | Live and public | [Repository](https://github.com/Zeeekrom/evan-huang-portfolio) · [evanh.dev](https://evanh.dev/) |
| **P8** · Parallax | In Tasmania, councils assign addresses and the State publishes them. Both publish their own version, and nobody publishes how far the two agree. | Data engineering, data quality and spatial matching; publishing results that others can challenge | Python · SQL · Data Quality · Data Reconciliation · Geographic Information Systems (GIS) · ETL · Data Integration · Open Data · Test Automation | Real open data for Launceston, published as aggregates | [Repository](https://github.com/Zeeekrom/parallax-showcase) · [film](https://zeeekrom.github.io/parallax-showcase/film/) · [report](https://github.com/Zeeekrom/parallax-showcase/blob/main/docs/report/RECONCILIATION_REPORT.md) |
| **P9** · Payment Reconciliation Engine | A business paid through several providers has to settle each payment from reports it does not control, and which can disagree. | Reconciliation and state design; a read-only AI assistant; independent testing | Python · FastAPI · AI Agents · Large Language Models (LLM) · Retrieval-Augmented Generation (RAG) · Microsoft Azure · Infrastructure as Code (IaC) · CI/CD · Test Automation | Simulated channels; live demo by invitation; no real payments | [Repository](https://github.com/Zeeekrom/payment-reconciliation-engine) · [film](https://zeeekrom.github.io/payment-reconciliation-engine/film/) · [replay](https://agent.evanh.dev/) |
| **P12** · Game Research Lab | Making a small game on my own means covering mechanics, story, art and code, and testing how far AI tools actually save work — applied first to **P12.1 · Little Red: Sequel** (visual novel). | Black-box game teardowns; AI style-anchoring & tool evaluation; eight-layer narrative design (P12.1) | TypeScript · React · inkjs · AI Image Generation · Game Design | Personal non-commercial study (moved from T8/T8.1 on 16 Dec 2026); teardowns half done; no playable prototype yet | [Repository](https://github.com/Zeeekrom/game-research-lab-showcase) |

Each project's own page sets out what works today and what is not built.

## Shared principles

- **The model does not decide.** Where one is used, it suggests, explains, drafts or answers questions. Code, a written rule or a person decides. P8 uses no model at all.
- **A person approves.** Anything that would act outside the system waits for someone to sign it.
- **The work can be checked.** Replays are recordings of real runs, and are labelled as such.
- **Limits are stated.** Simulated data is called simulated, and unfinished work is listed as unfinished.

## Technology studies used in these projects ([T0](https://github.com/Zeeekrom/t0-tech-lab))

| Study | Project | What was done | Repository |
|---|---|---|---|
| **T3** · Independent AI testing | **P9** | Found two defects in the human-review step; both fixes are in the main code | [ai-verification-evaluation-showcase](https://github.com/Zeeekrom/ai-verification-evaluation-showcase) |
| **T4** · AI Video Lab | **P1, P3, P5, P6, P9** | Films for P1, P3, P5 and P9, and three issues of P6's weekly news brief | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase) |
| **T5** · AgentOps & DevOps Engineering Lab | **P9** | Agents did three reviewed jobs on a separate copy; one is in the main code, two are waiting for a person's decision | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase) |

More T-series repositories: [T0 · t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab); C-series repositories: [C0 · c0-beyond-code](https://github.com/Zeeekrom/c0-beyond-code)

## Contact, status and terms

Questions, or a live tour on a call: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com). Most source code is private; a code walkthrough is available on request.

In active development; last updated 16 December 2026. These are independent personal projects, not official services, and not endorsed by any council, government, university or vendor. Each project's repository has its own licence and terms.

© 2026 P0 Projects. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.

# P0 · Projects

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Products built to be used, played or read, and kept running after they ship.** This repository is the front page of the series. It says what the series is, what is in it now, and where to find each project.

## What this is

Getting an AI to produce an answer is easy. A council, a farm, a newsroom or a payments team also has to be able to say who decided, on what evidence, and what happens when the answer is wrong.

Each project here takes one real setting and builds the whole thing around that question. The settings are real; most of the users are simulated, and the table below says which. Two projects have real users: **P3** is used by its owner, and **P6** publishes for real readers.

The numbers: **P** (project) runs from P1 to P9, and **P0** is this front page. P2 and P4 are private, so the numbers skip. **T** (technology) numbers are my technology studies, kept separately at [t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab) (T0). Where a study has been used in a project, both numbers are given.

## The projects

| No. | Project | The question | Data and users | Where to look |
|---|---|---|---|---|
| **P1** | Rivulet LocalOps | Can AI help triage council service requests while a written policy decides and a person approves? | Synthetic requests; not validated with a council | [Repository](https://github.com/Zeeekrom/rivulet-localops) · [film, 3:43](https://zeeekrom.github.io/rivulet-localops/film/) · [replay](https://rivulet.evanh.dev/) |
| **P3** | LifeOps Atlas | Can one person's contacts, follow-ups and opportunities live in one checked record that AI can read but not change? | One installation, used by its owner; the public demo is synthetic | [Repository](https://github.com/Zeeekrom/lifeops-atlas-showcase) · [film, 1:04](https://zeeekrom.github.io/lifeops-atlas-showcase/video/) · [replay](https://lifeops.evanh.dev/) |
| **P5** | AgriSentry | Can a farm get early risk alerts where rules own every number, AI only explains, and a person approves? | Simulated readings; not validated with a farm | [Repository](https://github.com/Zeeekrom/agrisentry) · [film, 2:37](https://zeeekrom.github.io/agrisentry/film/) · [walkthrough](https://zeeekrom.github.io/agrisentry/walkthrough/) |
| **P6** | Tasmania Student Notes | Can a student publication run in seven languages with AI agents, and a human editor approve every result? | Real readers; the website is a preview and the agent newsroom is still in trials | [Repository](https://github.com/Zeeekrom/tasmania-student-notes-showcase) · [website](https://tas-stu-notes-preview.azurewebsites.net/) |
| **P7** | Evan.H Portfolio | Can one set of content serve a reader with thirty seconds and one who wants to look around, with a guide that answers only from it? | Live and public | [Repository](https://github.com/Zeeekrom/evan-huang-portfolio) · [evanh.dev](https://evanh.dev/) |
| **P8** | Parallax | How far do two governments' public records of the same addresses disagree? | Real open data, published as aggregates | [Repository](https://github.com/Zeeekrom/parallax-showcase) · [film, 0:54](https://zeeekrom.github.io/parallax-showcase/film/) · [report](https://github.com/Zeeekrom/parallax-showcase/blob/main/docs/report/RECONCILIATION_REPORT.md) |
| **P9** | Payment Reconciliation Engine | When payment channels disagree, can code settle every status while AI only reads, explains and drafts? | Simulated channels; no real payments | [Repository](https://github.com/Zeeekrom/payment-reconciliation-engine) · [film, 3:57](https://zeeekrom.github.io/payment-reconciliation-engine/film/) · [replay](https://agent.evanh.dev/) |

Each project's own page says what works today, what is not built, and what it must not be mistaken for.

## What they have in common

- **The model does not decide.** Where one is used, it suggests, explains, drafts or answers questions. Code, a written rule or a person decides.
- **A person signs.** Anything that would act outside the system waits for someone to approve it.
- **It can be checked afterwards.** Replays are recordings of real runs and say so.
- **The limits are written down.** Simulated data is called simulated, and what is unfinished is listed as unfinished.

P8 uses no model at all: fixed rules draft every judgement, and a person reviews them.

## Technology studies already used here

| Project | Study | What was done |
|---|---|---|
| **P9** | **T3** · Independent AI testing | Found two defects in the human-review step; both fixes are in the main code |
| **P9** | **T5** · AgentOps & DevOps Engineering Lab | Agents did three reviewed jobs on a separate copy; one is in the main code, two are waiting for a person's decision |
| **P1, P3, P5, P6, P9** | **T4** · AI Video Lab | Films for P1, P3, P5 and P9, and three issues of P6's weekly news brief |

Details, and the studies themselves, are at [t0-tech-lab](https://github.com/Zeeekrom/t0-tech-lab).

## Contact, status and terms

Questions, or a live tour on a call: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com). Source code and code walkthroughs are available on request; most of the source is private.

In active development; last updated 29 November 2026. These are independent personal projects, not official services, and not endorsed by any council, government, university or vendor named here. Each project's repository has its own licence and terms.

© 2026 P0 Projects. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.

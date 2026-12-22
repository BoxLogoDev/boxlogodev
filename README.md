# Forward deployed engineer, rooted in SAP

I'm an SAP consultant and ABAP developer in Seoul. SAP is the system many large companies use to run finance, purchasing and production, so a mistake there ends up in the books. I have worked on SAP projects since 2021, first in ABAP development across modules and since 2024 in finance and treasury. Now I also build AI tools for the people who use and run those systems.

Running SAP in production taught me to start with the workflow, not the model. I find the step where work gets stuck, build for that step, test it on real support questions, and stay on after go-live. The AI gathers evidence and proposes; a person accountable for the system approves the change.

> SAP 현장에서 일하는 컨설턴트이자 ABAP 개발자입니다. 업무가 막히는 지점을 찾아 AI 도구를 만들고, 실제 문의로 검증한 뒤 운영까지 맡습니다.

[Blog](https://www.boxlogodev.com/en) · [LinkedIn](https://www.linkedin.com/in/boxlogodev/) · [npm](https://www.npmjs.com/package/@boxlogodev/sapstack-mcp)

## What I've put into production at work

- **A knowledge service for SAP operations.** It answers support questions and cannot change the SAP system (read-only RAG + MCP). Strict accuracy on a 295-question eval set rose from 76% to 97%, with a separate 47-question set held out to catch overfitting. After rollout to all ERP users at a manufacturer, simple support inquiries fell by more than 80%.
- **An AI desktop assistant for SAP users.** Company sign-in, group-based access, masking of personal data, and a way to request changes without leaving the app.
- **Rollouts of S/4HANA, SAP's current ERP.** I led the rollout for one business unit and am delivering a second, covering consulting and ABAP development. I also run finance and treasury operations for 30+ overseas entities.

## Independent and open-source work

**[vibing-steampunk](https://github.com/oisee/vibing-steampunk)** is an open-source project by [oisee](https://github.com/oisee) that lets AI agents work with ABAP, SAP's programming language, over MCP. Four of my fixes are merged. Most of them stop the tool from telling an agent something untrue about the SAP system:

| Fix | What changed |
|---|---|
| [#424](https://github.com/oisee/vibing-steampunk/pull/424) | Activating an object that doesn't exist is no longer reported as a success |
| [#425](https://github.com/oisee/vibing-steampunk/pull/425) | Syntax check no longer breaks when it is given a source URL |
| [#426](https://github.com/oisee/vibing-steampunk/pull/426) | Features are no longer reported as missing because the server refuses the `OPTIONS` method |
| [#427](https://github.com/oisee/vibing-steampunk/pull/427) | Export no longer ignores `file_path` and saves somewhere else without saying so |

**[BoxLogo ERP Status](https://www.boxlogodev.com/en/product/sapstack)** (formerly sapstack) is my own product, a Windows app that helps SAP users work through incidents. It proposes causes, says what evidence would rule each one out, and pairs every fix with a rollback. The app's source is private. The MCP server is on npm under the MIT license as [`@boxlogodev/sapstack-mcp`](https://www.npmjs.com/package/@boxlogodev/sapstack-mcp).

**[Argus](https://github.com/BoxLogoDev/argus-counts)** is a hackathon prototype for warehouse stock counts. SAM 3.1 counts the boxes in a photo and the code compares that count with the book quantity. Live model calls have run only on one generated photo and crops of it, so accuracy in a real warehouse is untested. The repo uses a mock counter by default.

**[SayToPay](https://github.com/BoxLogoDev/saytopay)** is a hackathon prototype that turns one sentence into a PayPal sandbox order. The model picks items and quantities, with a rules parser as fallback. The server sets every price.

**[GovHelpers](https://www.govhelpers.com)** is a public guide to Korean government support programs that I built and run.

## Tools and background

- **SAP:** ABAP, ABAP Cloud / RAP, S/4HANA (cloud and on-premise), FI, CO, TR, Fiori
- **AI:** RAG, MCP servers, LLM agents, eval design, in TypeScript and Python
- **Certified:** SAP Back-End Developer (ABAP Cloud), SAP ABAP with NetWeaver, SAP FI, Palantir Foundry Foundations
- **Studied:** accounting, then an MBA in digital transformation

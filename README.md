# Hi, I'm Vishal 👋

**Lead AI Product Manager @ Vanguard — Agentic AI & Evals** · ex-T-Mobile, eBay · Stanford GSB

I lead agentic AI products from 0→1, and I build the evals and guardrails that decide when an agent is safe to ship. 10+ years across fintech, SaaS and marketplaces: **$9B+ in revenue platforms, 29M+ MAU, $300M+ in cost savings**.

**Outside proof:** 140 merged PRs and 139 fixes at **OpenAI, Apple, Microsoft, Google, Meta, Amazon (AWS), NVIDIA, Intel, IBM, AMD Research, Cisco (incl. Splunk), Juniper (HPE), Datadog, Elastic, Grafana, Temporal, UiPath, Vercel, eBay, GoDaddy, Mozilla, Alibaba, Docker, Workday and Oracle** ([details](#-proof-from-outside))

## 💼 What I've shipped

| | What I shipped | Results |
|---|---|---|
| 🏦 **Vanguard** | **Agentic Developer Experience:** the evals & guardrails framework used org-wide to build and ship AI agents, with golden-path templates and SDKs in the release path<br><br>**AI Digital Advisor:** the 0→1 agentic advisor for clients, now in limited client beta | *DevEx:* **35%** faster from idea to production agent · **100%** of agent launches gated · **98–100%** of issues caught before release · adopted by **6 Vanguard orgs**<br><br>*Advisor:* **85–96%** verified task success · **98%** financial-fact accuracy · **zero** unsafe actions |
| 🏢 **T-Mobile** | One of the first autonomous enterprise agentic AI platforms in US telecom | **75%** adoption · **60%** containment · **80%** CSAT · **30%** fewer support calls |
| 🛒 **eBay** | **Platform modernization:** API standardization and the move to cloud-native microservices across hundreds of teams<br><br>**Developer Experience:** self-service developer portal, SDK toolkits, and sandbox environments | *Platform:* **$300M+** in savings · **+35%** adoption · **99.9%** seller-API availability<br><br>*DevEx:* **40%** less integration time for third-party developers |

🏅 **Patent:** sole inventor, U.S. provisional application for agentic AI orchestration and governance

🏆 **Evals & Guardrails Framework**, Vanguard: used org-wide, presented at the 2026 Vanguard AI Summit · **Top Product Leader**, T-Mobile (2025) · AI strategy keynote to **1,200+**

## ✅ Proof from outside

**140 merged PRs · 139 fixes in 126 outside repos.** None of these maintainers work with me. **[See all 140 on GitHub →](https://github.com/search?q=author%3Avishalhabib99+is%3Apr+is%3Amerged+-user%3Avishalhabib99&type=pullrequests)**

| Company | What my fix did |
|---|---|
| **OpenAI** · [`tart`](https://github.com/openai/tart/pull/1429) (8.1K★) | Rejects `--dir` and `--disk` values without a path instead of crashing · [`tart list --quiet`](https://github.com/openai/tart/pull/1430) no longer probes every VM's disk image (2 fixes) |
| **Apple** · [`pkl-go`](https://github.com/apple/pkl-go/pull/295) | Fixes how Apple's Pkl config language converts time values in Go · also [`GCGC`](https://github.com/apple/GCGC/pull/30) |
| **Microsoft** · [`mcp-for-beginners`](https://github.com/microsoft/mcp-for-beginners/pull/1213) (17.8K★) | Course servers failed on a fresh install; now they start (3 fixes) · also [`AutoGenesis`](https://github.com/microsoft/AutoGenesis/pull/33), [`copilot-pro-dev-samples`](https://github.com/pnp/copilot-pro-dev-samples/pull/185), [`MultiAgent-Accelerator`](https://github.com/microsoft/MultiAgent-Accelerator/pull/19), [`mcp-interviewer`](https://github.com/microsoft/mcp-interviewer/pull/54) |
| **Google** · [`mcp-security`](https://github.com/google/mcp-security/pull/323) | Accepts an explicit `null` for parameters that default to `None` |
| **Meta** · [`lexical`](https://github.com/meta/lexical/pull/9851) (24.1K★) | Deleting a table row no longer drops a merged cell changed earlier in the same update · also [`TorchRL`](https://github.com/pytorch/rl/pull/4711) (3.6K★) |
| **Amazon (AWS)** · [`threat-composer`](https://github.com/awslabs/threat-composer/pull/371) | Keeps the AI tool's output clean so agents can read it, and accepts empty optional fields · also [9 AWS sample repos](https://github.com/search?q=author%3Avishalhabib99+is%3Apr+is%3Amerged+org%3Aaws-samples&type=pullrequests) |
| **NVIDIA** · [`aistore`](https://github.com/NVIDIA/aistore/pull/395) | Keeps its MCP tools installing after the breaking MCP 2.0 release |
| **Intel** · [`dokimi`](https://github.com/intel/dokimi/pull/243) | Doc sources broke on MCP 2.x; now they work (2 fixes) |
| **IBM** · [`Qiskit/mcp-servers`](https://github.com/Qiskit/mcp-servers/pull/225) | Docs now use the tool names agents actually see |
| **AMD Research** · [`intellikit`](https://github.com/AMDResearch/intellikit/pull/202) | Profiling tools accept the empty filter they advertise; my agent's first PR, merged in 41 minutes |
| **Cisco (incl. Splunk)** · [`mcp-scanner`](https://github.com/cisco-ai-defense/mcp-scanner/pull/291) | Its example test server runs again on MCP 2.x · also Splunk's AI investigator servers start again ([`splunk-mltk-container-docker`](https://github.com/splunk/splunk-mltk-container-docker/pull/75)) |
| **Juniper (HPE)** · [`junos-mcp-server`](https://github.com/Juniper/junos-mcp-server/pull/35) | The server installs cleanly again, not just in CI |
| **Datadog** · [`dd-trace-py`](https://github.com/DataDog/dd-trace-py/pull/21832) | Its LLM Observability tracing no longer fails Bedrock streaming agent calls when a tool input arrives as a dict |
| **Elastic** · [`elastic-labs`](https://github.com/elastic/elastic-labs/pull/608) (1.1K★) | Search errors no longer corrupt the stream the agent reads · also [`relevance-studio`](https://github.com/elastic/relevance-studio/pull/47) |
| **Grafana** · [`alloy`](https://github.com/grafana/alloy/pull/7714) (3.7K★) | Alloy no longer crashes when Kubernetes misses a monitor delete, and stops scraping the deleted target |
| **Temporal** · [`ai-integrations`](https://github.com/temporalio/ai-integrations/pull/692) | Its LangSmith and Deep Agents plugins install with the current LangSmith releases again |
| **UiPath** · [`uipath-dev-python`](https://github.com/UiPath/uipath-dev-python/pull/144) | Its MCP server starts again on a fresh install |
| **Vercel** · [`next-devtools-mcp`](https://github.com/vercel/next-devtools-mcp/pull/171) | Tells the agent why it can't reach a Next.js dev server on the port it asked for, instead of reporting no tools; merged unchanged by the maintainer, me as commit author |
| **eBay** · [`evo-web`](https://github.com/eBay/evo-web/pull/1143) | Visited links in its design system's dark theme pointed at an undefined color token; now they use a defined one |
| **GoDaddy** · [`cli`](https://github.com/godaddy/cli/pull/431) | Adding an SRV or TLSA record checked conflicts against the short name instead of the full record name, so it blamed an unrelated CNAME and `--replace-conflicting-types` could delete it; now it checks the right name |
| **Mozilla** · [`rhino`](https://github.com/mozilla/rhino/pull/2603) | In its JavaScript engine, `splice()` with no arguments skipped the spec steps, so it ignored `Symbol.species`, never set `length` and didn't throw on a frozen array; now it runs like `splice(0, 0)` |
| **Alibaba Cloud** · [`alibabacloud-observability-mcp-server`](https://github.com/aliyun/alibabacloud-observability-mcp-server/pull/82) | Its README install pulled in mcp 2.x, so the server failed on import; now it caps mcp below 2, and an explicit `null` search text no longer fails validation |
| **Docker** · [`docker-agent`](https://github.com/docker/docker-agent/pull/5078) | When an agent's `edit_file` text matched more than once, it silently edited the first match and reported success, so the wrong code could change; now it refuses ambiguous edits and asks for more context, overlapping matches included |
| **Workday** · [`canvas-kit`](https://github.com/Workday/canvas-kit/pull/4262) | Its Tabs component re-rendered forever with no items, an initial tab and an overflow button; now rendering settles |
| **Oracle** · [`mcp`](https://github.com/oracle/mcp/pull/524) | Its Database Tools MCP server printed `ragify_column` progress messages to stdout, which corrupts the stdio JSON-RPC stream and breaks the agent's connection; they now go to the log |

> "Thank you for the exact tools/list results and for explaining the effect on clients that use annotations for approval." ([`codebase-memory-mcp` maintainer](https://github.com/DeusData/codebase-memory-mcp/issues/2118#issuecomment-5609248676))

<details><summary><b>▶️ 108-second walkthrough</b> (AI-narrated)</summary><br>

https://github.com/user-attachments/assets/6aa21295-1a14-428e-826d-9bea045ccd37

</details>

<details><summary><b>Biggest projects</b>: langflow (157K★), mcp-for-blender (36.6K★), DeepCode (16.9K★) and 2 more</summary>

- [`langflow`](https://github.com/langflow-ai/langflow/pull/15565) (157K★): built on [my PR](https://github.com/langflow-ai/langflow/pull/15523), me as co-author
- [`mcp-for-blender`](https://github.com/ahujasid/mcp-for-blender/commit/250c00deca845c04df8c72e5b324291ee4969054) (36.6K★): me as commit author
- [`DeepCode`](https://github.com/HKUDS/DeepCode/pull/261) (16.9K★): drafted by my fix-upstream agent
- [`davinci-resolve-mcp`](https://github.com/samuelgursky/davinci-resolve-mcp/pull/274) (4.5K★): [shipped in v4.8.29](https://github.com/samuelgursky/davinci-resolve-mcp/releases/tag/v4.8.29) with credit
- [`jupyter-mcp-server`](https://github.com/datalayer/jupyter-mcp-server/pull/480) (1.3K★): [2 fixes](https://github.com/datalayer/jupyter-mcp-server/pull/482)

</details>

<details><summary>The other 80 merged fixes</summary>

[`Skill_Seekers`](https://github.com/yusufkaraaslan/Skill_Seekers/pull/476) (15.4K★) · [`ha-mcp`](https://github.com/homeassistant-ai/ha-mcp/pull/2327) (8.2K★) · [`exa-mcp-server`](https://github.com/exa-labs/exa-mcp-server/pull/445) (5.3K★) · [`dbhub`](https://github.com/bytebase/dbhub/pull/470) (4.0K★) · [`google_workspace_mcp`](https://github.com/taylorwilsdon/google_workspace_mcp/pull/1230) (3.6K★) · [`shadcn-ui-mcp-server`](https://github.com/Jpisnice/shadcn-ui-mcp-server/pull/62) (3.1K★) · [`stealth-browser-mcp`](https://github.com/vibheksoni/stealth-browser-mcp/pull/36) (3.4K★) · [`freecad-mcp`](https://github.com/neka-nat/freecad-mcp/pull/164) (3.6K★) · [`zennotes`](https://github.com/ZenNotes/zennotes/pull/929) (2.6K★) · [`docmd`](https://github.com/docmd-io/docmd/pull/260) (2.6K★) · [`kordoc`](https://github.com/chrisryugj/kordoc/pull/147) (3.2K★) · [`mcp2cli`](https://github.com/knowsuchagency/mcp2cli/pull/126) (2.4K★) · [`llm-wiki-compiler`](https://github.com/atomicstrata/llm-wiki-compiler/pull/270) (2.3K★) · [`telegram-mcp`](https://github.com/chigwell/telegram-mcp/pull/266) (2.1K★) · [`open-ontologies`](https://github.com/fabio-rovai/open-ontologies/pull/317) (3.2K★) · [`chunkhound`](https://github.com/chunkhound/chunkhound/pull/437) (1.5K★) · [`garmin_mcp`](https://github.com/Taxuspt/garmin_mcp/pull/443) (1.6K★) · [`solomd`](https://github.com/zhitongblog/solomd/pull/407) (1.8K★) · [`rhinomcp`](https://github.com/jingcheng-chen/rhinomcp/pull/62) (1.3K★) · [`LightAgent`](https://github.com/wanxingai/LightAgent/pull/118) (1.3K★) · [`coding-tools-mcp`](https://github.com/xyTom/coding-tools-mcp/pull/96) (1.2K★) · [`aimock`](https://github.com/CopilotKit/aimock/pull/529) (1.0K★, 2 fixes: [#529](https://github.com/CopilotKit/aimock/pull/529), [#533](https://github.com/CopilotKit/aimock/pull/533)) · [`retentioneering-tools`](https://github.com/retentioneering/retentioneering-tools/pull/179) (944★) · [`AgentChat`](https://github.com/Shy2593666979/AgentChat/pull/55) (933★) · [`Android-MCP`](https://github.com/CursorTouch/Android-MCP/pull/36) (922★) · [`memorix`](https://github.com/AVIDS2/memorix/pull/329) (921★) · [`projectmem`](https://github.com/riponcm/projectmem/pull/26) (879★) · [`jadx-mcp-server`](https://github.com/zinja-coder/jadx-mcp-server/pull/69) (840★) · [`maverick-mcp`](https://github.com/wshobson/maverick-mcp/pull/318) (721★) · [`tokensave`](https://github.com/aovestdipaperino/tokensave/pull/713) (698★) · [`MisakaNet`](https://github.com/Ikalus1988/MisakaNet/pull/3515) (557★) · [`ignidash`](https://github.com/schelskedevco/ignidash/pull/69) (296★) · [`mitmproxy-mcp`](https://github.com/snapspecter/mitmproxy-mcp/pull/32) (135★) · [`llm-context.py`](https://github.com/cyberchitta/llm-context.py/pull/29) · [`unsplash-mcp-server`](https://github.com/hellokaton/unsplash-mcp-server/pull/18) · [`jdocmunch-mcp`](https://github.com/jgravelle/jdocmunch-mcp/pull/163) · [`MacOS-MCP`](https://github.com/CursorTouch/MacOS-MCP/pull/69) · [`MCP-PostgreSQL-Ops`](https://github.com/call518/MCP-PostgreSQL-Ops/pull/71) · [`LivePilot`](https://github.com/dreamrec/LivePilot/pull/99) · [`cognicore-env`](https://github.com/cognicore-dev/cognicore-env/pull/152) · [`chiasmus`](https://github.com/yogthos/chiasmus/pull/55) · [`open-meteo-mcp`](https://github.com/cmer81/open-meteo-mcp/pull/81) · [`devglobe`](https://github.com/sajeetharan/devglobe/pull/463) · [`osm-mcp-server`](https://github.com/yuiseki/osm-mcp-server/pull/43) · [`concord-mcp`](https://github.com/Get-Concord-AI/concord-mcp/pull/185) · [`taskdog`](https://github.com/Kohei-Wada/taskdog/pull/1253) · [`knowledge-rag`](https://github.com/lyonzin/knowledge-rag/pull/236) · [`mcp-jenkins`](https://github.com/lanbaoshen/mcp-jenkins/pull/106) · [`palinode`](https://github.com/phasespace-labs/palinode/pull/240) · [`ai-toolbox`](https://github.com/desplega-ai/ai-toolbox/pull/38) · [`geml`](https://github.com/geml-spec/geml/pull/42) · [`CONTINUUM`](https://github.com/Cyrax321/CONTINUUM/pull/1643) · [`phone-mcp`](https://github.com/hao-cyber/phone-mcp/pull/14) · [`mcp-server-for-revit-python`](https://github.com/mcp-servers-for-revit/mcp-server-for-revit-python/pull/65) · [`adeu`](https://github.com/dealfluence/adeu/pull/163) · [`django-orm-lens`](https://github.com/FROWNINGdev/django-orm-lens/pull/138) (2 fixes: [#138](https://github.com/FROWNINGdev/django-orm-lens/pull/138), [#161](https://github.com/FROWNINGdev/django-orm-lens/pull/161)) · [`srclight`](https://github.com/srclight/srclight/pull/46) · [`eval-view`](https://github.com/hidai25/eval-view/pull/273) · [`people-context`](https://github.com/JinyangWang27/people-context/pull/193) · [`django-admin-mcp`](https://github.com/7tg/django-admin-mcp/pull/127) · [`lsp-mcp-server`](https://github.com/ProfessioneIT/lsp-mcp-server/pull/15) · [`EDA_MCP`](https://github.com/SiliCAD/EDA_MCP/pull/68) · [`ctxvault`](https://github.com/Filippo-Venturini/ctxvault/pull/37) (2 fixes: [#37](https://github.com/Filippo-Venturini/ctxvault/pull/37), [#38](https://github.com/Filippo-Venturini/ctxvault/pull/38)) · [`serpapi-mcp`](https://github.com/serpapi/serpapi-mcp/pull/75) (SerpApi) · [`cubeloop`](https://github.com/cubeplexai/cubeloop/pull/240) · [`tintins-chess-analysis`](https://github.com/Chess-analysis-mcp/tintins-chess-analysis/pull/29) · [`mlb-mcp`](https://github.com/etweisberg/mlb-mcp/pull/9) · [`jmeter-mcp-server`](https://github.com/QAInsights/jmeter-mcp-server/pull/18) · [`dicom-mcp`](https://github.com/ChristianHinge/dicom-mcp/pull/27) · [`nuguard`](https://github.com/NuGuardAI/nuguard/pull/686) · [`finance-assistant-locales`](https://github.com/googlarz/finance-assistant-locales/pull/3) · [`mcp-server-python`](https://github.com/kestra-io/mcp-server-python/pull/28) (Kestra) · [`TCalc`](https://github.com/Sandesh13fr/TCalc/pull/204) · [`openinference`](https://github.com/Arize-ai/openinference/pull/4154) (1.3K★, Arize) · [`google-analytics-mcp`](https://github.com/surendranb/google-analytics-mcp/pull/47) (244★) · [`mcp-atlassian`](https://github.com/sooperset/mcp-atlassian/pull/1739) (6.2K★) · [`revit-mcp-server`](https://github.com/Demolinator/revit-mcp-server/pull/26) · [`geoserver-mcp`](https://github.com/mahdin75/geoserver-mcp/pull/10)

</details>

**Also:** [`codebase-memory-mcp`](https://github.com/DeusData/codebase-memory-mcp/issues/2118) (49.5K★) relabeled all 12 tools I flagged; [`excel-mcp-server`](https://github.com/haris-musa/excel-mcp-server/releases/tag/v1.0.0) (4.4K★) reimplemented both my fixes, credited.

## 🩺 Agentic AI · mcp-doctor: evals and guardrails for AI agents and MCP servers

AI agents reach outside tools through MCP servers. [`mcp-doctor`](https://github.com/vishalhabib99/mcp-doctor) checks whether an agent can really use a server, and blocks the release when a bug will break the agent, even if every grade is an A. **[Scan your server →](https://github.com/vishalhabib99/mcp-doctor/issues/new?template=scan-request.yml)**

- **Coverage:** finds [15,755 of 15,977 tools across 805 real servers](https://github.com/vishalhabib99/mcp-doctor/blob/main/docs/coverage.md), every miss published.
- **Census:** [3,923 servers and 147,646 tools scanned](https://dev.to/vishalhabib99/i-scanned-3923-mcp-servers-1-in-4-tools-leaves-the-model-guessing-1n99); 1 in 4 tools leaves the model guessing.
- **Agent that fixes upstream:** its first real PR [merged at AMD's intellikit](https://github.com/AMDResearch/intellikit/pull/202) in 41 minutes.
- **First outside CI user:** [`jupyter-mcp-server`](https://github.com/datalayer/jupyter-mcp-server/pull/488), after its maintainer asked for it.
- **Dogfooding:** [149 bugs found and fixed in mcp-doctor itself](https://github.com/vishalhabib99/mcp-doctor/blob/main/docs/BUILD_LOG.md) ([postmortem](https://github.com/vishalhabib99/mcp-doctor/blob/main/docs/postmortem-69-bugs.md)).

<img src="https://raw.githubusercontent.com/vishalhabib99/mcp-doctor/main/docs/demo.svg" alt="Animated mcp-doctor demo in four steps: a server grades an A but has a bug that will break an agent, the release verdict BLOCKs it, --fix fixes it and the verdict becomes SHIP, then guard catches a live call that reported success without writing the file" width="700">

<details><summary><b>What it does</b>: scan, guard, fuzz and verdict, fix-upstream, leaderboard</summary><br>

- 🔍 **Scan:** open an issue with your repo URL, get a report that leads with what will break an agent ([example](https://github.com/vishalhabib99/mcp-doctor/issues/9)); also a [GitHub Action](https://github.com/vishalhabib99/mcp-doctor#github-action) and a [Claude Code, Codex or Cursor plugin](https://github.com/vishalhabib99/mcp-doctor#plugin-for-claude-code-codex-and-cursor).
- 🛡️ **[`guard`](https://github.com/vishalhabib99/mcp-doctor#guard--catch-tool-calls-that-report-success-but-didnt-work):** one line adds a live check for likely prompt-injection leaks and "successes" that didn't happen; inside Claude Code's agent harness, it stopped an agent planting a `.git` hook and leaking a `.env` token.
- 🧪 **[`fuzz` and `verdict`](https://github.com/vishalhabib99/mcp-doctor#fuzz-and-verdict--launch-the-server-and-check-it):** launches a server, tests how it fails and returns SHIP, FIX-FIRST or BLOCK; a bug that will break an agent blocks, even when every grade is an A.
- 🤖 **[`fix-upstream`](https://github.com/vishalhabib99/mcp-doctor/blob/main/plugin/skills/fix-upstream/SKILL.md):** an agent that turns a finding into a tested PR I approve first; its first real PR [merged at AMD's intellikit](https://github.com/AMDResearch/intellikit/pull/202) in 41 minutes ([write-up](https://dev.to/vishalhabib99/before-i-let-an-agent-open-prs-on-strangers-repos-i-made-it-earn-it-27od)).
- 📊 **[Leaderboard](https://vishalhabib99.github.io/mcp-doctor/) and [census](https://github.com/vishalhabib99/mcp-doctor/tree/main/census/2026-10):** 24 public servers checked; 3,923 servers and 147,646 tools scanned ([write-up](https://dev.to/vishalhabib99/i-scanned-3923-mcp-servers-1-in-4-tools-leaves-the-model-guessing-1n99)).

</details>

## 🧱 More I've built

**The common thread:** AI output is worth shipping only when it can be checked against a source of truth: an IRS rule, a tool's schema, an API contract.

- 🏦 [`fin-assist`](https://github.com/vishalhabib99/fin-assist): catches wrong money figures in AI answers, against 102 sourced IRS, SSA and Medicare figures. **[Try it →](https://vishalhabib99.github.io/fin-assist/check/)**
- 🔗 [`agent-handoff-check`](https://github.com/vishalhabib99/agent-handoff-check): blocks agent handoffs the customer never authorized; 0 of 18 attacks got through. **[Try it →](https://vishalhabib99.github.io/agent-handoff-check/)**
- 🏷️ [`listing-claim-check`](https://github.com/vishalhabib99/listing-claim-check): checks AI-written listings; a [red team](https://github.com/vishalhabib99/listing-claim-check#results) broke it, published as-is. **[Try it →](https://vishalhabib99.github.io/listing-claim-check/)**
- 📋 [`agentic-product-playbook`](https://github.com/vishalhabib99/agentic-product-playbook): the AI PM playbook, strategy to sunset. **[Scorecard →](https://vishalhabib99.github.io/agentic-product-playbook/)** · **[Diagrams →](https://vishalhabib99.github.io/agentic-product-playbook/request-flow/)**
- 🧭 [`ai-pm-skills`](https://github.com/vishalhabib99/ai-pm-skills): Claude Code skills for AI PMs, each tested against gates set in advance.
- 📄 [`ai-pm-portfolio`](https://github.com/vishalhabib99/ai-pm-portfolio): PRDs, case studies ([T-Mobile](https://github.com/vishalhabib99/ai-pm-portfolio/blob/main/case-studies/2026-09-tmobile-enterprise-agentic-platform.md), [eBay](https://github.com/vishalhabib99/ai-pm-portfolio/blob/main/case-studies/2026-09-ebay-marketplace-platform.md)), [what I decided not to build](https://github.com/vishalhabib99/ai-pm-portfolio/blob/main/memos/2026-10-what-i-decided-not-to-build.md) and [what 129 maintainers told me](https://github.com/vishalhabib99/ai-pm-portfolio/blob/main/research/2026-10-what-maintainers-told-me.md).

<details><summary><b>🗺️ Where my work sits in the AI stack</b>: shipped at work vs. built in the open</summary><br>

| Layer | Shipped at work | Built in the open |
|---|---|---|
| **Apps & human-in-the-loop** | 🏦 Vanguard Digital Advisor experience · 🏢 T-Mobile agentic support platform | 🏦 [Contribution room calculator](https://vishalhabib99.github.io/fin-assist/room/) · 🏦 [Human review queue](https://github.com/vishalhabib99/fin-assist#human-review-queue-is-the-review-itself-working) · 🛒 [Listing checker demo](https://vishalhabib99.github.io/listing-claim-check/) |
| **Agents & orchestration** | 🏦 Agentic AI Digital Advisor (0→1) · 🏢 Autonomous enterprise agent platform | [`GuardedSession`](https://github.com/vishalhabib99/mcp-doctor#fuzz-and-verdict--launch-the-server-and-check-it): ACT, ESCALATE or BLOCK on each live tool call · 🏢 [`agent-handoff-check`](https://github.com/vishalhabib99/agent-handoff-check): authority can only narrow across handoffs |
| **Agent harness** (hooks, skills, approval loops) | 🏦 LLM orchestration and agent workflows behind the Digital Advisor | [`guard hook`](https://github.com/vishalhabib99/mcp-doctor#guard-for-coding-agents-claude-code-codex-and-cursor-hooks): checks every tool call a coding agent makes in Claude Code, Codex or Cursor (live-tested in Claude Code) · mcp-doctor [plugin](https://github.com/vishalhabib99/mcp-doctor#plugin-for-claude-code-codex-and-cursor) for the same three harnesses · [`fix-upstream`](https://github.com/vishalhabib99/mcp-doctor/blob/main/plugin/skills/fix-upstream/SKILL.md): an agent loop that stops for my approval before any PR · [`ai-pm-skills`](https://github.com/vishalhabib99/ai-pm-skills): Claude Code skills, each tested against preset gates |
| **Tools & APIs (MCP)** | 🛒 eBay API standardization across hundreds of teams | [`mcp-doctor`](https://github.com/vishalhabib99/mcp-doctor) and its [`fuzz`](https://github.com/vishalhabib99/mcp-doctor#fuzz-and-verdict--launch-the-server-and-check-it) · 🏦 `check_answer` and `contribution_room` MCP tools · 🛒 `check_listing` MCP tool |
| **Evals & quality** | 🏦 Model evals for correctness, groundedness, safety, latency · 🏢 IntentCX evaluation framework | 🏦 [Blind, pre-registered evals](https://github.com/vishalhabib99/fin-assist#results) · 🛒 [Blind pass, then broken by a red team](https://github.com/vishalhabib99/listing-claim-check#results) · 🏢 [RAG prototype on blind tickets](https://github.com/vishalhabib99/ai-pm-portfolio/tree/main/prototypes/ticket-triage-rag#tried-retry-retrieval-when-the-match-is-ambiguous): accuracy fell from 60% to 38% · ⚛️ [Quantum circuit grader](https://github.com/vishalhabib99/circuit-claim-check): right on all 90 real answers, yet 4 red teams got 27 wrong circuits passed ([write-up](https://dev.to/vishalhabib99/my-grader-got-every-real-answer-right-four-red-teams-still-broke-it-632)) · [`/eval-plan`](https://github.com/vishalhabib99/ai-pm-skills) |
| **Guardrails, governance & risk** | 🏦 FINRA/SEC-compliant responsible AI design · 🏢 Governance aligned to NIST AI RMF | 🏦 [Model risk pack](https://github.com/vishalhabib99/fin-assist/blob/main/docs/model-risk/README.md) (SR 26-2 + NIST AI 600-1) · 🏦 [Prompt-injection red team](https://github.com/vishalhabib99/fin-assist#prompt-injection-can-a-draft-talk-the-checker-into-passing-it), before and after the fix · [`mcp-doctor verdict`](https://github.com/vishalhabib99/mcp-doctor#fuzz-and-verdict--launch-the-server-and-check-it) release gate · [`guard`](https://github.com/vishalhabib99/mcp-doctor#guard-for-coding-agents-claude-code-hooks) for coding agents · 🏢 [Red-teamed handoff checks](https://github.com/vishalhabib99/agent-handoff-check#results) |
| **Cost & pricing** | 🏢 Accuracy, cost and latency tuned per interaction type | 🏢 [Which model, and how to price it](https://github.com/vishalhabib99/ai-pm-portfolio/blob/main/memos/2026-09-ai-feature-unit-economics.md) |
| **Product decisions** | 0→1 strategy, launch gates, adoption and containment metrics | [PRD: Agent Outcome Trust Score](https://github.com/vishalhabib99/ai-pm-portfolio/blob/main/prds/2026-09-agent-outcome-trust-score.md) · [`/build-or-not`](https://github.com/vishalhabib99/ai-pm-skills) · [Agent Readiness Scorecard](https://vishalhabib99.github.io/agentic-product-playbook/) · [What I decided not to build](https://github.com/vishalhabib99/ai-pm-portfolio/blob/main/memos/2026-10-what-i-decided-not-to-build.md) |

</details>

<details><summary><b>Full career</b>: Vanguard · T-Mobile · eBay · earlier roles</summary><br>

- 🏦 **Fintech: Vanguard.** Product strategy for **Digital Advisor** and **Personal Advisor** ($6B+ LOB, 4M+ MAU) at the world's second-largest asset manager (~$12T AUM).
  - Architecting the Agentic AI Digital Advisor from 0→1, now in limited client beta (7+ use cases; 85–96% verified task success, 98% financial-fact accuracy, zero unsafe actions).
  - Scope: LLM orchestration, agent workflows, model evals and FINRA/SEC-compliant responsible AI.
  - Also launched **T-Mobile Money** and, earlier, digital lending modernization at Axis Bank.
- 🏢 **SaaS & enterprise platforms: T-Mobile.** Product lead for T-Life, the flagship app ($3B+ LOB, 25M+ MAU); mentored 3 PMs and led a 40+ person org.
  - Launched one of the first autonomous enterprise Agentic AI platforms in US telecom: **75% adoption, 60% containment, 80% CSAT, 30% fewer support calls**.
  - Built the IntentCX AI governance and eval framework (NIST AI RMF), adopted by 3 more teams.
  - AI personalization: **+27% engagement, +15% conversion**.
- 🛒 **Marketplaces & E-commerce: eBay.** Drove **$300M+ in savings** and **+35% adoption** through platform modernization and API standardization across hundreds of teams; 40% faster deploys, 99.9% availability on seller APIs.
- 🩺 **Earlier, healthcare: Premera Blue Cross.** Billing and payment redesign that cut task completion time 25%.

</details>

<details><summary>Education & certifications</summary><br>

- **Stanford Graduate School of Business:** Executive Program, Harnessing AI for Breakthrough Innovation and Strategic Impact (2026)
- MBA, Business Strategy and Marketing, Indiana University of Pennsylvania · MS, Information Technology Management, Campbellsville University
- Certifications: PMP · SAFe POPM · AWS Solutions Architect Associate · CSPO · PMI-PBA · Google AI Essentials

</details>

<details><summary>What this portfolio doesn't cover</summary><br>

- **Semantic hallucination** in general needs a judge model; only `fin-assist` uses one, for IRS and FINRA fact checks.
- **Live agent red-teaming**: `guard` catches leaks live, but nothing here attacks an agent to find new holes.

</details>

## 📫 Reach me
Building in the open on agent reliability. **[Follow along on GitHub →](https://github.com/vishalhabib99)**

[Email](mailto:vishalhabib99@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vishal-habib/) · [Website](https://vishalhabib.netlify.app/) · [dev.to](https://dev.to/vishalhabib99) · [Book 1:1 time](https://topmate.io/vishal_habib21)

<div align="center">

# Gabriel Mahia
### Decision Infrastructure for East Africa

[![GitHub](https://img.shields.io/badge/GitHub-150_public_repos-181717?logo=github)](https://github.com/gabrielmahia)
[![PyPI](https://img.shields.io/badge/PyPI-33_MCP_servers-blue?logo=pypi)](https://pypi.org/user/gmahia/)
[![HuggingFace](https://img.shields.io/badge/🤗_HuggingFace-gmahia-orange)](https://huggingface.co/gmahia)
[![Dev.to](https://img.shields.io/badge/Dev.to-gabrielmahia-0A0A0A?logo=devdotto)](https://dev.to/gabrielmahia)
[![Glama](https://img.shields.io/badge/Glama-MCP_Listed-blue)](https://glama.ai/mcp/servers?query=author%3Agabrielmahia)

</div>

---

> *Systems analyst building open coordination tools for East Africa: 33 MCP servers, M-PESA payments a person confirms, Swahili AI evaluation. Virginia.*

> Writing, research and the rest of my work: [gabrielmahia.com](https://www.gabrielmahia.com)

---

## Start here
- **[mpesa-mcp](https://github.com/gabrielmahia/mpesa-mcp)**: M-PESA (Daraja) for AI agents, with a person confirming every payment through the client, per-payment and per-session limits, and an allowlist. Released and tested. No live payment has been made through it. Separately, its Python Daraja SDK, [daraja-v3](https://github.com/gabrielmahia/mpesa-python), has merged two bug-fix pull requests from an outside developer who reported finding the bugs while running it against the live Daraja API.
- **Live public data for agents**: twelve MCP servers with opt-in tools that answer from free authoritative sources (World Bank, IMF, the DHS health surveys (run by ICF with USAID funding), Copernicus GloFAS, Open-Meteo, EU JRC PVGIS, WFP), each naming its source and returning an error rather than a guess when a service is down. Released and tested.
- **Swahili speech-recognition evaluation**: nine recognisers on Kenyan Swahili, scored for words and for spoken numbers, with licences checked and negative results kept. Research.
- **[floodwatch-kenya](https://github.com/gabrielmahia/floodwatch-kenya)**: flood-risk dashboard for Kenya with live rainfall forecasts (Open-Meteo), county mapping, and NDMA alerts when NDMA's feed is up. Prototype.
- **[hela](https://github.com/gabrielmahia/hela)**: chama finance coordination: M-Pesa contribution tracking, rotating loans and member governance. Prototype.
- **[nairobi-stack](https://github.com/gabrielmahia/nairobi-stack)**: the catalogue of everything else, with each project's status.

## What the work covers
| Area | Examples | Maturity |
|---|---|---|
| Payments and financial infrastructure | mpesa-mcp, daraja-v3, remit-mcp | Released and tested |
| Data, analytics and decision support | kilimo, soko, kazi, faida, wapimaji servers | Released and tested (simulated data is labelled) |
| Civic and institutional technology | county, budget and accountability tools | Prototype |
| AI evaluation, language and research | Swahili ASR evaluation, voice-intent study | Research |
| Applied AI and model integration | MCP servers, agent context files | Released and tested |
| Systems architecture and automation | coordination bus, ingestion tools | Prototype |
| Open-source tools and libraries | CLIs and Python packages on PyPI | Released and tested |
| Experimental, educational and historical | earlier creative and learning projects | Preserved as they are |

Maturity labels mean: *released and tested* = published, with tests and passing CI; *prototype* = working code, not released and tested; *research* = studies and evaluations. Nothing here is described as production-validated, because no production deployment is documented yet.

---

## The Positioning

**When 300 Kimi agent swarms show up in Nairobi, the tool layer is already ready.**

Agent swarms are useful in proportion to the quality of their domain tools. The East Africa coordination stack of 30+ servers is the structured API layer that makes AI agents actually work for Kenya's institutional landscape — not web-searched guesses, structured tool calls.

---

## Protocol Implementations for East Africa

| Protocol | Repo | Status |
|----------|------|--------|
| MCP (Model Context Protocol) | [mpesa-mcp](https://github.com/gabrielmahia/mpesa-mcp) | 🟢 PyPI |
| A2A (Agent-to-Agent) | [kenya-a2a](https://github.com/gabrielmahia/kenya-a2a) | 🟢 Live |
| Google ADK | [kenya-adk](https://github.com/gabrielmahia/kenya-adk) | 🟢 Live |



---

## MCP Servers — Coordination Infrastructure

33 servers, each published on PyPI and listed in the MCP Registry. Treat them as **experimental reference implementations**: each README says which data is live, public or simulated. The health servers give general information only, not medical advice. The flagships are listed under *Start here* above.

<details>
<summary>Show all 33 servers</summary>


### Economic Layer (10)
| Server | Domain | PyPI |
|--------|--------|------|
| [mpesa-mcp](https://github.com/gabrielmahia/mpesa-mcp) | M-PESA mobile payments | ✅ |
| [mkopo-mcp](https://github.com/gabrielmahia/mkopo-mcp) | Credit scoring | ✅ |
| [bima-mcp](https://github.com/gabrielmahia/bima-mcp) | Insurance | ✅ |
| [soko-mcp](https://github.com/gabrielmahia/soko-mcp) | Commodity markets | ✅ |
| [sifa-mcp](https://github.com/gabrielmahia/sifa-mcp) | Reputation/trust | ✅ |
| [remit-mcp](https://github.com/gabrielmahia/remit-mcp) | Remittance corridors | ✅ |
| [kra-mcp](https://github.com/gabrielmahia/kra-mcp) | Tax compliance | ✅ |
| [faida-mcp](https://github.com/gabrielmahia/faida-mcp) | Capital markets | ✅ |
| [familia-mcp](https://github.com/gabrielmahia/familia-mcp) | Family law & inheritance | ✅ |
| [diaspora-mcp](https://github.com/gabrielmahia/diaspora-mcp) | Full diaspora lifecycle | ✅ |

### Physical Infrastructure (4)
| Server | Domain | PyPI |
|--------|--------|------|
| [wapimaji-mcp](https://github.com/gabrielmahia/wapimaji-mcp) | Drought & water | ✅ |
| [nishati-mcp](https://github.com/gabrielmahia/nishati-mcp) | Energy / KPLC | ✅ |
| [usafiri-mcp](https://github.com/gabrielmahia/usafiri-mcp) | Transport / NTSA | ✅ |
| [ardhi-mcp](https://github.com/gabrielmahia/ardhi-mcp) | Land administration | ✅ |

### Social Infrastructure (11)
| Server | Domain | PyPI |
|--------|--------|------|
| [afya-mcp](https://github.com/gabrielmahia/afya-mcp) | Health / SHA (SHIF) | ✅ |
| [afya-ya-akili-mcp](https://github.com/gabrielmahia/afya-ya-akili-mcp) | Mental-health services and rights information | ✅ |
| [kenya-health-mcp](https://github.com/gabrielmahia/kenya-health-mcp) | Health facilities and rights (EN/SW) | ✅ |
| [swahili-health-mcp](https://github.com/gabrielmahia/swahili-health-mcp) | Health indicators via DHIS2 | ✅ |
| [elimu-mcp](https://github.com/gabrielmahia/elimu-mcp) | Education / HELB | ✅ |
| [kazi-mcp](https://github.com/gabrielmahia/kazi-mcp) | Labor market | ✅ |
| [haki-ya-kazi-mcp](https://github.com/gabrielmahia/haki-ya-kazi-mcp) | Labour rights | ✅ |
| [kilimo-mcp](https://github.com/gabrielmahia/kilimo-mcp) | Precision agriculture | ✅ |
| [jumuia-mcp](https://github.com/gabrielmahia/jumuia-mcp) | SACCOs & chamas | ✅ |
| [church-mcp](https://github.com/gabrielmahia/church-mcp) | Community/religious institutions | ✅ |
| [tafsiri-mcp](https://github.com/gabrielmahia/tafsiri-mcp) | Translation (Swahili, Kikuyu, Luo) | ✅ |

### Civic / Governance Layer (6)
| Server | Domain | PyPI |
|--------|--------|------|
| [nyumba-mcp](https://github.com/gabrielmahia/nyumba-mcp) | Housing | ✅ |
| [habari-mcp](https://github.com/gabrielmahia/habari-mcp) | Civic info / Gazette | ✅ |
| [mazingira-mcp](https://github.com/gabrielmahia/mazingira-mcp) | Environment / NEMA | ✅ |
| [county-mcp](https://github.com/gabrielmahia/county-mcp) | Kenya 47 counties | ✅ |
| [historia-mcp](https://github.com/gabrielmahia/historia-mcp) | Historical archives | ✅ |
| [fomu-mcp](https://github.com/gabrielmahia/fomu-mcp) | Government forms | ✅ |

### Foundation Layer (2 servers + SDK)
| Server | Domain | PyPI |
|--------|--------|------|
| [decision-intelligence-mcp](https://github.com/gabrielmahia/decision-intelligence-mcp) | Decision support | ✅ |
| [civic-agent-kit](https://github.com/gabrielmahia/civic-agent-kit) | Unified civic SDK (library, not a server) | ✅ |
| [offline-mcp](https://github.com/gabrielmahia/offline-mcp) | Local AI inference (Ollama) | ✅ |

</details>

---

## Applications (Streamlit)

[easystocktrader](https://easystocktrader.streamlit.app) · [DarajaAI](https://github.com/gabrielmahia/daraja-ai) · [ShuleAI](https://github.com/gabrielmahia/shule-ai) · [KaziAI](https://github.com/gabrielmahia/kazi-ai) · [OpenResilience Kenya](https://github.com/gabrielmahia/openresilience)

---

## Across Every Developer Platform

Same person, two handles: `gabrielmahia` on GitHub and Dev.to, `gmahia` on Hugging Face, PyPI and Kaggle.

🐙 [GitHub](https://github.com/gabrielmahia) — @gabrielmahia · source for every tool  
🤗 [Hugging Face](https://huggingface.co/gmahia) — @gmahia · datasets and the Kipimo leaderboard  
📦 [PyPI](https://pypi.org/user/gmahia/) — gmahia · `pip install mpesa-mcp`  
📊 [Kaggle](https://www.kaggle.com/gmahia) — @gmahia · Swahili agent-task benchmark  
📝 [Dev.to](https://dev.to/gabrielmahia) — @gabrielmahia · build notes and write-ups  
⚡ [Glama](https://glama.ai/mcp/servers?query=author%3Agabrielmahia) — 30+ servers · MCP directory listings  
🧭 [MCP Registry](https://registry.modelcontextprotocol.io/?search=io.github.gabrielmahia) — 30+ servers · official MCP server registry  

---

## Foundation

**ML Credentials (2020)**  
Stanford ML Specialization · DeepLearning.AI (Andrew Ng)  
[Verify ↗](https://coursera.org/verify/specialization/Q8DEN62H7M4Z)

**Diaspora**  
Virginia · Building for 47M+ Swahili speakers

---

<div align="center">
  <a href="https://gabrielmahia.github.io">gabrielmahia.github.io</a> · 
  <a href="https://gabrielmahia.github.io/nairobi-stack">The Nairobi Stack</a>
</div>



## Philosophy

> *"Diagnose structural absences, not competitive gaps."*

M-Pesa wasn't missing from the AI agent ecosystem because engineers hadn't tried.
It was missing because the engineer who understood it from the inside wasn't building there yet.

The MCP servers in this portfolio were built at the intersection of three things:
what the East African institutional layer needs, what AI coordination infrastructure makes possible,
and what I uniquely know how to build.

That intersection is where I work.

Five principles that drive everything here:

- **Build rails, not trains.** TCP/IP, railroads, M-Pesa — infrastructure creates ecosystems.
  Each MCP server is a rail. Others build the trains.

- **Diagnose what's missing.** Not "how do I compete?" but "what doesn't exist yet?"

- **Stewardship, not ownership.** Data sovereignty: communities should steward their own data.
  That's why `offline-mcp` runs on a Raspberry Pi with no API key.

- **Compounding beats intensity.** The servers were built incrementally. Each one compounds the next.

- **Timing is strategy.** The AI infrastructure window is open now.
  The Nairobi AI hub moment is real. Build now or build later — but the leverage differs.

> *"Become who you are, build what is missing, steward what you've been given,
> and leave more order than chaos behind."*

---
## Why Data Sovereignty Matters

Across the Global South, citizens' health records, land titles, and civic data are increasingly extracted by foreign systems as conditions for receiving aid, services, or connectivity.

This portfolio builds the alternative: **AI-powered institutional infrastructure that runs locally, processes data in-country, and gives communities control of their own information.**

The [offline-mcp](https://github.com/gabrielmahia/offline-mcp) server is the sovereignty floor — Ollama-backed inference that runs on a Raspberry Pi with no API key and no data leaving the device.

The [sii-stack](https://github.com/gabrielmahia/sii-stack) is the production architecture — n8n + LiteLLM with tri-polar routing (Western / Eastern / Sovereign) so no single government or corporation controls the intelligence layer.

Every MCP server in this stack was built so that a Kenyan community health worker, land administrator, or small business owner can get AI assistance without their data becoming someone else's training set.

---

## IP & Collaboration

Licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/). This is source-available, not open source: you may share it unchanged, with attribution, for non-commercial purposes. Modified versions may not be distributed under this licence. Commercial use, modification, redistribution and partnerships need written permission: contact@aikungfu.dev. Third-party material keeps its own licence.

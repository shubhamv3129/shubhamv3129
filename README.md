<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Shubham Vishwakarma — Generative AI Architect &amp; Multi-Agent Systems Engineer" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="#flagship-systems"><img src="https://img.shields.io/badge/Flagship_Systems-4_Featured-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Flagship Systems" /></a>
  <a href="#systems-architecture-map"><img src="https://img.shields.io/badge/Architecture_Map-5_Domains-34A853?style=for-the-badge&logo=mermaid&logoColor=white" alt="Architecture Map" /></a>
  <a href="#full-engineering-catalog"><img src="https://img.shields.io/badge/Open_Source_Catalog-16_Repos-111827?style=for-the-badge&logo=github&logoColor=white" alt="Catalog" /></a>
  <a href="https://github.com/shubhamv3129?tab=repositories"><img src="https://img.shields.io/badge/Explore_All_Repos-GitHub-6366F1?style=for-the-badge&logo=github&logoColor=white" alt="All Repositories" /></a>
  <!-- Uncomment and replace with your public links when ready:
  <a href="https://linkedin.com/in/YOUR-HANDLE"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/YOUR-HANDLE"><img src="https://img.shields.io/badge/X-Follow-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:you@example.com"><img src="https://img.shields.io/badge/Email-Say_Hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  -->
</p>

---

### About & Engineering Focus

I architect and build **production-grade Generative AI applications, sub-second full-duplex voice agents, warehouse-native RAG pipelines, multi-agent orchestration systems, and Cloud FinOps / AppSec tooling** on Google Cloud.

* **Real-Time Voice & Speech:** Bidirectional PCM/WebSocket audio pipelines, `AudioWorklet` barge-in, instant voice cloning (Pipecat + Cloud TTS Chirp HD), and sovereign multilingual Indic voice agents.
* **Enterprise RAG & Agents:** Zero-framework cosine retrieval from first principles, serverless BigQuery `VECTOR_SEARCH`, and deterministic multi-agent workflows with Google ADK.
* **Cloud Infrastructure & Security:** Multi-cloud Spot capacity quant analytics (GCP vs. AWS vs. Azure) and autonomous vulnerability discovery & SARIF remediation benchmarks with CodeMender.
* **Engineering Philosophy:** First-principles architecture, strict schema/tool grounding to eliminate hallucinations, and clean end-to-end runnable repositories.

---

## Flagship Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/shubhamv3129/argus-gemini-live-debate-agent">argus-gemini-live-debate-agent</a></h3>
      <p><b>Full-Duplex Real-Time Voice Agent</b></p>
      <p>Sub-second interruptible voice debate &amp; clinical communication simulator powered by custom React <code>AudioWorklet</code> PCM streaming, FastAPI WebSockets, Gemini Live API, Google Search grounding, and rubric scoring.</p>
      <p>
        <img src="https://img.shields.io/badge/React_AudioWorklet-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/Gemini_Live_API-4285F4?style=flat-square&logo=google&logoColor=white" alt="Gemini Live" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/shubhamv3129/sarvam-shubham">sarvam-shubham</a></h3>
      <p><b>Sovereign Multilingual Voice Collections Agent</b></p>
      <p>Real-time Hindi, Marathi &amp; Hinglish NBFC collections voice agent using <b>Saaras v3 STT</b>, <b>Sarvam-105B</b> strict-JSON intent routing, pre-warmed <b>Bulbul v3 TTS</b>, barge-in controls, and live CRM escalation webhooks.</p>
      <p>
        <img src="https://img.shields.io/badge/Sarvam_AI-Saaras_%7C_105B_%7C_Bulbul-F97316?style=flat-square" alt="Sarvam AI" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/WebSockets-111827?style=flat-square" alt="WebSockets" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/shubhamv3129/gcp-spot-capacity-advisor">gcp-spot-capacity-advisor</a></h3>
      <p><b>Multi-Cloud Spot Capacity &amp; FinOps Quant Grid</b></p>
      <p>Interactive multi-region GCP Spot VM capacity scanner, per-zone binary search machine shape explorer, and live multi-cloud (<b>GCP vs. AWS vs. Azure</b>) Spot unit-economics advisor.</p>
      <p>
        <img src="https://img.shields.io/badge/Google_Cloud-Compute_Engine-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="GCP" />
        <img src="https://img.shields.io/badge/FinOps-Multi--Cloud-34A853?style=flat-square" alt="FinOps" />
        <img src="https://img.shields.io/badge/React_%2B_FastAPI-0F172A?style=flat-square" alt="React + FastAPI" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/shubhamv3129/contract-vault-codemender">contract-vault-codemender</a></h3>
      <p><b>Autonomous AppSec &amp; CodeMender Benchmark</b></p>
      <p>Multi-tenant Contract Vault microservice engineered as a benchmark for autonomous vulnerability discovery, PoC exploit verification, OASIS SARIF code scanning, and context-guided remediation with Google Cloud CodeMender.</p>
      <p>
        <img src="https://img.shields.io/badge/AppSec-CodeMender-EA4335?style=flat-square&logo=googlecloud&logoColor=white" alt="CodeMender" />
        <img src="https://img.shields.io/badge/OASIS_SARIF-2.1.0-10B981?style=flat-square" alt="SARIF" />
        <img src="https://img.shields.io/badge/Flask_%2B_Pytest-3776AB?style=flat-square&logo=python&logoColor=white" alt="Flask" />
      </p>
    </td>
  </tr>
</table>

<details>
  <summary><b>Preview: Real-Time Voice Cloning Architecture &amp; Live UI (<code>pipecat-chirp3-voice-cloning</code>)</b></summary>
  <br />
  <p align="center">
    <img src="https://raw.githubusercontent.com/shubhamv3129/pipecat-chirp3-voice-cloning/main/architecture.jpeg" alt="Pipecat Chirp 3 Architecture" width="48%" />
    &nbsp;
    <img src="https://raw.githubusercontent.com/shubhamv3129/pipecat-chirp3-voice-cloning/main/bot_UI.jpeg" alt="Pipecat Chirp 3 Bot UI" width="48%" />
  </p>
</details>

---

## Systems Architecture Map

```mermaid
flowchart TD
    Portfolio["Shubham's Generative AI & Cloud Engineering Portfolio"]

    Portfolio --> V["1. Multimodal Industry Verticals\n(Fintech, Retail & AgriTech)"]
    Portfolio --> R["2. Real-Time Voice & Speech\n(Gemini Live, Chirp HD & Sarvam AI)"]
    Portfolio --> E["3. Enterprise RAG & Vector Search\n(BigQuery & First-Principles Vertex AI)"]
    Portfolio --> A["4. Multi-Agent Orchestration\n(Google Agent Development Kit)"]
    Portfolio --> C["5. Cloud FinOps, AppSec & Containers\n(Spot Quant, CodeMender & Docker Labs)"]

    V --> V1["smb-loan-visual-underwriter"]
    V --> V2["omnichannel-retail-stylist"]
    V --> V3["agritech-crop-weather-copilot"]

    R --> R1["argus-gemini-live-debate-agent"]
    R --> R2["pipecat-chirp3-voice-cloning"]
    R --> R3["sarvam-shubham"]
    R --> R4["websocket-pcm-audio-streamer"]
    R --> R5["longform-multilingual-tts"]

    E --> E1["bigquery-vector-search-rag"]
    E --> E2["first-principles-vertex-rag"]

    A --> A1["sequential-newsroom-orchestrator"]
    A --> A2["financial-valuation-tool-agent"]

    C --> C1["gcp-spot-capacity-advisor"]
    C --> C2["contract-vault-codemender"]
    C --> C3["gsd"]
    C --> C4["getting-started"]
```

---

## Full Engineering Catalog

<details open>
  <summary><b>1. Real-Time Voice &amp; Speech Engineering (5 Repositories)</b></summary>
  <br />

| Repository | Pattern | Architecture Highlights | Stack |
| :--- | :--- | :--- | :--- |
| [**`argus-gemini-live-debate-agent`**](https://github.com/shubhamv3129/argus-gemini-live-debate-agent) | **Full-Duplex Voice Agent** | Sub-second interruptible voice debate & clinical communication simulator with React `AudioWorklet`, Search grounding, and rubric scoring. | React, TypeScript, FastAPI, Gemini Live API |
| [**`pipecat-chirp3-voice-cloning`**](https://github.com/shubhamv3129/pipecat-chirp3-voice-cloning) | **Instant Voice Cloning** | Captures a live enrollment phrase and converses back in the speaker's cloned voice via Pipecat & Cloud TTS Chirp Instant Custom Voice. | Python, Pipecat, FastAPI, React, Cloud TTS |
| [**`sarvam-shubham`**](https://github.com/shubhamv3129/sarvam-shubham) | **Sovereign Multilingual Voice** | Real-time Hindi, Marathi & Hinglish NBFC collections agent with Saaras v3 STT, Sarvam-105B strict JSON intent routing, cached Bulbul v3 TTS, and CRM webhooks. | Python, FastAPI, Sarvam AI, WebSockets |
| [**`websocket-pcm-audio-streamer`**](https://github.com/shubhamv3129/websocket-pcm-audio-streamer) | **Raw PCM Duplex Stream** | Hardware-level `asyncio` + `PyAudio` client streaming `16kHz` mic audio + OpenCV video frames and playing back `24kHz` PCM with VAD interruption handling. | Python, Asyncio, PyAudio, OpenCV, WebSockets |
| [**`longform-multilingual-tts`**](https://github.com/shubhamv3129/longform-multilingual-tts) | **Neural Audio Synthesis** | Unified engine for two-host podcast generation (`MultiSpeakerVoiceConfig`), Chirp HD voices, and async Cloud TTS Long Audio synthesis to GCS. | Python, Google GenAI SDK, Cloud TTS |

</details>

<details>
  <summary><b>2. Multimodal Industry Vertical Applications (3 Repositories)</b></summary>
  <br />

| Repository | Domain | Architecture Highlights | Stack |
| :--- | :--- | :--- | :--- |
| [**`smb-loan-visual-underwriter`**](https://github.com/shubhamv3129/smb-loan-visual-underwriter) | **Fintech / Credit Risk** | Evaluates physical storefront & workshop photos using Gemini Vision to estimate inventory value, collateral, and a `0–100` business health score. | Python, Streamlit, Gemini |
| [**`omnichannel-retail-stylist`**](https://github.com/shubhamv3129/omnichannel-retail-stylist) | **Retail / E-Commerce** | Combines Gemini visual reasoning with Imagen for wardrobe matching, virtual try-on generation, and localized catalog translation. | Python, Vertex AI, Imagen, Streamlit |
| [**`agritech-crop-weather-copilot`**](https://github.com/shubhamv3129/agritech-crop-weather-copilot) | **AgriTech / Sustainability** | Multimodal leaf pathology & soil diagnostics fused with live Google Maps Weather API telemetry and multilingual voice synthesis. | Python, Gemini, Google Maps API |

</details>

<details>
  <summary><b>3. Enterprise RAG &amp; Vector Search Pipelines (2 Repositories)</b></summary>
  <br />

| Repository | Vector Engine | Architecture Highlights | Stack |
| :--- | :--- | :--- | :--- |
| [**`bigquery-vector-search-rag`**](https://github.com/shubhamv3129/bigquery-vector-search-rag) | **BigQuery `VECTOR_SEARCH`** | Serverless PDF ingestion, sliding-window chunking, Vertex AI embedding indexing, and SQL-native `VECTOR_SEARCH` cosine retrieval inside BigQuery. | Python, BigQuery, Vertex AI, Gemini |
| [**`first-principles-vertex-rag`**](https://github.com/shubhamv3129/first-principles-vertex-rag) | **In-Memory NumPy Index** | Transparent, zero-framework RAG implementing document chunking, `768`-d vector indexing, exact NumPy cosine similarity, and grounded synthesis. | Python, NumPy, PyPDF, Vertex AI, Gemini |

</details>

<details>
  <summary><b>4. Google ADK Multi-Agent Orchestration (2 Repositories)</b></summary>
  <br />

| Repository | Orchestration Pattern | Architecture Highlights | Stack |
| :--- | :--- | :--- | :--- |
| [**`sequential-newsroom-orchestrator`**](https://github.com/shubhamv3129/sequential-newsroom-orchestrator) | **`SequentialAgent` Pipeline** | Chains Search-grounded Scout, Writer, and Editor agents across shared `InMemoryRunner` session state to produce fact-checked briefings. | Python, Google ADK, Gemini |
| [**`financial-valuation-tool-agent`**](https://github.com/shubhamv3129/financial-valuation-tool-agent) | **Deterministic Tool Calling** | Equips an ADK Agent with strongly-typed Python financial tools (CAGR, P/E implied valuation, sector multiples) to eliminate math hallucinations. | Python, Google ADK, Gemini |

</details>

<details>
  <summary><b>5. Cloud FinOps, AppSec &amp; Containerization Labs (4 Repositories)</b></summary>
  <br />

| Repository | Domain | Architecture Highlights | Stack |
| :--- | :--- | :--- | :--- |
| [**`gcp-spot-capacity-advisor`**](https://github.com/shubhamv3129/gcp-spot-capacity-advisor) | **Cloud FinOps / Compute** | Multi-region GCP Spot VM capacity scanner, per-zone binary search advisor, and live GCP vs. AWS vs. Azure Spot unit-economics dashboard. | React, FastAPI, Google Compute Engine |
| [**`contract-vault-codemender`**](https://github.com/shubhamv3129/contract-vault-codemender) | **Autonomous AppSec** | Multi-tenant benchmark microservice for automated vulnerability discovery, PoC exploit verification, SARIF reporting, and CodeMender remediation. | Python, Flask, Pytest, CodeMender, SARIF |
| [**`gsd`**](https://github.com/shubhamv3129/gsd) | **Container Labs** | Hands-on progression from single-container Node.js apps to multi-container Flask + Redis Compose stacks and Docker Swarm orchestration. | Docker, Docker Compose, Python, Node.js |
| [**`getting-started`**](https://github.com/shubhamv3129/getting-started) | **Container Reference** | Curated Docker reference & hands-on guide covering volumes, bind mounts, multi-container networking, layer caching, and multi-stage builds. | Docker, Docker Compose, MkDocs |

</details>

---

## Core Engineering Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,ts,js,react,fastapi,flask,gcp,docker,git,githubactions&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=python,ts,js,react,fastapi,flask,gcp,docker,git,githubactions&theme=light" />
    <img src="https://skillicons.dev/icons?i=python,ts,js,react,fastapi,flask,gcp,docker,git,githubactions&theme=dark" alt="Core Tech Stack" />
  </picture>
</p>

| Layer | Technologies |
| :--- | :--- |
| **AI & Multi-Agent** | Gemini, Gemini Live API, Vertex AI, Google ADK, Imagen, Sarvam AI, Pipecat |
| **Voice & Real-Time** | WebSockets, `AudioWorklet`, Raw PCM (`16kHz`/`24kHz`), Cloud TTS Chirp HD, VAD Barge-In |
| **Data & Cloud** | BigQuery `VECTOR_SEARCH`, Cloud Storage, Compute Engine, CodeMender, Docker & Compose |
| **Backend & Frontend** | Python (`asyncio`, FastAPI, Flask, NumPy), TypeScript, React, Streamlit |

---

## Activity & Contribution Pulse

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shubhamv3129/shubhamv3129/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/shubhamv3129/shubhamv3129/output/github-contribution-grid-snake.svg" />
    <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/shubhamv3129/shubhamv3129/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=shubhamv3129&theme=tokyonight&hide_border=true&background=0D1117" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=shubhamv3129&theme=default&hide_border=true" />
    <img src="https://streak-stats.demolab.com/?user=shubhamv3129&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub Streak" />
  </picture>
</p>

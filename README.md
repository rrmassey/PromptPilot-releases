# PromptPilot: Evidence-Based AI Citation Verification & Research Grounding

PromptPilot is a local-first desktop verification engine designed to cross-examine AI-generated citations and claims against verified scholarly registries. It bridges the gap between generative AI and empirical rigor through real-time bibliographic retrieval, client-side document extraction, and local LLM reasoning.

[![Privacy: Local-First](https://img.shields.io/badge/Privacy-Local--First-brightgreen.svg)]()
[![Platform: macOS | Windows](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-lightgrey.svg)]()

---

## 1. What is PromptPilot?

PromptPilot is a specialized desktop platform for researchers, students, and professionals who use Large Language Models (LLMs) and require independent verification of citations, quotes, and factual claims.

Rather than relying on static training data or unverified web summaries, PromptPilot extracts bibliographic anchors from user documents and cross-references them against public academic databases and verified search APIs. The result is a transparent, auditable breakdown showing whether a referenced paper, DOI, or claim exists in real-world scholarly literature.

---

## 2. Why PromptPilot?

The rapid adoption of generative AI in research and writing has introduced two major challenges:
1. **Citation Hallucinations:** LLMs frequently produce plausible-sounding but fabricated authors, paper titles, journal names, and non-existent DOIs.
2. **Data Confidentiality:** Transmitting sensitive manuscripts, proprietary drafts, or unfinished research to third-party cloud servers poses intellectual property and privacy risks.

PromptPilot addresses both challenges through a **local-first architecture**: your documents, chat sessions, and extracted text stay on your machine during local AI processing. Optional outbound network requests occur only for bibliographic/web verification queries, model/runtime downloads, and automatic update checks (blocked by **Disable Web**).

---

## 3. Core Capabilities

- **Scholarly Registry Grounding:** Cross-references citations against public academic registries (CrossRef batch resolver as primary, opt-in OpenAlex open academic graph as bounded secondary fallback, PubMed for explicit PMIDs, Unpaywall, and arXiv preprints) to verify paper existence, authors, publication years, and DOIs.
- **Real-Time Web Verification:** Grounds claims and general facts via privacy-preserving web search providers (Brave Search, Tavily, Exa Neural search, Parallel AI, Jina Reader, and Wikipedia).
- **Autonomous Deep Research (R1–R5 Pipeline):** Decomposes complex topics into orthogonal research vectors, retrieves multi-wave academic and web evidence, and synthesizes cited monographs audited by the local claim classifier.
- **Embedded Neural Claim Classifier:** Executes sentence checkability and claim classification on-device via a bundled DeBERTa-v3 zero-shot NLI model powered by Microsoft ONNX Runtime (`ort`).
- **Interactive Fix & Diff Review:** Provides side-by-side and inline diff review for grounded rewrites of flagged citations and claims, with single-click acceptance and multi-turn re-verification.
- **Batch Verification Scheduler:** Runs unattended evaluation queues on `.xlsx`, `.csv`, and `.json` matrices with configurable cooldowns, `.jsonl` crash recovery, and formula-sanitized CSV/JSON exports.
- **Local-First Processing:** Document text extraction and local LLM inferences execute entirely on your device via loopback interfaces (`127.0.0.1`).
- **Offline Privacy Kill Switch ("Disable Web"):** Immediately vetoes all external web search, academic registry lookups, and automatic startup update checks with a single toggle.
- **Flexible Local AI Engine Options:** Native support for built-in local inference (`llama-server` / GGUF), local Ollama, LM Studio, and MSTY.
- **Client-Side Document Parsing:** High-performance local text extraction for PDFs (via Apache-2.0 LiteParse bundled sidecar) and DOCX files (via mammoth and docx-preview).
- **Pre-Flight PII Redaction:** Automatically scrubs personal identifiable information (emails, phone numbers, SSNs, API keys) from search queries before external registry lookups.
- **Hardware-Backed Credential Security:** Search API keys (Brave, Tavily, Exa, local LLMs) and recovery escrow secrets are encrypted and stored in your native OS credential vault (macOS Keychain / Windows Credential Manager).
- **Exportable Audit Reports:** Generates structured verification logs and PDF reports complete with regulatory disclaimers and methodology audit trails.

---

## 4. Verification Methodology

PromptPilot follows a structured verification pipeline:

1. **Extraction & Parsing:** Client-side extractors parse the document text, separating prose, citations (APA, MLA, Chicago, IEEE), and inline markers, while the embedded DeBERTa-v3 NLI classifier isolates checkable factual claims.
2. **Bibliographic Grounding:** The engine searches scholarly registries for candidate DOI, title, and author matches using polite, rate-limited API pools (CrossRef primary, opt-in OpenAlex fallback, arXiv, Unpaywall).
3. **Adjudication & Cross-Examination:** The model evaluates the gathered evidence packet against the document claim using deterministic verification rules (primary statuses: **Verified**, **Unverified**, or **Ambiguous**, with **Contradicted** and **Source Limit** recorded as verification bases/findings).

---

## 5. Installation & Downloads

PromptPilot is distributed as a standalone desktop application for macOS and Windows.

- **Official Website:** [aipromptpilot.vercel.app](https://aipromptpilot.vercel.app)
- **Direct Downloads:**
  - **macOS:** Download the `.dmg` installer (Apple Silicon & Intel supported) from the website.
  - **Windows:** Download the `.exe` installer from the website (Tauri builds both `.exe` and `.msi`).

Simply download and run the installer for your platform to get started with the Free Community Tier.

### First Launch — Security Warnings

Because PromptPilot is not yet enrolled in the Apple Developer Program or signed with a commercial Windows certificate, your operating system may display a security warning the first time you launch the app:

- **macOS (Gatekeeper):**
  1. Open the `.dmg` file and drag PromptPilot to your **Applications** folder.
  2. Try to open it — macOS will show a Gatekeeper warning.
  3. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to PromptPilot, then confirm **Open**.
- **Windows (SmartScreen):**
  1. Download and run the `.exe` (or `.msi`) installer.
  2. If Windows SmartScreen displays *"Windows protected your PC"*, click **More info**, then click **Run anyway**.

---

## 6. Privacy & Data Governance

PromptPilot is engineered from the ground up with a local-first privacy architecture:
- **No Central Document Storage:** PromptPilot operates no servers that store your documents, prompts, or chat histories.
- **Zero In-App Telemetry on Desktop:** The desktop application contains no analytics SDKs, advertising trackers, or behavioral telemetry.
- **Local Encrypted State:** Citation evidence cache and chat histories are stored entirely in client-side IndexedDB, with optional PBKDF2-SHA256 + AES-256-GCM encryption for locked chat sessions. Zero cloud database dependency.
- **Data Portability & Erasure:** Full compliance with GDPR (Art. 17 & 20) and CCPA—export all data or purge local stores (cache, conversations, and saved keys) directly in Settings.
- **Outbound Network Controls:** When verification/web search is enabled, only short bibliographic anchors and PII-scrubbed queries are sent directly to configured registries/search APIs. Model/runtime downloads (Hugging Face, Microsoft NuGet fallback for ORT) and automatic update checks (`aipromptpilot.vercel.app/update.json` / GitHub Releases) use HTTPS and are blocked when **Disable Web** is active.
- **Opt-In Web Analytics:** Public website analytics are strictly opt-in and automatically respect browser Global Privacy Control (GPC) signals.

---

## 7. License & Legal Advisory

- **License:** Proprietary software governed by the [PromptPilot Desktop EULA](https://aipromptpilot.vercel.app/#legal) (Free Research App) with permissive open-source carve-outs for third-party libraries.
- **Advisory:** *PromptPilot uses artificial intelligence models. AI models are probabilistic and can make mistakes or produce inaccurate outputs. PromptPilot is an academic research assistance tool and verification aid—not a source of truth or a substitute for primary-source review. PromptPilot does not provide legal, financial, or medical advice.*

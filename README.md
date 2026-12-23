# Radek Brus

**Principal AI Architect & Senior Software Engineer** based in Locarno, Switzerland — focus: Agentic AI & Agentic AI Security.

Open to **Senior / Principal** roles in AI Architecture, Agentic AI & Agentic AI Security in Switzerland, Europe and Canada. *(Working language: English)*

14 years building production software and cloud platforms (**Johnson Controls**, **Danone**, **Codit**). Now focused on three things: multi-agent AI platforms on Microsoft Foundry and Azure, tests that show whether their protections hold, and **AI factories**, in which AI agents develop software and fixed checks decide what is released.

[sixi.ai](https://sixi.ai) ([FR](https://sixi.ai/fr/)) · [Technical write-ups](https://radeksixi.github.io) · [LinkedIn](https://www.linkedin.com/in/radekb/) · [contact@sixi.ai](mailto:contact@sixi.ai)

<p>
  <a href="https://sixi.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/github-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/github-strip-light.svg">
      <img alt="Open-source AI security tools and a lab project in build: sixi-scanner, laya-as-judge, AI Factory" src="assets/github-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

### Open-source side projects

- **[sixi-scanner](https://github.com/radeksixi/sixi-scanner)** (`v1.8.1`, Go · [PyPI](https://pypi.org/project/sixi-scanner/) / MCP) — Zero-dependency CLI & GitHub Action for wire-level AI agent red-teaming (multi-turn Crescendo, MCP/A2A tool policies, SARIF).
- **[laya-as-judge](https://github.com/radeksixi/laya-as-judge)** (`v1.3.0`, Python · [PyPI](https://pypi.org/project/laya-as-judge/) · TypeScript SDK) — Air-gapped zero-output-token Decision, Judge, gateway routing (`ModelRouter`/`ToolRouter`, Envoy gRPC & MCP proxy) and fail-closed `ActionGate` control plane for FastMCP & LangGraph ([HF demo](https://huggingface.co/spaces/rbai86/laya-as-judge-demo)).
- **[sixi-asi](https://github.com/radeksixi/sixi-asi)** (`v1.0.0`, C++20 / CUDA) — Zero-Python speculative-decoding server for hybrid MoE models on NVIDIA Jetson Thor & DGX Spark.
- **[agent-redteam-benchmark](https://github.com/radeksixi/agent-redteam-benchmark)** — Reproducible 7-tool red-teaming benchmark on a live Azure agent (plus [`A2ATarget`](https://github.com/microsoft/PyRIT/pull/2771) merged into Microsoft PyRIT).

### Lab projects & weekend hardware tinkering

- **[AI Factory](https://sixi.ai/en/factory/)** *(lab project in build, C# & F# on .NET 11)* — my own orchestrator on Microsoft Agent Framework in which AI agents develop `sixi-scanner`: Claude researches, Gemini builds, fixed tests and a benchmark decide, Claude reviews, and a step without AI signs the release. A model can stop a release, not force one. In build since December 2026, nothing released yet ([the design](https://radeksixi.github.io/ai-factory-design-nobody-presses-the-button/)).
- **[Sixi Protect](https://sixi.ai/en/protect/)** *(weekend lab project, Go)* — watches AI agents from the side: reads a copy of the traffic at the AI gateway, or the agent's OpenTelemetry traces, and records what each agent did. It decides nothing and blocks nothing; it writes a tamper-evident ledger of facts and a periodic report ([field test on a Microsoft Foundry agent](https://radeksixi.github.io/one-poisoned-document-31-conversations-foundry-agent/)).
- **[Sixi Assure](https://sixi-assure-1.web.app/)** *(lab project, free tool in the browser)* — architecture workbench for AI and agentic systems: draw or import an architecture (draw.io, Terraform, Mermaid, MCP / A2A, LangGraph) and deterministic rules check it for security and compliance gaps, with the most depth on Azure and agentic AI.
- **Off-grid LoRa & embedded** — **[sigillo](https://github.com/radeksixi/sigillo)** (`v1.1-rc`, 87-byte Ed25519 LoRa alerts), **[Faro](https://github.com/radeksixi/sixi-tdeck-plus)** (`v0.12.1`, LVGL 9 UI for T-Deck / T-Deck MAX), **[sixi-observer](https://github.com/radeksixi/sixi-observer)** & [upstream MeshCore PRs](https://github.com/meshcore-dev/MeshCore/pulls?q=is%3Apr+author%3Aradeksixi).

### Certifications & stack

- **Certified:** Microsoft Certified: Multi-Agent AI Solutions Expert (AI-500), Azure Solutions Architect Expert and Azure Security Engineer Associate · AWS Certified Security – Specialty.
- **Stack:** Go · Python · TypeScript · C++20/CUDA · C# & F# on .NET · Azure / Foundry · Microsoft Agent Framework · Google ADK · LangGraph · MCP / A2A · AWS · GCP · Kubernetes · ESP32-S3 / LoRa.

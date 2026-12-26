# Radek Brus

**Principal AI Architect & Senior Software Engineer** based in Locarno, Switzerland
14 years building production software and cloud platforms.
Now focused on:
1) Multi-agent AI solution on build with many different AI frameworks and tooling.
2) Agentic AI Security on Microsoft Foundry and Azure and other platforms.
3) **AI factories**, in which AI agents develop software products and fixed checks decide what is released.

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

### Lab projects & weekend hardware tinkering

- **[AI Factory](https://sixi.ai/en/factory/)** *(lab project in build, C# & F# on .NET 11)* — my own orchestrator on Microsoft Agent Framework in which AI agents develop `sixi-scanner`: Claude researches, Gemini builds, fixed tests and a benchmark decide, Claude reviews, and a step without AI signs the release. A model can stop a release, not force one. In build since December 2026, nothing released yet ([the design](https://radeksixi.github.io/ai-factory-design-nobody-presses-the-button/)).
- **[Sixi Assure](https://sixi-assure-1.web.app/)** *(lab project, free tool in the browser)* — architecture workbench for AI and agentic systems: draw or import an architecture (draw.io, Terraform, Mermaid, MCP / A2A, LangGraph) and deterministic rules check it for security and compliance gaps, with the most depth on Azure and agentic AI.

### Open-source side projects

- **[sixi-scanner](https://github.com/radeksixi/sixi-scanner)** (`v1.9.1`, Go · [PyPI](https://pypi.org/project/sixi-scanner/) / MCP) — Zero-dependency CLI & GitHub Action for wire-level AI agent red-teaming (multi-turn Crescendo, MCP/A2A tool policies, `files` audit, SARIF; [Round 3 benchmark](https://radeksixi.github.io/three-red-team-tools-three-unseen-agents-round-3/)).
- **[laya-as-judge](https://github.com/radeksixi/laya-as-judge)** (`v1.3.0`, Python · [PyPI](https://pypi.org/project/laya-as-judge/) · TypeScript SDK) — Air-gapped zero-output-token Decision, Judge, gateway routing (`ModelRouter`/`ToolRouter`, Envoy gRPC & MCP proxy) and fail-closed `ActionGate` control plane for FastMCP & LangGraph ([HF demo](https://huggingface.co/spaces/rbai86/laya-as-judge-demo)).
- **[sixi-asi](https://github.com/radeksixi/sixi-asi)** (`v1.0.0`, C++20 / CUDA) — Zero-Python speculative-decoding server for hybrid MoE models on NVIDIA Jetson Thor & DGX Spark.

### Certifications & stack

- **Certified:** Microsoft Certified: Multi-Agent AI Solutions Expert (AI-500), Azure Solutions Architect Expert and Azure Security Engineer Associate · AWS Certified Security – Specialty.
- **Stack:** Python · C# & F# on .NET · Azure / Foundry · Microsoft Agent Framework · Google Gemini Platform & ADK · LangGraph · MCP / A2A · AWS · Kubernetes · C++ ESP32.

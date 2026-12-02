# Radek Brus

> *"The technological singularity has already begun."*

If that’s true, blind acceleration is a vulnerability, not a feature.

I’m **Sixi** — a career software engineer and **Security AI Architect** in Locarno, Switzerland ([Sixi Lab R&D](https://sixi.ai)) focused on **Security of AI Agents**, **runtime protection of Agentic AI systems**, and **red-teaming of AI systems** — **EU AI Act-aligned** by design for CTOs, CISOs, Heads and CFOs who need AI velocity without blind risk.

- **Design-Time Governance ([Sixi Assure](https://sixi.ai/en/assure/)):** Typed agent inventories, scoped identities, kill switches, deterministic clause-linked rules, and signed handover packs *(private R&D workbench — available by arrangement)*.
- **CI Red-Teaming & Neural Calibration ([sixi-scanner](https://github.com/radeksixi/sixi-scanner) + [laya-as-judge](https://github.com/radeksixi/laya-as-judge)):** Zero-dependency Go wire-level red-teaming (56 probes, adaptive Crescendo, MCP/A2A rug pulls & backend oracles) paired with air-gapped 0-output-token neural judging & `ActionGate` *(Apache-2.0 open source)*.
- **Sub-Millisecond Runtime Protection ([Sixi Protect](https://sixi.ai/en/protect/)):** 4-plane **Bounded-RSI** runtime firewall (`sixi-protectd v2.0.0`, `0.48 ms p50`) and 8 late-2026 swarm-defense modules (**M1–M8**) across LLM, SSE, MCP, A2A and L7 — closing the loop so every finding hardens production *(private R&D — available by arrangement)*.

**14 years** of production **software & cloud engineering** (**Johnson Controls**, **Danone**, **Codit**) — orchestrating multi-agent engineering across **Microsoft Foundry, Google ADK, LangGraph, DeepAgents, Claude Code & Gemini** under deterministic security gates. *Why Sixi?* *Sīxī* (mindful flow) × Ticino (postal zone 6) × **Sixth Intelligence**.
**Open to Senior/Principal roles in Security AI Architecture & Agentic AI** — Switzerland (remote/hybrid), EU & Canada (remote). `46.17° N Locarno · 45.50° N Montréal` · *« Précision suisse · Esprit francophone. »* *(Working language: English · `sixi.ai` in EN / FR / DE / IT)*

[sixi.ai](https://sixi.ai) · [Français](https://sixi.ai/fr/) · [Focus](https://sixi.ai/en/work/) · [Sixi Assure](https://sixi.ai/en/assure/) · [Sixi Protect](https://sixi.ai/en/protect/) · [Profile](https://sixi.ai/en/radek/) · [Writing & benchmarks](https://radeksixi.github.io) · [LinkedIn](https://www.linkedin.com/in/radekb/) · [contact@sixi.ai](mailto:contact@sixi.ai) · [X](https://x.com/radeksixi)

<a href="https://sixi.ai/en/protect/"><img src="assets/sixi-full-stack-overview-dark.png" alt="Sixi Lab R&amp;D Closed-Loop AI Agent Security Stack — 01 Attack &amp; Prove (sixi-scanner v1.5.0) → 02 Judge &amp; Calibrate (laya-as-judge, 0 output tokens) → 03 Defend &amp; Immunize (sixi-protectd v2.0.0): 185 → 0, 320 → 0, Turn 3 Crescendo, 20 / 20 benign (0.0% FPR), 0.48 ms p50" width="100%"></a>

---

## Closed-Loop Agentic Security Stack & Local AI Systems

Every open-source benchmark ships with scripts and raw artifacts on [radeksixi.github.io](https://radeksixi.github.io).

| System | Role & availability | Measured proof / status | Links |
|---|---|---|---|
| **[Sixi Assure](https://sixi.ai/en/assure/)**<br>*Design-Time Governance* | **Private R&D** *(by arrangement)* · Typed agent inventories, ownership, kill switches, deterministic EU AI Act-aligned rules & signed handover packs | Active R&D workbench — typed agent passports & clause-linked evidence | [Overview](https://sixi.ai/en/assure/) · [Focus](https://sixi.ai/en/work/) |
| **[sixi-scanner](https://github.com/radeksixi/sixi-scanner)**<br>*Go · `v1.5.0` · PyPI / MCP* | **Open source** · Zero-dep AI red-teamer (56 probes + `--pack safety`), Dual-Graph SurfaceMap, Scout→Planner→Crescendo, MCP Lethal Trifecta & `--export-laya` | **185 → 0** closed loop · **99.4% MCPTox prec** · **15/15 DVMCP** · **11-guardrail shootout** | [PyPI](https://pypi.org/project/sixi-scanner/) · [Shootout](https://radeksixi.github.io/enterprise-agent-guardrail-and-scanner-shootout-sixi-scanner-1-3/) |
| **[laya-as-judge](https://github.com/radeksixi/laya-as-judge)**<br>*Python · `v1.2.0` · PyPI* | **Open source** · Zero-output-token Decision, Judge, **6.7 ms** Drop-In (`/moderations`, `/rerank`, `/metrics`) & 4-way `ActionGate` + FastMCP / LangGraph | **95.0% RAIL F1** · **94.6%** tool guard (`392/392`) · **0.0% FPR** · **0.29 ms** CI guard | [PyPI](https://pypi.org/project/laya-as-judge/) · [HF Demo](https://huggingface.co/spaces/rbai86/laya-as-judge-demo) |
| **[Sixi Protect](https://sixi.ai/en/protect/)**<br>*`sixi-protectd v2.0.0` · Go* | **Private R&D** *(by arrangement)* · 4-plane Bounded-RSI runtime firewall & 8 swarm-defense modules (**M1–M8**) across LLM, SSE, MCP, A2A & L7 with 3-gate replay | **185 → 0** (`sixi-scanner`) · **320 → 0** (3-framework) · **Turn 3** Crescendo · **20/20** benign (`0.0% FPR`) · **491/500** L7 in `2.07 s` · **0.48 ms p50** | [Architecture & Proof](https://sixi.ai/en/protect/) |
| **[sixi-asi](https://github.com/radeksixi/sixi-asi)**<br>*C++20 / CUDA · `v1.0.0`* | **Open source** · Zero-Python speculative inference engine for hybrid MoE LLMs on Jetson Thor & DGX Spark | **55 tok/s** single-stream · **32 streams @ 180 tok/s** in 27 GB | [Write-up](https://radeksixi.github.io/sixi-asi-1-0-0-qwen3-8-on-one-jetson-thor/) · [Release](https://github.com/radeksixi/sixi-asi/releases/tag/v1.0.0) |

<details open>
<summary><strong>Sixi Protect (<code>sixi-protectd v2.0.0</code>) — 4-Plane Bounded-RSI &amp; M1–M8 Swarm Defense Overview</strong></summary>

<p></p>
<a href="https://sixi.ai/en/protect/"><img src="assets/sixi-protect-overview-dark.png" alt="Sixi Protect (sixi-protectd v2.0.0) architecture overview: 4-plane Bounded-RSI pipeline (Plane 0 Constitutional Auth → Plane 1 &lt;1 ms Wire → Plane 2 Matrix Trap &amp; 3D Sybil → Plane 3 3-Gate Replay &amp; &lt;1 ms Rollback), 8 late-2026 swarm defense modules M1–M8, and live Jetson AGX Thor gauntlet proof" width="100%"></a>

</details>

---

## Embedded & Off-Grid Field Systems

- **[Rifugio](https://sixi.ai/en/rifugio/)** — Autonomous solar MeshCore emergency communications in Switzerland ([live map](https://map.sixi.ai)).
- **[sigillo](https://github.com/radeksixi/sigillo)** (`v1.1-rc`) — 87-byte Ed25519-signed EU CAMF emergency alerts for LoRa ([write-up](https://radeksixi.github.io/sigillo-87-byte-signed-alerts-for-lora/)).
- **[sixi-tdeck-plus (Faro)](https://github.com/radeksixi/sixi-tdeck-plus)** (`v0.12.1`) — Open-source LVGL 9 UI for **T-Deck / T-Deck Plus / T-Deck MAX** + Ubuntu console ([write-up](https://radeksixi.github.io/faro-0-12-1-flash-safety-wifi-and-five-boards/)).
- **[sixi-observer](https://github.com/radeksixi/sixi-observer)** & **[GlassBoxEdge](https://github.com/radeksixi/GlassBoxEdge)** — LoRa / RTL-SDR telemetry bridge, [upstream MeshCore PRs](https://github.com/meshcore-dev/MeshCore/pulls?q=is%3Apr+author%3Aradeksixi), and air-gapped OT edge diagnostics.

---

## Credentials & Stack

- **Certified:** Microsoft Multi-Agent AI Solutions Expert (AI-500) · Azure Solutions Architect Expert · Azure Security Engineer · AWS Security Specialty.
- **Stack:** C++20 / C99 · CUDA · Go · Python · TypeScript · C#/.NET · Azure / Foundry · Google ADK · LangGraph · DeepAgents · Claude Code / Gemini · AWS · GCP · MCP · A2A · Kubernetes / Helm · Jetson Thor · ESP32-S3 / LoRa.

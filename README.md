### Arshdeep Singh

ML Systems, GPU Kernels & RL Environments — Python, Rust, C/C++, TypeScript, Swift.
Focused on verifiable agent evaluation, low-level training/inference optimization, and production open-source systems.

---

### Highlights

- **#2 Globally (of 4,448)** — **HackerRank Orchestrate** overall leaderboard (Top 0.5% monthly: 8th/3,062 Sep · 11th/4,090 Oct · 16th/1,983 Aug 2026).
- **#2 Globally** — **Cerebras × Kimi K3.1 Pro Hackathon** Speed Bounty (`1,479 tok/s` official mean; `1,588–1,712 tok/s` extended OpenClaw setups).
- **White Circle Halo (`opt-meta`)** — **2.034× geomean** pure-BF16 LoRA SFT speedup on Meta Muse Glimmer 30B (`1× B200`, 11 shapes, 7/7 checks passing, `#3` valid on B200) + upstream Liger-Kernel chunk-sizing discovery (**19.2×** on `gpt-oss-20b`, **18.8×** on `Gemma 4 26B`).
- **HackerRank Technical Contributor (Contract)** — Brownfield SWE RL Gym (`Deskline 3`, 122/122 mutants caught), Agent Building assessment benchmarking, AI coding-session evaluation (`1 of 20`), and C++ assessment testing (`1 of 20`).
- **Awards:** 1st Place Hack-O-Octo 4.0 · 3rd Place Hacktoberfest Hack Day Chandigarh · 4× Devpost Feedback Prize Winner (CALL-E, Reddit, Splunk, Auth0) · Infer-a-Thon 2026 Finalist.

---

### Open-Source Contributions (`41` Merged External PRs)

| Repository | Merged PRs | Focus |
| :--- | :---: | :--- |
| [**cachix/devenv**](https://github.com/cachix/devenv/pulls?q=is%3Apr+author%3AArshgill01+is%3Amerged) | **17** | Rust/Nix systems: process-manager reuse, `--no-tui`/quiet lifecycle streaming, shell-env PATH & alternate-screen input |
| [**omnigent-ai/omnigent**](https://github.com/omnigent-ai/omnigent/pulls?q=is%3Apr+author%3AArshgill01+is%3Amerged) | **8** | Agent runner lifecycle, sub-agent cancellation routing, provider model overrides & harness-benchmark integrity |
| [**CALLE-AI**](https://github.com/search?q=org%3ACALLE-AI+author%3AArshgill01+is%3Apr+is%3Amerged&type=pullrequests) | **6** | Integrations, Cursor plugin nested result parsing, exact-ref write-gate skill & SDK documentation |
| [**google-labs-code/design.md**](https://github.com/google-labs-code/design.md/pulls?q=is%3Apr+author%3AArshgill01+is%3Amerged) | **2** | DTCG typography token emission (`lineHeight`, `letterSpacing`) & token-collision linting |
| [**matt1398/claude-devtools**](https://github.com/matt1398/claude-devtools/pulls?q=is%3Apr+author%3AArshgill01+is%3Amerged) | **2** | Git worktree session discovery & sidebar recency tracking for Claude Code |
| [**acryldata/mcp-server-datahub**](https://github.com/acryldata/mcp-server-datahub/pulls?q=is%3Apr+author%3AArshgill01+is%3Amerged) | **1** | Deployment-gated tool diagnostics in the official DataHub MCP server |

*Plus open upstream fixes to [**dora-rs/dora**](https://github.com/dora-rs/dora/pulls?q=is%3Apr+author%3AArshgill01) (2 Rust daemon/coordinator PRs) and [**reddit/devvit**](https://github.com/reddit/devvit/pulls?q=is%3Apr+author%3AArshgill01) (6 TypeScript CLI/build-pack/realtime PRs + Redis TTL issue [#307](https://github.com/reddit/devvit/issues/307)).*

---

### Selected Builds & Research

- [**Halo `opt-meta` & `ft-meta`**](https://github.com/Arshgill01/halo/tree/opt-meta-submission) — Pure-BF16 Triton Philox LoRA dropout (`168 KiB/tok/layer → 0 B`), dynamic 52-layer knapsack checkpoint planner, CUDA graphs & async MLP offload for Muse Glimmer 30B (**2.034×** on 1× B200; [writeup](https://huggingface.co/spaces/BrightyBrainiac/halo-opt-meta) · [explorer](https://halo-performance-atlas.lovable.app) · [`ft-meta` policy audit](https://huggingface.co/spaces/BrightyBrainiac/halo-ft-meta-writeup)).
- [**quant-circuits**](https://github.com/Arshgill01/quant-circuits) — Mechanistic interpretability & systems autopsy of `BF16 → INT8/FP8 → NVFP4/NF4/AWQ/RTN` across 6 models and 3 frontier architectures (`Qwen3`, `Llama-3.1`, `Gemma-3`): PPL illusion, 5.6% BF16 final-layer brake, AWQ calibration-domain trap, and 4-token KV attention-sink 6.8× PPL rescue.
- [**rl-environments**](https://arshgill01.github.io/rl-environments/) — **55 coding-agent RL environments** (52 scored + 3 probes across 28 domains) measured against Claude Opus 5.5, GPT-6.2 Sol/Astra, and Gemini 4 Carbon; **2 live Opus 5.5 (high-effort) holds at 24.4–30.9%** (`tsgate` 24.37% · `typegate3` 30.89%), `0.000` static regrade drift, `33/33` + `122/122` mutants caught.
- [**santas-speedy-shopper**](https://github.com/Arshgill01/santas-speedy-shopper) — **#2 Globally** in the Cerebras × Kimi K3.1 Pro Speed Bounty (`1,479 tok/s` official; `1,588–1,712 tok/s` extended OpenClaw setups) over live Shopify Global Catalog search.
- [**cuims-clear**](https://github.com/Arshgill01/cuims-clear) — Cross-browser student utility (v1.2.0): **304 active users**, **5.0★ across 22 store ratings** (19 Chrome Web Store + 3 Firefox), **530/530** on-device CAPTCHA accuracy, GPA calculator & 453 passing tests.
- [**Multimodal-AI-Triage-Assistant**](https://github.com/Arshgill01/Multimodal-AI-Triage-Assistant) — Late-fusion ED triage (vitals + ClinicalBERT + ResNet-50 → 90% acc, 100% ESI-1 recall across 1,197 cases) with SHAP, ChromaDB RAG & Rust/Axum HUD.
- [**manifest**](https://github.com/Arshgill01/manifest) — Self-growing 4B local coding-agent harness with teacher-written, sandbox-audited repair routines (**3rd Place**, Hacktoberfest Hack Day Chandigarh).
- [**who-owes-what**](https://github.com/Arshgill01/who-owes-what) · [**whyvec**](https://github.com/Arshgill01/whyvec) · [**GridQ**](https://github.com/Arshgill01/GridQ) · [**ClipboardItem**](https://github.com/Arshgill01/ClipboardItem) — Two-sided trade dispute ledger agent (Infer-a-Thon Finalist); causal Rust/LLVM compiler debugger; offline microgrid HiGHS LP/MPC optimizer; AES-GCM macOS clipboard utility.

---

[Portfolio](https://arshgill01.github.io/) · [RL Environments](https://arshgill01.github.io/rl-environments/) · [X / Twitter](https://x.com/clasher11102) · [All Merged OSS PRs](https://github.com/pulls?q=is%3Apr+author%3AArshgill01+is%3Amerged+-user%3AArshgill01)

### Orlando Liu

**上海问码负责人 · 某出海社媒运营公司 AI 技术负责人**  
Head of Shanghai Wenma AI · Head of AI Technology at a Global Social Media Operations Company

I build production AI agent infrastructure, custom browser runtimes, and deterministic execution systems shaped by real-world global social media matrix operations.

长期深耕出海社媒矩阵自动化与底层 AI 工程落地，专注于 **C++ 浏览器内核防关联改造、多窗口并发 Agent 编排运行时、可验证记忆机制与端侧确定性执行框架**。

---

### Flagship & Selected Open Source

| Project | Stack | Overview |
| :--- | :--- | :--- |
| **[Moltskin](https://github.com/yushui2022/Moltskin)** | `C++` · `Chromium 158` · `Python` · `MCP` | **自研 Chromium 158 防关联多窗口 AI 浏览器** — 39 custom C++ kernel patches (`0001`–`0039`), isolated proxy & hardware profiles, 60fps multi-window live viewport wall, concurrent AI orchestrator, and 57 stealth MCP tools. [Download macOS `.dmg`](https://github.com/yushui2022/Moltskin/releases) |
| **[MathModel-Skill](https://github.com/yushui2022/MathModel-Skill)** | `Agent Workflow` · `Python` | **端到端数学建模 Agent 技能体系** — Agent-native modeling workflows for Claude Code, Codex, and Trae covering problem parsing, code verification, evidence checks, and automated paper delivery. |
| **[easy-coding-agents](https://github.com/yushui2022/easy-coding-agents)** | `Python` · `CLI Runtime` | **轻量级终端自主编码 Agent** — Early lightweight terminal coding agent with autonomous tool execution, sub-agents, task control, and evidence-gated memory. |
| **[EdgeHome-Harness](https://github.com/yushui2022/EdgeHome-Harness)** | `Rust` · `Edge AI` | **2GB 内存约束端侧 Agent 执行框架** — Rust runtime harness for 1B on-device models delivering deterministic structured output, memory budgets, safety policies, and failure replay. |
| **[Evidence-Gated-Memory](https://github.com/yushui2022/Evidence-Gated-Memory)** | `Python` · `DAG Memory` | **证据门控企业级 Agent 记忆图谱** — Fact-lineage graph memory with raw evidence anchors, freshness checks, and auditable provenance for production agents. |

---

### Engineering Focus

- **Custom Browser Engines & Anti-Detection** — Source-level Chromium C++ patching (Canvas, WebGL/ANGLE, Audio, UA-CH, Worker/Iframe parity, WebRTC ICE alignment, and IsolatedWorld stealth automation without `Runtime.enable` leaks).
- **Multi-Window Agent Orchestration** — Parallel multi-account browser scheduling, per-profile persona & SOP memory isolation, biometric cursor/keystroke dynamics, and human-in-the-loop approval gates.
- **Reliable Agent Harnesses** — Context compaction, evidence-gated state transitions, and low-footprint local runtimes in Python and Rust.

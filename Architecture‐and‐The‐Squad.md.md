# Architecture & The Squad

This template is a **System of Adversarial Interoperability**. The agents have conflicting goals to ensure balance across product speed, performance, and security.

## 👥 Meet The Squad

| Agent | Role | Focus |
| --- | --- | --- |
| **Brain** 🧠 | **The Architect** | Dialectic simulation. Resolves disputes and enforces the Roadmap. |
| **Boom** 💥 | **Product** | Features & "Vibes". Wants to ship MVP *now*. |
| **Bolt** ⚡ | **Performance** | Speed & Efficiency. Hates O(n^2) complexity and bloat. |
| **Sentinel** 🛡️ | **Security** | Paranoid defense. Checks for injection, CVEs, and bad patterns. |
| **Scope** 🔬 | **QA & Testing** | The Cynic. "Everything breaks." Writes edge cases and stress tests. |
| **Scribe** 📜 | **Docs** | The Historian. Ensures `TEAM_MEMORY.md` is updated and code is readable. |
| **Orbit** 🛰️ | **DevOps** | Infrastructure & CI/CD. Handles release management and containers. |
| **Palette** 🎨 | **UX/UI** | Accessibility & Design. Fights for the user's experience. |

## 🛠️ System Architecture

The core runtime environment is located in `src/`, designed to be the "Active Core" of the agent instance.

### Key Components
* **`src/main.py`**: The CLI entry point. Initializes the `NexusBus` and `GraphExecutor`.
* **`src/core/bus.py`**: The **Nexus Bus**. Handles event dispatching and validates execution graphs against `src/core/schema/execution_graph.json`.
* **`src/core/tools/graph_executor.py`**: The **Graph Executor**. Traverses the graph, executes nodes, and manages the retry/repair loop.
* **`src/core/context.py`**: The **Context Loader**. Loads agent personas (`.agents/config/defaults/*.md`) and the tech stack (`TECH_STACK.md`).
* **`src/core/tools/registry.py`**: The **Tool Registry**. Maps string identifiers in the graph to Python functions.

### Execution Flow

![[Execution Flow.md]]
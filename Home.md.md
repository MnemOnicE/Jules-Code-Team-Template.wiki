# Welcome to the Jules Code Team Template

**Stop coding alone.** This template scaffolds a complete "Coding Squad" architecture into your new project. It turns a standard LLM session into a simulated team of specialized agents who debate, critique, and verify your code before it ships.

## ⚡ Quick Start

**Note:** Do not clone this repo manually. Use the initialization script to wake up the agents and configure your project.

### 1. Initialize the Squad
Run the onboarding script to configure your team, set governance, and unpack the project structure.

```bash
python template_source/scripts/init_project.py
```

### 2. Answer the "Interview"
**Brain** will wake up and ask you:
* **Mission:** What are we building? (SaaS, Game, Library?)
* **Governance:** Democracy (Debate) or Dictatorship (Speed)?
* **Risk Tolerance:** High (Move fast) or Low (Security first)?

*The script will then unpack the agent system, configure the personas, and prepare your repository for work.*

## 💻 Direct Execution Usage

Once initialized, you can run the agent system directly from the command line:

```bash
python3 -m src.main --task "Optimize the database query"
```

Or process a specific file:

```bash
python3 -m src.main --file path/to/file.py
```
📚 Repository Context & Memory
This repository uses an automated ingestion system to maintain a snapshot of the codebase history. Agents check the ingests/ directory for the latest codebase digest file. Reading this file provides a comprehensive understanding of the project's state, structure, and content at that point in time.

The ingestion process is managed by template_source/scripts/smart_ingest.py, running every 5 commits or when forced via the --force flag.


**The-Solo-Developer-Codex.md**
```markdown
# The Solo Developer's Codex

The core challenge for today's solo developer is harnessing the incredible power of new AI tools without succumbing to the hidden risks they introduce. 

## The Vibe Coding Paradox: Speed vs. Stability

"Vibe coding" has emerged as a powerful new paradigm, transforming development into a dynamic dialogue. However, it is a double-edged sword.

* **The Promise of Flow:** It excels at fostering exploration, allowing a developer to quickly get "80% of the way" on a given task, rapidly scaffolding features and iterating on ideas.
* **The Hidden Risks:** It creates an "illusion of speed" that masks deep architectural flaws. An AI can introduce "accidental coupling that no linter can detect," leading to a fragile system where a single change breaks seemingly unrelated features. 

The path forward is to control AI agents through strategic plans and diligent supervision. Control the design and implementation, leverage expertise to guide the AI on scaffolding tasks, but retain full authority over critical business logic.

## Master Computational Thinking
Before effectively directing an artificial intelligence, you must master structured problem-solving.
* **Decomposition:** Break down a complex problem into smaller, manageable parts.
* **Pattern Recognition:** Identify similarities and trends within the decomposed parts to apply existing solutions.
* **Abstraction:** Focus only on important information while ignoring irrelevant detail to develop generic solutions.
* **Algorithms:** Develop a step-by-step solution to transform a plan into an executable prompt.

## The Art of the Prompt
Effective vibe coding is a process of giving precise, structured instructions to a powerful tool.
* **Chain-of-Thought (CoT) Prompting:** Break massive tasks into intermediate logical steps to prevent the model from jumping to flawed conclusions.
* **Force Explicit Reasoning:** Compel the AI to articulate its reasoning and considered alternatives before writing code to catch logical errors early.

Your most important skill in this era is **Metacognition**—the ability to strategically plan your interaction with the AI, monitor its non-deterministic output, and evaluate the final result against your goals.
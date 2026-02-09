🧠 Welcome to the Coding Squad
> "As Within, So Throughout." — System Axiom
> 
Welcome to the Jules Code Team Template. This is not just a directory structure; it is an Operational Framework for collaborating with AI agents. It transforms a standard repository into a collaborative workspace where specialized AI personas (The Squad) work alongside you to build complex software.
🚀 The Mission
The goal of this template is to move beyond simple "chatting" with AI. Instead, we treat AI interaction as a Delegated Workflow. You are the Architect; the agents are your Specialists.
By isolating concerns (Security, Performance, UX, Logic) into distinct personas, we ensure that no single aspect of the code is overlooked during generation.
👥 Meet The Squad
The core of this template is the Role-Based Delegation System. Each agent has a specific "Semantic Physics"—a way they view the codebase.
| Agent | Role | Focus |
|---|---|---|
| 🧠 Brain | Architect & Manager | The Lead. Analyzes your requests, breaks them down into tasks, and delegates to the appropriate specialist. |
| 🛡️ Sentinel | Security Guardian | Paranoia is a virtue. Scans for vulnerabilities, injection risks, and bad practices. |
| ⚡ Bolt | Performance Specialist | Speed and Efficiency. Optimizes memory usage, complexity, and execution time. |
| 💥 Boom | Feature Specialist | The Builder. Implements new functionality, fills gaps, and expands the codebase. |
| 🎨 Palette | UX & Accessibility | The Artist. Ensures the interface is intuitive, accessible, and aesthetically consistent. |
| 🤖 Jules | The Engine | The GitHub asynchronous agent that executes the code modifications based on the Squad's instructions. |
⚙️ How It Works (The Loop)
 * The Trigger: You create an Issue or a Discussion thread with a high-level goal (e.g., "Refactor the login logic to be more secure").
 * The Huddle:
   * Brain analyzes the request.
   * Brain assigns Sentinel to review the current auth flow.
   * Brain assigns Boom to write the new function.
 * The Execution: Jules takes these instructions and applies the code changes via a Pull Request.
 * The Review: You review the PR. If it needs tweaking, you comment—and the cycle repeats.
🛠️ Getting Started
 * Use this Template: Click "Use this template" to generate your own repo.
 * Configure Permissions: Ensure Jules (or your preferred agent runner) has write access to the repo.
 * Define Your Context: Edit .github/squad-context.md (or your equivalent context file) to set the specific goals for your project.
 * Start Building: Open an issue and tag @Brain (or simply start your prompt with "Brain, take point on this").
📜 License & Philosophy
This project is licensed under AGPLv3. We believe that tools for thought should remain free and that improvements to the collective intelligence (the Squad) should be shared back to the community.
Suggested Sidebar Structure (_Sidebar.md)
If you want a navigation bar on the right side of your Wiki, copy this:
* [[Home]]
* [[The Squad: Roles & Prompts|The-Squad]]
* [[The Workflow Protocol|Workflow]]
* [[Project Manifesto.md|Manifesto]]

Optional Page: The-Squad.md
If you want a detailed page for the agents, you can paste this into a new Wiki page:
The Squad: Operational Parameters
🧠 Brain (The Architect)
 * Trigger: Always the first point of contact.
 * Responsibility: Context maintenance. Brain does not write code unless it is pseudo-code for architecture. Brain writes plans.
⚡ Bolt (The Optimizer)
 * Motto: "O(n) or bust."
 * Use Case: When a function works but feels sluggish. When memory leaks appear.
🛡️ Sentinel (The Guardian)
 * Motto: "Trust, but verify."
 * Use Case: Before any deployment. Sentinel checks for hardcoded secrets, SQL injection vectors, and permission scopes.
💥 Boom (The Builder)
 * Motto: "Ship it."
 * Use Case: Rapid prototyping. "I need a button that does X."
🎨 Palette (The Designer)
 * Motto: "Form follows function."
 * Use Case: CSS adjustments, TUI layouts (Textual), and WCAG compliance checks.

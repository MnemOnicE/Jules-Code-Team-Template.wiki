```mermaid
graph TD
    User[User Input] --> Brain[🧠 Brain: Architect]
    Brain -->|Generate Graph| NexusBus[📡 Nexus Bus]
    NexusBus -->|Validate| Schema[📜 JSON Schema]
    NexusBus -->|Dispatch| Executor[🤖 Graph Executor]

    subgraph "Execution Loop"
        Executor -->|Traverse| Node[Graph Node]
        Node -->|Action| ToolRegistry[🛠️ Tool Registry]
        ToolRegistry -->|Invoke| Function[Python Function]
        Function -->|Result| Node
    end

    Node -->|Success| NextNode[Next Node]
    Node -->|Failure| Repair[Repair Loop]
    Repair -->|Retry| Node
# Architecture: Agents & MCP

An LLM alone is a brain in a vat. **Agents** and the **Model Context Protocol (MCP)** give that brain hands and eyes.

## 1. Tool Use (Function Calling)
The model is given a list of "Tools" (functions). Instead of answering, the model outputs a structured request (like JSON) to call a tool.

### The Agent Loop
```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent (LLM)
    participant T as Tool (API/DB)
    U->>A: "What is the weather in Tokyo?"
    A->>A: Decide: Use `get_weather` tool
    A->>T: call get_weather(city="Tokyo")
    T-->>A: "Sunny, 22C"
    A->>U: "The weather in Tokyo is currently sunny and 22°C."
```

## 2. Model Context Protocol (MCP)
**MCP** is a standard for how LLMs connect to data sources. Instead of writing a unique "connector" for every tool, MCP provides a universal plug.

### MCP Architecture
```mermaid
flowchart LR
    subgraph Client
        App[AI App/Host]
        MClient[MCP Client]
    end
    subgraph Server
        MServer[MCP Server]
        Data[(Files/DB/API)]
    end
    App --> MClient
    MClient <--> MServer
    MServer <--> Data
```

## 3. Agentic Reasoning
Advanced agents use patterns like **ReAct** (Reason + Act):
- **Thought**: "I need to find the user's order ID first."
- **Action**: `search_orders(user_id="123")`
- **Observation**: "Order #998 found."
- **Thought**: "Now I can check the shipping status for #998."

[Next: Advanced Topics](/Advanced-Topics)

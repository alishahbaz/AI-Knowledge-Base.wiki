# The Basics: The "LLM Brain"

Before building complex systems, you must understand how an LLM "thinks."

## 1. Tokens: The Atomic Unit
LLMs don't read words; they read **tokens**. A token can be a whole word, a part of a word, or even a single character.
- **Example**: The word "apple" might be one token, but "applepie" might be two tokens (`apple` + `pie`).

## 2. The Context Window
The **Context Window** is the "short-term memory" of the model. Everything you send in a prompt—including previous messages—occupies space in this window.
- If the conversation exceeds the window, the model "forgets" the earliest parts.

## 3. Autoregressive Prediction
LLMs are **autoregressive**, meaning they generate text one token at a time. Each new token is based on all the tokens that came before it.

### The Prediction Loop
```mermaid
sequenceDiagram
    participant U as User
    participant L as LLM
    U->>L: "The capital of France is"
    L->>L: Calculate probability for next token
    L-->>U: " Paris"
    U->>L: "The capital of France is Paris"
    L->>L: Calculate probability for next token
    L-->>U: "."
```

## 4. Temperature and Determinism
- **Temperature 0**: The model always picks the most likely token. (Best for facts/coding).
- **Temperature 1+**: The model takes risks with less likely tokens. (Best for creativity).

[Next: Core Concepts](/Core-Concepts)

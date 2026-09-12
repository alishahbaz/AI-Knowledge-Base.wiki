# Examples & Practical Implementation

## 1. Prompt Engineering: Before & After

**❌ Bad Prompt:**
"Summarize this document."

**✅ Production Prompt:**
"You are a professional research assistant. Summarize the provided document into three bullet points. Focus only on the financial metrics. If no metrics are found, state 'No metrics available.' Use the following format:
- Metric: [Value] ([Source Page])"

## 2. Example Tool Schema (JSON)
When defining a tool for an agent, use a clear schema:
```json
{
  "name": "get_customer_balance",
  "description": "Retrieves the current account balance for a specific customer ID.",
  "parameters": {
    "type": "object",
    "properties": {
      "customer_id": {
        "type": "string",
        "description": "The unique UUID of the customer"
      }
    },
    "required": ["customer_id"]
  }
}
```

## 3. RAG Query Sequence
**User:** "How do I reset my password?"
**System Logic:**
1. $\rightarrow$ Embed question "How do I reset my password?"
2. $\rightarrow$ Search Vector DB $\rightarrow$ Find chunk: *"Password resets are handled via the /settings page..."*
3. $\rightarrow$ Construct Prompt: *"Answer the question based on this: [Chunk]. Question: How do I reset my password?"*
4. $\rightarrow$ LLM Answer: *"You can reset your password on the /settings page."*

[Next: Troubleshooting](/Troubleshooting)

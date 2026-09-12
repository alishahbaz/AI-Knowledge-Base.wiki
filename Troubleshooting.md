# Troubleshooting & Common Issues

| Issue | Root Cause | Solution |
| :--- | :--- | :--- |
| **Hallucination** | Model is guessing to fill a gap. | Use RAG to provide facts; add "If you don't know, say so." |
| **Latency** | Prompt is too long or model is too large. | Use Prompt Caching; switch to a smaller model (e.g., GPT-4o $\rightarrow$ GPT-4o-mini). |
| **Looping** | Agent can't find the right tool. | Improve tool descriptions; add a "max-turns" limit. |
| **Wrong Format** | Model ignores JSON instructions. | Use **Few-Shot Prompting** (provide 2-3 examples of correct output). |

## Handling "The Lost in the Middle" Problem
LLMs often ignore information placed in the middle of a very long prompt.
**Solution:** Place the most critical instructions and the most relevant data at the very **top** and very **bottom** of the context.

[Next: Glossary](/Glossary)

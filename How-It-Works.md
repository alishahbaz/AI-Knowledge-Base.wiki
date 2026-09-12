# How It Works: RAG (Retrieval-Augmented Generation)

LLMs have a "knowledge cutoff" (they only know what they were trained on). **RAG** allows you to give the model a "book" to look at before it answers.

## The RAG Workflow
Instead of relying on memory, the system **retrieves** relevant documents and **augments** the prompt with them.

### The Technical Flow
```mermaid
flowchart TD
    User([User Question]) --> Query[Query Embedding]
    Query --> DB[(Vector Database)]
    DB --> Context[Retrieve Top K Chunks]
    Context --> Prompt[Combine: Prompt + Context + Question]
    Prompt --> LLM[LLM Generation]
    LLM --> Answer([Final Answer with Citations])
```

## Key Components
| Component | Role | Analogy |
| :--- | :--- | :--- |
| **Embeddings** | Converts text into a list of numbers (vectors). | A GPS coordinate for a meaning. |
| **Vector DB** | Stores these numbers for fast searching. | A library indexed by topic, not alphabet. |
| **Chunking** | Splitting large docs into smaller pieces. | Tearing a book into index cards. |

## Why use RAG over Fine-Tuning?
1. **Real-time data**: You can update a Vector DB in seconds; training takes weeks.
2. **Transparency**: RAG can provide citations (links to the source).
3. **Control**: You can easily delete a document from the DB to "forget" a fact.

[Next: Architecture](/Architecture)

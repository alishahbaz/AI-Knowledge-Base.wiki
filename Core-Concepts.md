# Core Concepts: Training & Tuning

How does a model go from predicting random text to following complex instructions?

## 1. Pre-training (The Library Phase)
The model is fed trillions of words from the internet. It learns the *structure* of language, grammar, and world facts. The result is a **Base Model**.
- **Capability**: Can complete a sentence, but cannot necessarily answer a question.

## 2. Supervised Fine-Tuning (SFT)
The model is given a smaller, high-quality dataset of `Instruction` $\rightarrow$ `Answer` pairs.
- **Goal**: Teaches the model *how* to be an assistant.

## 3. RLHF (The Polish Phase)
**Reinforcement Learning from Human Feedback (RLHF)** involves humans ranking multiple model responses.
- **Example**: "Response A is more helpful than Response B."
- **Goal**: Aligns the model with human values (helpfulness, honesty, and harmlessness).

## Training Pipeline Summary
```mermaid
flowchart LR
    A[Massive Web Data] --> B(Pre-training)
    B --> C[Base Model]
    C --> D(SFT/Instruction Tuning)
    D --> E(RLHF/Alignment)
    E --> F[Chat-Ready LLM]
```

[Next: How It Works - RAG](/How-It-Works)

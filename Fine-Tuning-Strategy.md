# Fine-Tuning Strategy: Choosing Your Approach

Before you start training, you must determine if fine-tuning is the right tool for your problem. Training changes the model's internal parameters, which alters its probability distribution over words.

## When to Fine-Tune?
Prompting and RAG are often enough. You should move to fine-tuning only when:
- **Domain Adaptation**: The model needs to learn a highly specialized vocabulary (e.g., medical or legal jargon).
- **Format Consistency**: The model must output a very specific, rigid format that prompting cannot guarantee.
- **Stability**: Prompting alone is too "flaky" or unstable for your production needs.
- **Efficiency**: You want to distill a complex prompt into the model's weights to save on tokens (and cost).

## Comparing Training Methods

Depending on your budget and compute power, you have four primary options:

| Method | Changes Parameters? | Cost | Typical Use Case |
| :--- | :--- | :--- | :--- |
| **Full Fine-Tuning** | Yes (All) | High | Deep task adaptation; huge datasets. |
| **PEFT (e.g., LoRA)** | Yes (Small subset) | Lower | Cost-effective, specialized adaptation. |
| **Soft Prompting** | Yes (Learned vectors) | Lower | Task guidance via learned "virtual tokens." |
| **Continual Pretraining** | Yes (All) | High | Learning a new domain without labeled data. |

## Decision Matrix: Which one for you?

```mermaid
flowchart TD
    Start[Need to adapt model?] --> Data{Have labeled data?}
    Data -->|No| CP[Continual Pretraining: Feed it raw domain text]
    Data -->|Yes| Budget{High Compute/Budget?}
    Budget -->|Yes| Full[Full Fine-Tuning: Update all weights]
    Budget -->|No| PEFT[PEFT / LoRA: Update small adapters]
    PEFT --> Soft[Soft Prompting: Optimize prompt vectors]
```

[Next: The Fine-Tuning Process](/Fine-Tuning-Process)

# PEFT and LoRA: The DIY Approach

For most developers, **Full Fine-Tuning** is impossible due to the cost of GPUs. **Parameter-Efficient Fine-Tuning (PEFT)** makes it possible to tune models on a single consumer GPU.

## What is LoRA?
**LoRA (Low-Rank Adaptation)** is the most popular PEFT method. 

Instead of updating all millions (or billions) of parameters in the base model, LoRA keeps the base model **frozen**. It adds two small "adapter" matrices to the model. Only these tiny matrices are trained.

### Why LoRA is a Game Changer:
- **Lower Compute**: You don't need a server farm; a single high-end GPU (like an A100 or RTX 4090) often suffices.
- **Modular**: You can save the "LoRA adapter" (a few megabytes) separately from the base model (gigabytes).
- **No Catastrophic Forgetting**: Because the base model is frozen, it is less likely to forget its general knowledge while learning your specific task.

## Implementation Comparison

| Feature | Full Fine-Tuning | LoRA (PEFT) |
| :--- | :--- | :--- |
| **Weights Updated** | All weights | Tiny adapter matrices |
| **VRAM Required** | Extremely High | Moderate |
| **Storage Size** | Full model size ($\approx$ GBs) | Adapter size ($\approx$ MBs) |
| **Training Speed** | Slow | Fast |

## Quick Start Guide for DIYers
If you want to try this today, look into these tools:
1. **Unsloth**: A library that makes LoRA training significantly faster and uses less memory.
2. **Axolotl**: A configuration-based trainer that supports most open-source models.
3. **Hugging Face PEFT**: The industry-standard library for implementing these methods.

[Back to Strategy](/Fine-Tuning-Strategy) | [Return Home](/Home)

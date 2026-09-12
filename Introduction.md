# Introduction to Modern AI

Artificial Intelligence (AI) has evolved from simple rule-based systems to **Generative AI**, capable of creating human-like text, code, and imagery. At the heart of this revolution are **Large Language Models (LLMs)**.

## What is an LLM?
A Large Language Model is a statistical engine trained on massive amounts of text data. Its primary goal is not "understanding" in the human sense, but **next-token prediction**.

## Why this Wiki?
Building a simple chatbot is easy, but building a *reliable AI system* is hard. This Wiki covers the bridge between a "cool demo" and "production software," focusing on:
- **Grounding**: Ensuring the AI tells the truth (RAG).
- **Agency**: Letting the AI perform actual tasks (Agents/MCP).
- **Security**: Protecting your system from malicious inputs.

## The Big Picture
```mermaid
flowchart TD
    A[Raw Data] --> B[Pre-training]
    B --> C[Base Model]
    C --> D[Fine-Tuning/Alignment]
    D --> E[Instruction Model]
    E --> F[System Integration: RAG/Agents/MCP]
    F --> G[End User Application]
```

[Next: Learn the Basics](Basics)
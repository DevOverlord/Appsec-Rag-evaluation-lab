# AppSec RAG Evaluation Lab

> **Author:** Dr. Devjyoti Raha
A reproducible evaluation environment for security-focused retrieval-augmented generation (RAG).

## Mission

Build RAG systems that answer from approved evidence, cite their sources, surface uncertainty, and fail safely when evidence is insufficient.

## Non-goals

This is not a generic chatbot and it is not an autonomous security-decision engine. It evaluates retrieval and grounded-answer quality; deterministic controls remain responsible for enforcement.

## Evaluation dimensions

- Retrieval recall and precision at k
- Citation completeness and correctness
- Groundedness / unsupported-claim rate
- Refusal quality when evidence is absent
- Latency, token usage, and cost
- Prompt-injection resilience in retrieved content

## Dataset policy

Only sanitized, synthetic, or explicitly redistributable material belongs here. No customer data, proprietary policy text, credentials, or vulnerability details from internal systems may be committed.

## Planned structure

```text
datasets/       versioned synthetic corpora and evaluation questions
pipelines/      ingestion, chunking, embedding, retrieval, generation
evaluations/    metrics, golden sets, adversarial tests
reports/        reproducible experiment summaries
docs/           architecture and runbooks
```

## First milestone

Create a small synthetic AppSec-policy corpus, a question set with expected citations, and a baseline retrieval pipeline. Every experiment will record corpus, embedding model, generator, prompt, and configuration versions.

## Status

Repository scaffold. The first committed implementation will be a minimal, fully reproducible baseline.

# Enhancing Multi-Step Reasoning in Large Language Models
### A Survey of Chain-of-Thought Variants and Emergent Capabilities

**Author:** Hemanth Reddy Gurappagaru — Software Developer at Amazon  
**Published:** March 2025  
**Contact:** hemgurap@amazon.com

---

## Abstract

Large Language Models (LLMs) have demonstrated remarkable performance across a wide range of NLP tasks, yet their ability to perform complex, multi-step reasoning remains a subject of active investigation. This paper surveys the landscape of reasoning techniques developed for LLMs, with a particular focus on **Chain-of-Thought (CoT) prompting** and its variants.

> **[Read the Full Paper (PDF)](./LLM_Reasoning_Research_Paper.pdf)**

---

## Key Topics Covered

| Area | Description |
|------|-------------|
| Chain-of-Thought Prompting | Few-shot & Zero-Shot CoT (Wei et al., Kojima et al.) |
| Self-Consistency | Ensemble majority-vote reasoning (Wang et al.) |
| Tree-of-Thoughts | Tree-structured search over reasoning states (Yao et al.) |
| Program-of-Thought | Code-based reasoning with external execution (Chen et al.) |
| Process Reward Models | Step-level RL supervision — o1/DeepSeek-R1 style training |
| Neuro-Symbolic Hybrids | Neural Theorem Provers, Logic-LM, SATNet |

---

## Benchmark Results

Performance comparison across representative benchmarks (synthesised from 50+ studies):

| Method | GSM8K (Arithmetic) | MATH (Competition) | StrategyQA (Commonsense) |
|--------|-------------------|-------------------|--------------------------|
| Standard Prompting | 17.9% | 5.2% | 65.4% |
| Zero-Shot CoT | 40.7% | 10.4% | 67.2% |
| Few-Shot CoT | 56.4% | 18.7% | 72.3% |
| Self-Consistency (CoT) | 74.4% | 33.9% | 80.1% |
| Tree-of-Thoughts | 79.3% | 42.1% | 82.0% |
| Program-of-Thought | 80.0% | 57.0% | — |
| **RL-Trained (o1-style)** | **92.4%** | **83.3%** | **88.5%** |

---

## Taxonomy of Reasoning Strategies

This paper proposes a unified four-dimensional taxonomy:

- **D1. Prompting Strategy** — Zero-shot, few-shot, automated prompt optimisation, instruction tuning
- **D2. Reasoning Structure** — Linear chains (CoT), parallel ensembles, tree-structured search, graph-based, code-based
- **D3. Feedback Source** — Pure generation, self-evaluation, external execution, process reward models, RLHF
- **D4. Task Domain** — Mathematical, commonsense, scientific, code synthesis, logical deduction, multi-hop QA

---

## Key Findings

1. Chain-of-Thought prompting **reliably and substantially improves** performance across reasoning benchmarks
2. **Self-Consistency and Tree-of-Thoughts** provide further gains via multi-path reasoning, at added compute cost
3. **Tool augmentation and program synthesis** effectively address arithmetic precision limitations
4. **Process-reward-model RL** represents the current state of the art for mathematical and scientific reasoning
5. Critical open challenges remain: hallucination, prompt sensitivity, and out-of-distribution generalisation

---

## Limitations Identified

- Hallucination and factual errors propagating through reasoning chains
- Sensitivity to prompt perturbation (20–40% accuracy swings from minor prompt changes)
- Limited systematic generalisation beyond training distribution
- Computational overhead of multi-path and RL-based methods
- Context window coherence degradation in long reasoning chains

---

## Future Research Directions

- Formal verification of reasoning chains (Lean, Coq integration)
- Memory-augmented architectures (RAG, Neural Turing Machines)
- Causal reasoning and explicit world models
- Multimodal reasoning (vision + language)
- Efficient reasoning via knowledge distillation from large RL-trained models

---

## References

This survey synthesises findings from 50+ representative studies including:
- Wei et al. (2022) — Chain-of-Thought Prompting
- Kojima et al. (2022) — Zero-Shot Reasoners
- Wang et al. (2022) — Self-Consistency
- Yao et al. (2023) — Tree of Thoughts
- Chen et al. (2022) — Program of Thought
- Lightman et al. (2023) — Process Reward Models
- DeepSeek-AI (2025) — DeepSeek-R1

---

## About the Author

**Hemanth Reddy Gurappagaru** is a Software Developer at Amazon with research interests in large language models, reasoning systems, and AI safety. This paper was written to survey the rapidly evolving landscape of LLM reasoning techniques and identify the most promising directions for future work.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/hemanth-reddy-gurappagaru)

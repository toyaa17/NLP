# Text-to-Triples Generation on WebNLG+ 2020

**Author:** Hoang Van Huy  
**Affiliation:** VNU University of Engineering and Technology (UET), Hanoi, Vietnam  
**Repository:** https://github.com/toyaa17/NLP

---

## Overview

This repository contains the source code, notebooks, and IEEE conference report for a comparative study of **Text-to-Triples generation** on the **WebNLG+ 2020** benchmark. We compare two modeling paradigms under realistic single-GPU compute constraints (Google Colab, NVIDIA T4 16 GB VRAM):

1. **Custom Transformer Baseline (from scratch):** An encoder-decoder Transformer initialized with random weights.
2. **Qwen2.5-1.5B-Instruct (LoRA Fine-Tuned):** A pre-trained 1.56B-parameter instruction-tuned LLM adapted via Parameter-Efficient Fine-Tuning (LoRA).

---

## Quantitative Results

| Model | Micro P | Micro R | Micro F1 | Macro F1 | Exact-set Acc | Unparseable Rate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Transformer Baseline (scratch) | — | — | 0.0363 | — | — | — |
| **Qwen2.5-1.5B-Instruct (LoRA)\*** | **0.2595** | **0.0314** | **0.0560** | **0.0262** | **0.0050** | **0.8168 (2,287/2,800)** |

*\*Evaluated on the first `n = 2,800 / 4,381` test samples (63.9% coverage) due to T4 GPU inference time constraints.*

- **Relative Improvement:** Qwen2.5-1.5B-Instruct (LoRA) outperforms the scratch-trained Transformer baseline by **+54.3%** relatively in Micro F1 (`0.0560` vs. `0.0363`).
- **Key Bottleneck:** The primary performance bottleneck is an **81.68% unparseable output rate** under strict regex parsing (`<S> subject <P> predicate <O> object` separated by `<SEP>`), which suppresses recall (`0.0314`) despite strong precision (`0.2595`).

---

## Training Summary (Qwen2.5-1.5B-Instruct LoRA)

- **Base Model:** `Qwen/Qwen2.5-1.5B-Instruct` (1.56B total parameters)
- **LoRA Config:** `r = 16`, `alpha = 32` (`18,464,768` trainable parameters / `1.1820%`)
- **Loss Objective:** Completion-only cross-entropy loss masking
- **Training Budget:** 1 epoch (`8,000` samples, `250` optimization steps)
- **Hardware & Time:** NVIDIA T4 GPU (16 GB VRAM), **17.57 minutes**

| Step | Training Loss | Validation Loss |
| :---: | :---: | :---: |
| 100 | 0.072078 | 0.071772 |
| 200 | 0.042981 | 0.060082 |
| 250 | 0.033484 | 0.059268 |

---

## Data Format

WebNLG+ 2020 instances are serialized into target strings using explicit delimiters:

```text
<S> subject <P> predicate <O> object

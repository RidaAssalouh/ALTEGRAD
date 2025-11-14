# ALTeGraD Labs

This repository contains three labs from the Advanced Learning for Text and Graph Data course, demonstrating different machine learning techniques with practical implementations in Python and PyTorch/Hugging Face.

## Lab 1: Sequence-to-Sequence Neural Machine Translation (NMT)
- Implements a seq2seq architecture for English-to-French translation.
- Uses non-stacked RNNs with GRU units.
- Implements global attention (Luong et al., 2015).
- Covers encoder-decoder architecture and attention mechanisms.

## Lab 2: Fine-Tuning Large Language Models (LLMs)
- Focuses on instruction fine-tuning of LLMs using Python and Hugging Face.
- Implements LoRA (Low-Rank Adaptation) and quantization (4-bit) to reduce GPU memory usage.
- Fine-tunes Qwen2-0.5B on a question-answer dataset.
- Compares model performance before and after instruction tuning.

## Lab 3: Improving LLMs with RLHF (DPO & GRPO)
- Demonstrates post-training techniques to align LLM behavior with human preferences.
- Implements Direct Preference Optimization (DPO) and Group Relative Policy Optimization (GRPO).
- Uses French RLHF datasets to fine-tune Qwen2.5-0.5B-Instruct.
- Includes memory-efficient training with LoRA and quantization.

Each lab contains a Jupyter notebook with step-by-step instructions, coding exercises, and theoretical explanations.

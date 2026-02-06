![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-NLP-blue?style=for-the-badge)
![GPT-2](https://img.shields.io/badge/GPT--2-Decoder--Only-orange?style=for-the-badge)

# 🤖 GPT-2 from Scratch for Machine Translation
### INF8460 — Natural Language Processing (Academic Project)

This repository contains the implementation and report for **TP3 of the INF8460 course** at **Polytechnique Montréal**.

The objective of this project was to **implement a GPT-2–style language model from scratch in PyTorch**, then **fine-tune it for English → French machine translation**, and evaluate it using both **reference-based** and **reference-free** metrics.

---

## 🎯 Project Objectives

- Implement a **decoder-only Transformer (GPT-2)** from first principles
- Understand **causal self-attention** and autoregressive generation
- Fine-tune the model for **machine translation**
- Compare **decoding strategies**
- Evaluate translations using:
  - **BLEU / SacreBLEU**
  - **COMET-QE (reference-free evaluation)**

---

## 📂 Dataset

- **10,000 English–French sentence pairs**
- Splits:
  - Train: 8,629
  - Validation: 1,079
  - Test: 1,079
- Average sentence length: ~12 tokens
- Task framed as **conditional language modeling**:
  - input: English sentence
  - output: French sentence generated autoregressively

---

## 🧠 Model Architecture (GPT-2)

The model is a **decoder-only Transformer**, faithfully reproducing GPT-2’s architecture:

### Core Components
- Token embeddings + positional embeddings
- Stack of **DecoderBlocks**, each containing:
  - **Causal Self-Attention**
  - **Feed-Forward Network (MLP)**
  - Residual connections
  - Pre-LayerNorm
- Final LayerNorm
- Output projection with **weight tying**

### Key Properties
- Autoregressive masking (no future token access)
- Multi-head attention
- GELU activation
- Dropout for regularization

The architecture was validated against Hugging Face GPT-2:
- **124.4M parameters**
- Matching dimensions, embeddings, and attention structure

---

## 🔧 Training & Fine-Tuning

- Framework: **PyTorch**
- Optimizer: **AdamW**
- Loss: **Cross-Entropy (autoregressive shift)**
- Device support:
  - CPU
  - CUDA GPU
  - Apple MPS (if available)

The model is fine-tuned on bilingual sentence pairs to learn translation as a **sequence continuation task**.

---

## 🔁 Decoding Strategies Implemented

Three decoding strategies were implemented and compared:

### Greedy Decoding
- Selects the most probable token at each step
- Fast but prone to repetitive outputs

### Beam Search
- Maintains multiple candidate sequences
- Improves global coherence
- Reduces diversity

### Top-k Sampling
- Samples among the k most probable tokens
- Controlled randomness
- Better fluency and diversity

---

## 📊 Evaluation Methods

### Reference-Based Evaluation
- BLEU-1 to BLEU-4 (NLTK)
- SacreBLEU (standardized corpus-level metric)
- Smoothing techniques to stabilize scores on short sentences

### Reference-Free Evaluation
- **COMET-QE / COMETkiwi**
- Predicts translation quality using:
  - source sentence
  - generated translation
- Useful when no gold reference is available (real-world scenarios)

---

## 🧪 Key Findings

- GPT-2 architecture can be faithfully reproduced from scratch
- Decoding strategy has a major impact on translation quality
- BLEU scores can be misleading on short sentences
- COMET-QE provides a complementary and more semantic evaluation
- Sampling-based decoding offers better fluency–diversity trade-offs

---

## 👥 Team & Contributions

**Team:**
- Aziz Hidri  
- Amaury Miquel  
- Bazoune Mahdi Fares  

**Work organization:**  
Each member independently implemented the assignment; results were consolidated into a shared final solution.

---

## 🎓 Academic Context & Integrity

- Course: **INF8460 – Traitement automatique de la langue naturelle**
- Semester: **Automne 2025**
- Institution: **Polytechnique Montréal**
- Use of generative AI tools was **strictly prohibited** for this assignment.

---

## ⚠️ Disclaimer

This project is for **educational and research purposes only**.  
It is **not intended for production or professional translation systems**.

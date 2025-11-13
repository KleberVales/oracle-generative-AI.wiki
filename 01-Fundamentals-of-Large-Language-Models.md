# 🧠 Introduction to Large Language Models (LLMs)

## Overview

This module introduces **Large Language Models (LLMs)** and their core concepts.  
It provides a **technical yet accessible** explanation of what LLMs are, how they work, and the main mechanisms behind them.

> **Instructor:** Ari  
> **Goal:** Provide a high-level yet technical understanding of LLMs for anyone, regardless of background.

---

## 📝 What Is a Language Model?

A **language model** is a **probabilistic model of text**.

That means it computes the **probability distribution** of possible next words in a sentence based on the words that came before.

### Example

> “I wrote to the zoo to send me a pet. They sent me a ___.”

A language model:
- Knows a **vocabulary** (a fixed set of words).  
- Assigns a **probability** to each word that could fill in the blank.  
- Generates probabilities **only for words inside its vocabulary**.

---

## 🔡 What Makes a Model “Large”?

LLMs (Large Language Models) are not fundamentally different from regular language models — they just have **more parameters**.

- The term **“large”** refers to the **number of parameters** (weights) in the model.  
- There is **no strict threshold** that defines when a model becomes “large.”  
- For example, models like **BERT** are sometimes referred to as LLMs, even though they are smaller compared to GPT-type models.

In practice, “large” typically refers to models capable of **complex text generation** and **understanding tasks**.

---

## ⚙️ What Can LLMs Do?

When given a sequence of words (a **prefix**), an LLM:
- Computes a **distribution over the next possible words**.
- Generates text **probabilistically** based on that distribution.

The key questions we explore are:

1. Can we **influence** this distribution?  
2. What **mechanisms** exist to control or change it?  
3. How do we **generate text** from these probabilities?

These are the guiding questions for this module.

---

## 🧩 Core Technical Areas

This learning module is organized around **three main technical areas** of LLMs:

### 1. **Architecture**
- How LLMs are **built** (internal structure).  
- What components they include (e.g., layers, embeddings, attention).  
- What these architectures imply about the model’s **capabilities and limitations**.

### 2. **Prompting and Training**
- **Prompting:** Modifying the input text to influence model output, **without changing** model parameters.  
- **Training:** Adjusting model parameters through **fine-tuning** or **additional learning** to alter behavior permanently.

### 3. **Decoding**
- The process of **generating text** from the model.  
- Uses the vocabulary and probability distribution to create **sentences, paragraphs, or documents**.  
- Techniques include greedy decoding, sampling, and beam search.

---

## 🚀 Extensions and Research Directions

After these three topics, the module explores **extensions** and **ongoing research** in both:
- **Academic research**, and  
- **Industrial applications**.

These extensions include:
- Improvements to architecture.  
- New fine-tuning methods.  
- Enhanced decoding and control strategies.

---

## 🧭 Summary

| Topic | Description |
|--------|--------------|
| **LLMs Definition** | Probabilistic models that predict text sequences. |
| **Vocabulary Distribution** | LLMs output a probability for each word in their known vocabulary. |
| **Size Meaning** | “Large” refers to the number of parameters, not a fixed threshold. |
| **Core Topics** | Architecture, Prompting & Training, Decoding. |
| **Goal of Module** | Understand how LLMs are built, how to influence them, and how they generate text. |

---

# LLM ARchitectures
# Prompting and Prompt Engineering
# Issues with Prompting
# Training 
# Decoding
# Hallucination
# LLM Applications
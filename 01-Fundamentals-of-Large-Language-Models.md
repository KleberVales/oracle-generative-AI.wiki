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

## Overview
In this lesson, we explore **two major architectures** for large language models (LLMs):
- **Encoders**
- **Decoders**

These architectures correspond to two core capabilities of language models:
- **Embedding** (Encoders)
- **Text Generation** (Decoders)

Both encoders and decoders are built upon a fundamental component called the **Transformer**, introduced in the landmark paper *"Attention Is All You Need"* (2017).

---

## 1. Transformer Architecture
All modern LLMs are based on the **Transformer** architecture.  
It revolutionized Natural Language Processing (NLP) by introducing the concept of **attention**, which allows models to focus on relevant parts of the input sequence.

> 🔹 Transformers are the backbone of encoders, decoders, and encoder-decoder models.

---

## 2. Model Size
- The **size** of a model refers to the number of **trainable parameters**.
- Model size increases **by orders of magnitude**, not linearly.
- **Decoder models** tend to be much larger than **encoders**.
- Large models generally perform better at **text generation**, while encoders are efficient and sufficient for embedding tasks.

---

## 3. Encoders

### Purpose
Encoders are designed to **embed text**, i.e., to convert a sequence of words into **vector representations** that capture the semantics (meaning) of the text.

### Example
In a BERT-style model:
- Input: `"They sent me a"`
- Output: A **vector representation** for each word, plus one for the **entire sentence**.

### Applications
Encoders are widely used for:
- **Text classification**
- **Regression**
- **Semantic search / Vector search**

#### Example: Semantic Search
1. Encode all documents in a corpus into embeddings.
2. Store them in an index.
3. Encode an input query.
4. Compare embeddings to find the most **similar documents**.

---

## 4. Decoders

### Purpose
Decoders are designed for **text generation**.  
They take a sequence of tokens and **predict the next token** based on the probability distribution of the vocabulary.

### Examples
- GPT-4  
- LLaMA  
- Cohere Command Model  

### How It Works
1. The model receives an input sequence.
2. It generates the **next token**.
3. The generated token is **appended** to the input sequence.
4. Steps 1–3 are **repeated** until the full output is generated.

> ⚙️ A decoder produces **one token at a time**, making text generation computationally expensive for large models.

### Capabilities
Decoders can:
- Generate fluent text
- Answer questions
- Engage in dialogue
- Perform reasoning and summarization

> Note: Decoders are not typically used for embeddings — that’s the job of encoders.

---

## 5. Encoder-Decoder Models

### Purpose
These models combine the strengths of both encoders and decoders.  
They are primarily used for **sequence-to-sequence tasks**, such as **machine translation**.

### How It Works
1. **Encoder:** Processes the input sequence (e.g., English text) and produces embeddings.  
2. **Decoder:** Generates the target sequence (e.g., translated text) **one token at a time** using the encoder’s embeddings.

#### Example
- Input: English tokens  
- Encoder → produces embeddings  
- Decoder → generates translated output token by token  
- Each new token is **fed back** into the decoder to produce the next one.

---

## 6. Model Type Comparison

| Task / Capability            | Encoder | Decoder | Encoder-Decoder |
|------------------------------|:--------:|:--------:|:----------------:|
| Text Embedding               | ✅ Yes   | ❌ No    | ✅ Yes (via Encoder) |
| Text Generation              | ❌ No    | ✅ Yes   | ✅ Yes |
| Classification / Regression  | ✅ Yes   | ❌ No    | ✅ Yes |
| Translation (Seq2Seq)        | ❌ No    | ✅ Yes (Limited) | ✅ Yes |
| Semantic Search              | ✅ Yes   | ❌ No    | ✅ Yes |

> ⚠️ These associations are **not absolute** — some architectures can be adapted for non-traditional tasks, but these are the typical pairings.

---

## 7. Key Takeaways
- **Encoders** → Best for **text embedding** and **semantic understanding**.  
- **Decoders** → Best for **text generation** and **creative tasks**.  
- **Encoder-Decoders** → Ideal for **sequence-to-sequence** applications (e.g., translation).  
- **Transformers** underpin all these architectures.  
- **Model size** greatly affects capability, especially for generation.

---

## Next Lesson
In the next lesson, we’ll explore how to **influence a model’s token distribution** through a technique called **prompting**.



# Prompting and Prompt Engineering
# Issues with Prompting
# Training 
# Decoding
# Hallucination
# LLM Applications
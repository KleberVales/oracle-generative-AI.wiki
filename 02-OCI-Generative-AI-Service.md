# Module Introduction

This module provides an introduction to the OCI Generative AI service. It will cover the service's core capabilities through the following key topics:

- Pre-trained Models: An overview of the foundational models available on the platform for tasks like text generation, summarization, and creating embeddings.

- Customization and Prompt Engineering: How to effectively use prompt engineering and customize Large Language Models (LLMs) by integrating them with your own custom data.

- Model Tuning and Deployment: A look at fine-tuning models, configuring inference settings, and using dedicated AI clusters for performance.

- Security: A review of the generative AI security architecture to ensure safe and secure usage.


# OCI Generative AI

## 1. 📘 Overview

**OCI Generative AI Service** is a **fully managed, serverless AI service** that provides access to a set of **customizable large language models (LLMs)** through a **single API**.  
It allows developers to easily build **generative AI applications** without managing infrastructure or complex model setups.

---

## 2. ⚙️ Key Characteristics

1. **Choice of Pre-Trained Foundational Models**
2. **Flexible Fine-Tuning**
3. **Dedicated AI Clusters**

Each feature contributes to flexibility, scalability, and security when deploying generative AI solutions.

---

## 3. 🔹 Pre-Trained Foundational Models

The service provides **two main types of models**:

### 🗣️ Chat Models
- Built for **conversation**, **instruction following**, and **context retention**.  
- Support **multi-turn chat** — they remember previous prompts and responses.

**Available Models:**
| Model | Provider | Max Tokens | Description |
|--------|-----------|-------------|--------------|
| **Command-R** | Cohere | 16K | Entry-level, cost-efficient model for general chat use. |
| **Command-R+** | Cohere | 128K | More powerful model, supports longer contexts and larger workloads. |
| **Llama 3-70B Instruct** | Meta | Varies | Advanced instruction-tuned model for complex prompts. |

**Instruction-Tuned Models:**  
These models are trained additionally through a process called **instruction tuning**, allowing them to better follow human instructions (e.g., *“Summarize this document”*, *“Write an email”*).

---

### 🔤 Embedding Models

**Definition:**  
Embeddings convert text into **numerical vector representations** that capture **semantic meaning**.

**Available Models:**
| Model | Description | Language Support |
|--------|--------------|------------------|
| **Embed English** | Optimized for English-language embeddings. | English |
| **Embed Multilingual** | Supports cross-language understanding. | 100+ languages |

**Use Cases:**
- **Semantic Search:** Search based on meaning, not just keywords.  
- **Information Retrieval:** Identify related text passages.  
- **Cross-Language Search:** For example, querying in Chinese to find relevant French documents.

**Comparison to Lexical Search:**  
- *Lexical Search* → Finds results based on **exact words**.  
- *Semantic Search* → Finds results based on **contextual meaning**.

---

## 4.🔹 Flexible Fine-Tuning

**Definition:**  
Fine-tuning is the process of **adapting a pre-trained model** to a **specific domain or dataset**, improving its accuracy and efficiency for specialized tasks.

**How It Works:**
1. Start with a **pre-trained foundational model**.  
2. Provide a **domain-specific dataset**.  
3. Generate a **customized model** fine-tuned for that use case.

**Benefits:**
- Improves model performance for **specific domains**.  
- Enhances **task-specific accuracy**.  
- Increases **efficiency** in inference and resource usage.

### ⚡ T-Few Fine-Tuning (Efficient Fine-Tuning)

OCI supports a fine-tuning method called **T-Few Fine-Tuning**, which:
- Adds **new layers** to the base model.  
- Updates **only a fraction** of model weights.  
- Reduces **training time** and **computational cost** compared to full (“vanilla”) fine-tuning.

**Use Cases for Fine-Tuning:**
- When a pre-trained model **does not perform well** on a domain-specific task.  
- When you want to **teach the model** new knowledge or terminology.

---

## 5.🔹 Dedicated AI Clusters

**Definition:**  
Dedicated AI Clusters are **GPU-based compute environments** used for **fine-tuning** and **inference workloads**.

**Key Features:**
- **Dedicated GPUs:** Each customer gets isolated GPU resources for their workloads.  
- **RDMA Cluster Networking:**  
  - Enables **ultra-low latency communication** between GPUs.  
  - Supports **large-scale distributed training and inference**.  
- **Security Isolation:**  
  - GPU clusters are **securely separated** between customers.  
  - Ensures **data privacy** and **workload protection**.

**Benefits:**
- High performance for intensive AI training and inference.  
- Scalable infrastructure without manual management.  
- Suitable for enterprises with strict security or performance requirements.

---

## 6.💡 How the Service Works

1. **Input:** You send text input or a prompt (e.g., questions, documents, product reviews).  
2. **Processing:** The model interprets and reasons over the text.  
3. **Output:** The service generates an intelligent response or result.

**Example Use Cases:**
- Conversational chatbots  
- Text summarization  
- Information retrieval  
- Semantic search and analysis

---

## 7. 🧩 Summary Table

| Feature | Description | Benefit |
|----------|--------------|----------|
| **Pre-Trained Models** | Chat and embedding models from Cohere and Meta | Ready-to-use, powerful base LLMs |
| **Fine-Tuning** | Customize models with domain-specific data | Improved accuracy and efficiency |
| **Dedicated AI Clusters** | GPU-based isolated environments | Secure and high-performance workloads |
| **Serverless Architecture** | No infrastructure management needed | Simplifies deployment and scaling |
| **Single API Access** | Access multiple models with minimal code changes | Flexibility and faster integration |

---

## 8. 🧠 Key Takeaways

- **OCI Generative AI Service** simplifies building generative AI applications.  
- Provides **pre-trained**, **fine-tuned**, and **customizable models** via a **serverless and secure infrastructure**.  
- Offers flexibility through **Cohere** and **Meta** model choices.  
- Supports both **semantic understanding (embeddings)** and **instruction following (chat models)**.  
- Fine-tuning and dedicated clusters enhance **domain adaptation**, **speed**, and **security**.

---

### 📚 Study Questions

1. What are the three main characteristics of the OCI Generative AI Service?  
2. How does OCI’s **single API** simplify model integration?  
3. What is the difference between **Command-R** and **Command-R+**?  
4. Explain **semantic search** and how it differs from **lexical search**.  
5. What are embeddings and why are they important?  
6. What is **T-Few fine-tuning**, and how does it differ from vanilla fine-tuning?  
7. What are the benefits of **dedicated AI clusters**?  
8. How does the OCI Generative AI Service ensure **data isolation and security**?  

---

✅ **End of Lesson — OCI Generative AI Service Summary**



# Chat Models
# Demo Chat Models
# Demo Generative AI Inference API
# Demo Config setup for Generative AI Inference API
# Embedding Models
# Prompt Engineering 
# Customize LLMs with your data
# Fine Tuning and Inference in OCI Generative AI
# Dedicated AI Cluster Sizing and Pricing 
# Fine-tuning configuration
# OCI Generative AI Security
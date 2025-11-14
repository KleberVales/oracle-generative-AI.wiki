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

### 9. 📚 Study Questions

* What are the three main characteristics of the OCI Generative AI Service?  
* How does OCI’s **single API** simplify model integration?  
* What is the difference between **Command-R** and **Command-R+**?  
* Explain **semantic search** and how it differs from **lexical search**.  
* What are embeddings and why are they important?  
* What is **T-Few fine-tuning**, and how does it differ from vanilla fine-tuning?  
* What are the benefits of **dedicated AI clusters**?  
* How does the OCI Generative AI Service ensure **data isolation and security**?  

---

✅ **End of Lesson — OCI Generative AI Service Summary**



# Chat Models

## 1. 📘 Overview
The **OCI Generative AI Service** offers **pre-trained chat models** that allow users to build conversational AI applications using a **fully managed**, **serverless** service.  
These models interpret **tokens** (not words or characters) and generate natural, context-aware responses.

---

## 2. 🔤 Tokens Explained

- **Tokens** are the smallest units LLMs understand.  
- A token can be:
  - A word (`apple`)
  - Part of a word (`friend` + `ship`)
  - A punctuation mark (`.` `,` `’`)

### Tokenization Example:
Sentence:  
> “Many words map to one token, but some don’t, indivisible.”

After tokenization → **15 tokens**, **10 words**

- Common words → 1 token each  
- Rare words → 2–3 tokens (e.g., “indivisible” → “indi” + “visible”)  
- Punctuation marks → also counted as tokens  

---

## 3. 🤖 Available Chat Models

### **Command-R-Plus**
- High-performance, instruction-following **conversational model**  
- **Prompt limit:** 128,000 tokens  
- **Response limit:** 4,000 tokens  
- **Best for:**  
  - Q&A  
  - Information retrieval  
  - Sentiment analysis  
  - General-purpose chat  
- **Note:** More powerful but **higher cost**

---

### **Command-R-16k**
- Smaller, faster, and **more cost-effective** version of Command-R-Plus  
- **Prompt limit:** 16,000 tokens  
- **Response limit:** 4,000 tokens  
- **Best for:**  
  - Speed-sensitive tasks  
  - Lower-cost chat applications  

---

### **Llama 3.1 (Meta)**
- Available in **two sizes:**
  - **70B parameters**
  - **400B parameters** (largest publicly available model)  
- **Prompt limit:** 128,000 tokens  
- **Response limit:** 128,000 tokens  
- **Best for:**  
  - **Complex enterprise-level applications**

---

## 4. ⚙️ Adjustable Parameters

You can **customize** model behavior by tuning several parameters:

### **Maximum Output Tokens**
Defines the **maximum number of tokens** generated in the response.

### **Preamble Override**
Sets or overrides the **initial system message** that defines the model’s tone or behavior.

Example:  
- Default preamble → neutral assistant style  
- Custom preamble → “Answer in a pirate tone” 🏴‍☠️  
- Result → Output changes tone accordingly  

---

## 5. 🌡️ Temperature

Controls **randomness** and **creativity** of responses.  
Determines how the model selects the next token.

| Temperature | Behavior | Example |
|--------------|-----------|----------|
| 0 | Deterministic (always same answer) | “The sky is blue.” |
| 1 | Creative and varied | “The sky is the limit.” / “The sky is red.” |

Higher temperature → **more variety**, **less predictable**

---

## 6. 🔢 Top-K and Top-P Sampling

### **Top-K**
Limits selection to the **top K most probable tokens**.

**Example:**  
Sentence → “The name of that country is the …”  
If `Top K = 3`, the model only chooses among:  
- “United”, “Netherlands”, “Czech”  

---

### **Top-P (Nucleus Sampling)**
Limits selection based on **cumulative probability** instead of fixed count.  

**Example:**  
If `Top P = 0.15`, picks tokens whose total probability ≤ 15%.  
- “United” + “Netherlands” → included (sum = 14.7%)  
- “Czech” → excluded  

You can combine **Top-K** and **Top-P** for fine control.

---

## 7. 🔁 Frequency and Presence Penalties

Used to **reduce repetition** and make responses more **natural**.

| Parameter | Description | Effect |
|------------|--------------|--------|
| **Frequency Penalty** | Penalizes tokens based on how often they appear | The more frequent → lower probability next time |
| **Presence Penalty** | Penalizes tokens that appeared at least once | Avoids repeating same topics |

---

## 8. 🧩 Summary

| Feature | Description |
|----------|--------------|
| **Command-R-Plus** | 128K tokens prompt, advanced conversational capabilities |
| **Command-R-16K** | 16K tokens prompt, faster & cheaper |
| **Llama 3.1** | 70B & 400B parameter models, for enterprise use |
| **Temperature** | Controls creativity |
| **Top-K / Top-P** | Control randomness and probability range |
| **Frequency / Presence Penalty** | Reduce repetition |
| **Preamble Override** | Customize tone and behavior |

---

### ✅ Key Takeaways
- Tokens are the fundamental unit of understanding for LLMs.  
- OCI Generative AI supports multiple **chat models** for diverse use cases.  
- You can **fine-tune behavior** using parameters such as:
  - `temperature`
  - `top_p`
  - `top_k`
  - `frequency_penalty`
  - `presence_penalty`
  - `preamble_override`
- The right configuration depends on **accuracy**, **creativity**, and **cost needs**.



# Demo Chat Models

## 1. 📘 Overview
This demo shows how to explore and use **chat models** within the **OCI Generative AI Service** using the Oracle Cloud Console. It includes navigating the console, interacting with models, modifying parameters, and using chat models for multiple use cases such as **chat**, **data extraction**, **text generation**, and **text classification**.

---

## 2. 🖥️ Accessing the Generative AI Service in OCI

- Log in to Oracle Cloud Console.  
- Select the region (example: *Germany Central – Frankfurt*).  
- Open the **Navigation Menu (burger icon)**.  
- Go to **Analytics & AI → Generative AI**.  
- On the landing page, you will see:
   - Playground  
   - Chat Models  
   - Dedicated AI Clusters  

To explore chat models, click **Chat**.

---

## 3. 🤖 Chat Models Available in the Console

Once inside the playground, you can select from:

- **Cohere Command-R-Plus**
- **Cohere Command-R-16K**
- **Meta Llama 3.1 models**  
  - 405B parameters  
  - 70B parameters  

Each model includes a **“View more details”** option showing capabilities, token limits, and performance notes.

---

## 4. 💬 Use Case 1: Chat Interaction

You can start chatting directly with the selected model.

### Example Prompt:

```yaml

I’m an instructor with Oracle Cloud. Can you generate an outline for a course on OCI Generative AI Service?

```


### Notes:
- The model returns a full course outline.
- If the **maximum output tokens** is reached (e.g., 600 tokens), the response will stop early.
- You can continue the conversation with incremental prompts, e.g.:

```yaml

Expand on number two above.

```


This demonstrates standard chat capabilities, contextual understanding, and iterative refinement.

---

## 5. 🎛️ Modifying Parameters (Temperature, Preamble, etc.)

The playground allows you to change model behavior:

### 🔥 **Temperature**
- `0` → deterministic (same output every time)  
- `1` → creative, varied, random  
By running the **same prompt** in two windows with different temperatures, you will see completely different outputs.

### 🏴‍☠️ **Preamble Override**
You can override the system instructions.

Example:

```yaml

Answer in a pirate tone.

```


After submitting, all responses will follow the pirate style.

### 🎚️ Other Modifiable Parameters
- **Top P**
- **Top K**
- **Frequency penalty**
- **Presence penalty**

Together, these adjust **randomness**, **style**, and **repetition control**.

---

## 6. 📄 Use Case 2: Data Extraction

You can use chat models to extract structured information from text.

### Example Prompt:

```yaml

Extract the entities mentioned in the text below.

```


Input:  
A paragraph from Wikipedia about NVIDIA.

Output:  
The model returns a list of **entities**, **themes**, and **keywords**.

### Practical Use:
- Summarizing large documents  
- Entity recognition for analytics  
- Preprocessing for downstream tasks  

---

## 7. ✍️ Use Case 3: Text Generation

You can generate creative or structured text, such as:

- Poems  
- Summaries  
- Articles  
- Marketing copy  
- Technical explanations  

Example:

```yaml

Write a short poem about the Cohere Embed model, focusing on the Embed V3 launch, in the style of Rudyard Kipling.

```


Results change depending on **temperature**, **preamble**, and **top-k/p** settings.

---

## 8. 🏷️ Use Case 4: Text Classification

Models can classify text according to categories such as **sentiment**, **topic**, or **intent**.

### Example:
Training samples:

```yaml

"I can't stand waiting in long lines at the grocery store." → Negative
"Learning a new language has been challenging but rewarding." → ?

```


The model analyzes the statement and determines:
- Challenges exist, but  
- Overall outcome is **positive**  

Output: **Positive Sentiment**

This demonstrates **aspect-based sentiment analysis**.

---

## 9. 🧩 Summary of Demonstrated Chat Model Capabilities

| Capability | Description |
|------------|-------------|
| **Chat Interaction** | Natural conversations, context retention, iterative prompts |
| **Parameter Tuning** | Adjust creativity, style, tone, randomness |
| **Data Extraction** | Extract entities, themes, keywords from text |
| **Text Generation** | Poems, outlines, explanations, creative writing |
| **Text Classification** | Sentiment, topic, intent analysis |
| **Preamble Overrides** | Customize assistant behavior (e.g., “pirate tone”) |
| **High Token Limits (per model)** | Allows large document processing and long conversations |

---

## 10. ✅ Key Takeaways

- OCI Generative AI provides a **powerful playground** to experiment with chat models.
- You can **modify parameters** to influence output quality and behavior.
- Chat models support real-world tasks such as:
  - Conversational chat
  - Information extraction
  - Text generation
  - Sentiment and category classification
- Command-R-Plus is ideal for tasks needing **long context windows** and **high output accuracy**.
- Llama 3.1 models provide **enterprise-grade performance** with massive parameter sizes.







# Demo Generative AI Inference API
# Demo Config setup for Generative AI Inference API
# Embedding Models
# Prompt Engineering 
# Customize LLMs with your data
# Fine Tuning and Inference in OCI Generative AI
# Dedicated AI Cluster Sizing and Pricing 
# Fine-tuning configuration
# OCI Generative AI Security
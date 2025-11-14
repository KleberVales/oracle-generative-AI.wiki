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


# Embedding Models

This page summarizes the concepts and embedding models presented in the OCI Generative AI lesson. It is designed to help with certification preparation and practical understanding.

## 1. What Are Embeddings?

- **Embeddings are numerical vector representations of text**
- Text can be:
  - A word
  - A phrase
  - A sentence
  - A paragraph
  - An entire document
- **Embeddings enable computers to understand relationships between pieces of text through numbers**

## 2. How Encoders Create Embeddings

Encoders in LLM architectures:
- Receive text tokens
- Convert them into vectors (embeddings)
- Produce:
  - A vector for each token
  - A vector for the entire sentence
- This is foundational for sequence-to-sequence (seq2seq) tasks such as translation

## 3. Embeddings in Translation (Encoder–Decoder Overview)

**Example:** Translating English → Hebrew
- The encoder transforms English tokens into embeddings
- The decoder receives the embeddings and generates translated text token by token
- Embeddings serve as the internal "language" that models use to understand relationships and meaning

## 4. Word Embeddings and Semantic Properties

- Word embeddings capture properties of words
- **Example:** Mapping words like kitten, cat, puppy, dog, lion, elephant using attributes such as:
  - Age
  - Size
- Actual embeddings use many dimensions, not just two
- A word like "puppy" may map to dozens or hundreds of numeric values (vector dimensions)

## 5. Numerical Similarity

Because embeddings are numeric vectors, we can measure similarity using:
- **Cosine Similarity**
- **Dot Product Similarity**

**Key concept:**
- Numerically similar embeddings are semantically similar
- This allows grouping text by meaning, not by exact matching

## 6. Clustering Example

Embeddings naturally form clusters such as:
- Animals
- Fruits
- Cities

**Example:**
- "Puppy" is closer numerically to "dog" than to "New York" or "strawberry"
- If a new word like tiger appears, its embedding will land near the animal cluster, especially near cats

## 7. Sentence Embeddings

- Sentence embeddings map entire sentences into vectors
- **Similar sentences → similar vectors**
- **Different sentences → different vectors**

**Example:**
- "Canine companions say" is closer to "woof" (dogs)
- "Feline friends say" is closer to "meow"

Embeddings let us compare:
- Words ↔ sentences
- Sentences ↔ paragraphs
- Any text ↔ any text

## 8. Why Are Embeddings Useful?

**Main use cases:**
- Translation (seq2seq)
- Semantic search
- Text classification
- Text clustering
- **Retrieval-Augmented Generation (RAG)** — the most important

## 9. Embeddings in RAG (Retrieval-Augmented Generation)

**RAG solves a major LLM limitation:**
- LLMs cannot access private organizational data by default

**RAG workflow:**
- Break documents into chunks
- Create embeddings for each chunk
- Store them in a vector database
- A user query is also converted into an embedding
- The vector DB finds the most similar content using nearest-neighbor search
- Relevant content is inserted into the prompt
- The LLM answers using:
   - Retrieved private data
   - Its existing knowledge

**Good embeddings = good retrieval = good RAG performance**

## 10. Embedding Models Available in OCI Generative AI

OCI uses Cohere embedding models.

### cohere.embed-english
- Converts English text into embeddings
- 1,024-dimensional vectors
- Supports up to 512 tokens per input

### cohere.embed-english-lite
- Smaller, faster English model
- 384-dimensional vectors
- Still supports 512 tokens per input

### cohere.embed-multilingual
- Supports 100+ languages
- **Use cases:**
  - Semantic search
  - Cross-language search (French query → English documents)
  - Classification
  - Clustering
- 1,024-dimensional vectors
- Max 512 tokens

## 11. Next-Generation Model: Cohere Embed v3

**Key improvements:**
- Better quality scoring
- Better topic matching
- Ranks highest-quality documents first
- Major improvements for RAG retrieval
- Recommended whenever possible

**Dimensions:**
- Standard v3: 1,024-dim vectors
- v3-lite: 384-dim vectors (smaller/faster variant)
- Max input per embedding: 512 tokens

## 12. Previous-Generation Models

- OCI also still supports older Cohere models
- 1,024-dimensional embeddings
- 512-token limit per input

## 13. Input Size Limits

When using the Embeddings API in OCI:
- **Max 96 inputs per request**
- **Each input must be < 512 tokens**
- You can embed:
  - Single sentences
  - Multiple paragraphs
  - Files with multiple lines

## ✅ Summary

This lesson covered:

- What embeddings are
- How encoders create vector representations
- Semantic and numerical similarity
- Word and sentence embeddings
- Clustering and meaning relationships
- How embeddings power RAG systems

**Embedding models available in OCI Generative AI:**
- English
- English-lite
- Multilingual
- Embed v3
- Light models
- Older-generation models
- Dimensionality and token limits

These concepts are critical for the OCI Generative AI certification, especially in sections related to:
- RAG
- Semantic search
- Embedding architecture
- Embedding model capabilities


# Prompt Engineering 

## 1. What Is a Prompt?

A prompt is:
- The input text provided to a Large Language Model (LLM)
- The starting point the model uses to generate the next words or tokens

**Example:**
If you input "Four score and seven years ago, our...", the LLM continues the rest of Lincoln's Gettysburg Address because it predicts the most likely continuation.

## 2. What Is Prompt Engineering?

Prompt Engineering is:
- The process of iteratively refining prompts to obtain specific styles, behaviors, or outputs from an LLM
- Essential because foundational LLMs are trained to predict the next word, not to naturally follow instructions
- Before instruction-tuned models existed, one had to craft prompts whose natural continuation was the desired answer

## 3. Why Instruction-Tuned Models Follow Instructions

- **Base LLMs (completion models)** cannot reliably follow instructions
- **Modern instruction-following models** exist because of fine-tuning, especially through:
  - **Reinforcement Learning from Human Feedback (RLHF)**
  - RLHF aligns LLM behavior with human expectations

**Process:**
- Human annotators write prompts and compare outputs
- Feedback is used to train a reward model
- The LLM is further trained to prefer outputs humans consider better

**Example: LLaMA 2**
- **Base model:** trained on 2 trillion tokens
- **LLaMA 2 Chat:** additionally fine-tuned on:
  - ~28k prompt–response pairs
  - +1.4M meta examples
  - +7 smaller datasets
  - Uses RLHF to enable instruction following

## 4. In-Context Learning (ICL)

In-Context Learning means:
- Providing instructions + demonstrations inside the prompt
- The model parameters do not change — learning happens within the prompt only
- This is the foundation of few-shot prompting

## 5. Few-Shot vs. Zero-Shot Prompting

### Zero-Shot Prompting
- You give only the task instruction
- **Example:** "Translate English to French: cheese →"

### Few-Shot Prompting
- You provide K examples (K-shot)
- **Example (3-shot):**

```yaml

Translate English to French:
sea → mer
book → livre
dog → chien
cheese →

```

- **Few-shot prompting is generally better than zero-shot**

## 6. Importance of Prompt Format

- Instruction-tuned models expect specific formats
- If you do not follow the expected format → results degrade

**Example: LLaMA 2 Prompt Format**

```yaml

<s>[INST] <<SYS>>
You are a helpful AI assistant.
<</SYS>>

How do I bake a cake?
[/INST]

```


- **System prompts** set global behavior
- **Instruction tags** define boundaries
- **Dialogue states** must follow the expected structure
- **Incorrect formatting → suboptimal responses**

## 7. Using System Prompts

System prompts allow you to:
- Guide model personality
- Add domain context
- Control style and behavior

**Example:**

```yaml

<<SYS>>
You are an expert cloud architect specializing in OCI.
<</SYS>>

```


## 8. Advanced Prompting Strategies

### 8.1 Chain-of-Thought Prompting (CoT)
- You provide examples that show step-by-step reasoning
- Helps models solve more complex tasks

**Example:**

```yaml

Q: If there are 3 cars and each has 4 wheels, how many wheels?
A: Each car has 4 wheels, so 3×4 = 12. The answer is 12.

```


- A 2022 research paper showed CoT dramatically improves reasoning abilities

### 8.2 Zero-Shot Chain-of-Thought
- No examples needed
- You include a cue such as: "Let's think step by step"
- The model then performs its own reasoning steps

## 9. Summary

- Prompts are the main interface to LLMs
- Prompt engineering is crucial to obtain high-quality results
- Instruction-tuned models (fine-tuned with RLHF) handle prompts reliably
- Few-shot examples significantly improve performance
- Many LLMs require strict prompt formatting to work properly
- Advanced techniques like Chain-of-Thought enhance reasoning for complex tasks



# Customize LLMs with your data

## 1. Should You Train an LLM From Scratch?

Training an LLM from scratch with your own data is **not recommended**, for three major reasons:

### 1.1 Extremely High Cost
- Training a 10B parameter model costs around **$1M**
- Requires massive datasets (e.g., LLaMA-2 trained on 2 trillion tokens ≈ 1 billion legal briefs)

### 1.2 Need for Huge Labeled/Annotated Datasets
- Annotation requires categorized, tagged, and high-quality data
- Very time-consuming and expensive

### 1.3 Requires Deep Expertise
- Must understand model performance, hardware failures, monitoring, and limitations
- Pre-training is extremely complex

## 2. Three Ways to Customize LLMs

Instead of training from scratch, there are three practical techniques to customize LLMs with your data:

### 2.1 In-Context Learning (ICL) / Few-Shot Prompting

**What it is:**
- You include examples within the prompt to teach the model how to perform a task

**Examples:**
- Translation examples
- Demonstrations of classification
- Input/output pairs for style or formatting

**Limitations:**
- Context window length (many models: ~4k tokens)
- Latency increases because prompts become longer
- Does not modify the model — only conditions it temporarily

### 2.2 Fine-Tuning

**What it is:**
- Optimizing a pre-trained model on a smaller, domain-specific dataset

**When to Use:**
- The pre-trained LLM performs poorly on your task
- You need the model to learn something new
- Your prompt is too long and hits the context window limit
- You need a specific formatting, tone, or style consistently

**Advantages:**
- Improves task performance significantly
- More efficient (fewer tokens needed)
- No latency impact during inference
- Model adapts to domain-specific language and style

**Disadvantages:**
- Requires a labeled dataset
- Time-consuming and labor-intensive
- More complex and costly than prompt engineering

### 2.3 Retrieval Augmented Generation (RAG)

**What it is:**
- Connecting the LLM to an external knowledge base (DB, wiki, vector store) so it can use private or frequently updated data

**What "grounded responses" means:**
- Output is supported by retrieved documents
- Reduces hallucination
- Ensures answers reflect the latest enterprise data

**Example Use Case:**
- **User:** "Can I return the dress I purchased?"
- **The chatbot:**
  - Retrieves the return policy
  - Retrieves purchase details
  - Determines if the item was on sale

**Advantages:**
- Always uses latest data
- No fine-tuning required
- Reduces hallucinations by grounding responses

**Disadvantages:**
- More complex architecture
- Requires compatible data sources
- Requires embedding + vector retrieval pipeline

## 3. Comparing the Three Techniques

| Technique | When to Use | Advantages | Disadvantages |
|-----------|-------------|------------|---------------|
| **Few-Shot Prompting** | Model already understands the topic | Simple, zero cost | Adds latency; limited by context window |
| **Fine-Tuning** | Model fails at task; need new skills or style | High performance, efficient, no latency impact | Requires labeled data; labor intensive |
| **RAG** | Data changes often; need enterprise grounding | Latest data, no fine-tuning, reduces hallucination | Complex setup; requires data sources + vector DB |

## 4. How to Choose Which Technique to Use

Think in terms of two axes:

- **Horizontal Axis — Context Optimization**
  - Does the model need external knowledge?
  - If yes → **RAG**

- **Vertical Axis — LLM Optimization**
  - Does the model need to behave differently or learn new tasks?
  - If yes → **Fine-Tuning**

### Start Simple
The recommended process:

1. **Start with prompt engineering**
   - Create baseline evaluation
   - Add few-shot examples
   - Improve performance

2. **Add simple retriever (RAG)**
   - Give model access to enterprise data

3. **If formatting/tone is not ideal → Fine-tune**
   - Optimize retrieval if needed

**Most real applications combine all three techniques.**

## 5. Typical Customization Journey

1. Start with a prompt
2. Build an evaluation framework
3. Add few-shot examples
4. Implement RAG to include enterprise data
5. Fine-tune for style, tone, or structured output
6. Optimize RAG + fine-tuning iteratively

This results in a robust system that:
- Uses enterprise data
- Follows preferred style
- Reduces hallucinations
- Performs consistently

## 6. Summary

- Training LLMs from scratch is **expensive and complex**
- Use three practical methods to customize models:
  1. Few-shot prompting
  2. Fine-tuning
  3. RAG

- Each technique solves different problems:
  - **Prompting** → simple teaching
  - **Fine-tuning** → model learns new behavior
  - **RAG** → model accesses private or updated data

- **In real systems, all techniques are often used together**

# Fine Tuning and Inference in OCI Generative AI

## Study Notes (Lesson Summary)

### 1. What Fine-Tuning and Inference Mean

#### Fine-Tuning
- **Fine-tuning** = Taking a pre-trained foundational model and providing additional training using your own custom dataset
- You adjust the model so it learns:
  - Your specific domain
  - Your style
  - Your tasks

#### Inference
- **Traditional ML:** Inference = using a trained model to make predictions
- **LLMs:** Inference = model receives new text input → generates text output based on what it learned during pre-training + fine-tuning

### 2. Fine-Tuning Workflow in OCI Generative AI

#### Before the workflow:
**Definition — Custom Model**
- A custom model is a fine-tuned version of a pre-trained foundational model using your dataset

#### Workflow Steps
1. **Create a dedicated AI cluster**
   - Cluster type: Fine-tuning cluster
2. **Gather training data**
   - Typically annotated (input/output pairs)
   - This step and step 1 can be swapped
3. **Start the fine-tuning process**
   - Provide dataset + configurations
4. **Obtain the fine-tuned model**
   - The output is your custom model
   - This will later be shown in the OCI Console demo

### 3. Inference Workflow in OCI Generative AI

#### Definition — Model Endpoint
A Model Endpoint is a specific interface on the dedicated AI cluster that:
- Receives user requests
- Returns the generated text responses

#### Workflow Steps
1. **Create a dedicated AI cluster**
   - Cluster type: Hosting cluster
2. **Create the model endpoint**
   - Connects the cluster to applications
3. **Serve traffic / production load**
   - Endpoint receives input and returns model output

### 4. Dedicated AI Clusters in OCI

Dedicated AI clusters offer:
- **Single-tenant GPU deployment**
- GPUs exclusively run your models
- **Consistent throughput**
- Easier to determine cluster size and cost
- Used for both training (fine-tuning) and inference

#### Cluster types:
- **Fine-tuning cluster**
  - Used for training foundational models with your data
- **Hosting cluster**
  - Used to host custom model endpoints for inference

### 5. Fine-Tuning Techniques in OCI Generative AI

OCI supports two techniques:

#### 5.1 Vanilla Fine-Tuning
- Updates all or most model weights
- Requires:
  - Longer training time
  - Higher cost
  - More GPU resources

#### 5.2 T-Few Fine-Tuning (Recommended)
- **T-Few** = Few-Shot Parameter Efficient Fine-Tuning (PEFT)

**What T-Few Does:**
- Updates only a tiny fraction of the model's weights
- Inserts small additional layers
- These layers contain **~0.01%** of the baseline model size
- Only these new layers are updated during training

**Advantages:**
- Much faster training
- Much cheaper
- Significantly less GPU usage
- Good performance with a small training dataset
- Still retains original model knowledge

### 6. How T-Few Fine-Tuning Works (Simplified)

**Start with:**
- Base model weights
- Annotated dataset (input/output pairs)

**Process:**
1. Generate a supplementary set of fine-tuned weights
   - Very small (0.01% of base model)
2. Apply these weights to specific T-Few transformer layers
   - Instead of updating all layers
3. Model learns the new task while retaining its general knowledge

**Result:** A fast, low-cost fine-tuning solution.

### 7. Reducing Inference Cost with T-Few

**Inference** = expensive because GPU must load model weights.

OCI reduces cost using:

#### Multi-tenancy on Hosting Clusters
- One hosting cluster can serve:
  - 1 base model endpoint
  - N custom (fine-tuned) model endpoints
- All can serve requests concurrently
- They share GPU resources

#### Why this is cheaper
- Fine-tuned models differ minimally from the base model
- Only a small set of weights is different
- The shared (common) weights are loaded once into GPU memory
- Each fine-tuned variation loads only the tiny additional weights

#### GPU Memory Optimization
- **Traditional GPU constraints:** switching models is expensive
- **In OCI:**
  - Base model is loaded once
  - Custom models reuse most weights
  - Only T-Few delta parameters are swapped
- **Result:** minimal overhead, efficient memory usage

#### Endpoints
- Can be deactivated to stop serving requests
- Can be reactivated later with no full reload cost

### 8. Summary of the Lesson

- **Fine-tuning** = adjusting a foundational model using your dataset
- **Inference** = generating output from a trained model
- **OCI uses dedicated AI clusters** for consistent performance
- **Two cluster types:** fine-tuning and hosting
- **OCI supports Vanilla and T-Few fine-tuning**
- **T-Few is:**
  - Faster
  - Cheaper
  - More efficient
  - Ideal for most enterprise tasks
- **OCI reduces inference cost through:**
  - Multi-tenancy
  - Parameter sharing
  - Minimal GPU switching overhead

# Dedicated AI Cluster Sizing and Pricing 

# OCI Generative AI – Dedicated AI Clusters, Sizing, and Pricing

This lesson explains the cluster unit types, how to size clusters, and how pricing works in the OCI Generative AI Service.

## 1. Cluster Unit Types

OCI Generative AI provides four dedicated AI cluster unit types, each tied to specific model families.

### Large Cohere Dedicated
- Supports fine-tuning and hosting
- Used only for Cohere Command R family
- **Example supported models:**
  - Command R+
  - Command R (various versions)

### Small Cohere Dedicated
- Supports fine-tuning and hosting for Cohere Command R family
- Used for smaller Cohere models compared to the Large Cohere unit

### Embed Cohere Dedicated
- Used only for hosting Cohere embedding models
- Fine-tuning is not supported (industry standard)
- **Supported models:**
  - Cohere English Embeddings (various sizes)
  - Cohere Multilingual Embeddings
  - Lite versions

### Large Meta Dedicated
- Supports fine-tuning and hosting for Meta Llama models
- **Supported models:**
  - Llama 3.3
  - Llama 3.1 (70B)
  - Llama 3.2 Vision (11B and 90B)
  - Llama 3.1 (405B)

### Important Notes
- Each unit type corresponds to a specific family — you cannot mix models across unit types
- Service limits for these units are zero by default
- To use them, you must request a service limit increase
- **Example service limit names:**
  - `dedicated-unit-large-cohere-count`
  - `dedicated-unit-small-cohere-count`
  - `dedicated-unit-embed-cohere-count`
  - `dedicated-unit-large-meta-count`

## 2. Cluster Sizing Requirements

Below is how many units each model type requires for fine-tuning and hosting.

### Cohere Command R+ (08-2024)
- **Fine-tuning:** ❌ Not supported
- **Hosting:** 2 × Large Cohere Dedicated units

### Cohere Command R (08-2024)
- **Fine-tuning:** 8 × Small Cohere units
- **Hosting:** 1 × Small Cohere unit

### Meta Llama Models
- Llama 3.3, 3.1 (70B), 3.2 Vision, 3.1 (405B)
- **Fine-tuning:** 4 × Large Meta units
- **Hosting:** 1 × Large Meta unit

### Cohere Embedding Models
- **Fine-tuning:** ❌ Not supported
- **Hosting:** 1 × Embed Cohere unit

## 3. Sizing Example

**Goal:**
Fine-tune and host a Cohere Command R (08-2024) custom model.

**Requirements:**
- Fine-tuning: 8 Small Cohere units
- Hosting: 1 Small Cohere unit

**Total Service Limit Needed:**

```yaml

dedicated-unit-small-cohere-count = 9

```

## 4. Pricing Model

OCI charges based on **unit-hour consumption**.

### Commitment Rules
- **Fine-tuning cluster:**
  - Minimum charge: 1 hour
  - Billed per hour of actual fine-tuning time

- **Hosting cluster:**
  - Must run for the entire month
  - 1 month = 744 hours

## 5. Pricing Example

**Scenario:**
Bob wants to:
- Fine-tune a Cohere Command R (08-2024) model
- Host the fine-tuned model for the entire month

### Fine-tuning Calculations
- Requires: 8 Small Cohere units
- Duration: 5 hours
- Frequency: Once per week (4 times per month)

```yaml

Fine-tuning usage = 8 units × 5 hours × 4 weeks
= 160 unit-hours

```


### Hosting Calculations
- Requires: 1 Small Cohere unit
- Duration: Entire month (744 hours)

```yaml

Hosting usage = 1 unit × 744 hours
= 744 unit-hours

```


### Total Monthly Unit Usage

```yaml

160 (fine-tuning) + 744 (hosting) = 904 unit-hours

```


### Cost Calculation
**Assuming:**
Small Cohere Dedicated unit price: $6.50 per unit-hour

```yaml

Total monthly cost = 904 × $6.50
≈ $5,876

```


So Bob spends around **$6,000 per month**.

## 6. Key Takeaways

- OCI provides single-tenant GPU clusters with guaranteed throughput
- You must choose the correct unit type for your model family
- Fine-tuning and hosting use different unit amounts
- Embedding models cannot be fine-tuned
- Hosting always incurs a full-month charge
- Fine-tuning is billed per hour, with a 1-hour minimum
- Real pricing depends on the published unit price at the time


# Fine-tuning configuration

This lesson explains the fine-tuning methods, hyperparameters, and evaluation metrics used in OCI Generative AI.

## 1. Fine-Tuning Methods

OCI provides two Parameter Efficient Fine-Tuning (PEFT) methods:

### 1.1 T-Few
- Adds small helper layers to the model
- Adjusts only a few components instead of the whole model
- Useful for efficient fine-tuning with limited compute

**Analogy:** T-Few adds helper parts to the machine, tweaking specific behaviors without altering the entire machine.

### 1.2 LoRA (Low Rank Adaptation)
- Injects low-rank matrices into the model to adapt behavior
- Keeps the original model weights frozen
- Efficient and widely used in the industry

**Analogy:** LoRA adds special gears to the machine, allowing adjustments while main components remain unchanged.

## 2. Understanding Fine-Tuning Hyperparameters

These parameters affect how the model learns during fine-tuning. Values may change depending on the model and documentation updates.

### 2.1 Total Training Epochs
- Number of times the model studies the entire dataset
- **Analogy:** How many times the machine reviews the task instructions

### 2.2 Training Batch Size
- How many training examples are processed at once
- **Analogy:** How many parts of the task the machine studies together

### 2.3 Learning Rate
- Controls how quickly the model adjusts its internal parameters
- **Higher:** Fast but unstable learning
- **Lower:** Slow but precise learning
- **Analogy:** The speed at which the machine turns its adjustment knobs

### 2.4 Early Stopping Threshold
- Minimum level of improvement required to continue training
- **Analogy:** The standard for deciding if the machine is learning enough

### 2.5 Early Stopping Patience
- How long training should continue without improvement before stopping
- **Analogy:** How long the machine waits before deciding it isn't improving

### 2.6 Log Model Metrics Interval (steps)
- Frequency of recording training metrics
- **Analogy:** How often the machine checks and logs its progress

## 3. Evaluating Fine-Tuning Results

Two main metrics are used to evaluate fine-tuned models: **Accuracy** and **Loss**.

### 3.1 Accuracy
- Measures how many generated tokens match the annotated (correct) tokens

**What are annotated tokens?**
- Manually labeled or validated correct outputs
- Example: the expected summary in a summarization dataset

**Accuracy Example**
- **Ground truth:** "the cat sat on the mat"
- **Model prediction:** "the cat slept on the rug"
- **Matching tokens:** 4
- **Incorrect tokens:** 2
- **Accuracy = 4 / 6 = 67%**

**Accuracy Limitation**
- Even if the model produces a correct meaning using different wording, accuracy may still be low

### 3.2 Loss
- Measures how wrong the model's predictions are, based on probability differences

**Key Points**
- Lower loss = better model performance
- Loss captures context and meaning, not only exact matches
- **Preferred metric for generative models**

**Loss Example 1 — Low Loss**
- **Prediction:** "the cat slept on the rug"
- → Words differ but maintain similar meaning
- → Loss is low because mistakes are minor and context remains aligned

**Loss Example 2 — High Loss**
- **Prediction:** "the airplane flew at midnight"
- → Completely irrelevant output
- → Loss is very high

**Why loss is preferred**
- Generative AI does not always have a single correct answer; context and coherence matter more than identical wording

## 4. Summary of the Lesson

- OCI supports **T-Few** and **LoRA** for PEFT-based fine-tuning
- **Hyperparameters** like learning rate, batch size, and early stopping control the training process
- **Accuracy** counts how many tokens match exactly
- **Loss** measures how wrong predictions are and is the preferred metric for generative models
- Fine-tuning evaluation should focus more on **loss trends** and **contextual correctness** rather than strict token matching

# OCI Generative AI Security


This lesson explains how OCI ensures security, data privacy, and isolation for Generative AI workloads. The architecture combines dedicated GPU clusters, network isolation, and OCI security services.

## 1. Security as a Core Design Principle

OCI Generative AI is built with security and privacy as foundational design pillars. The platform ensures that:

- Customer workloads remain isolated
- Models and data are never shared across customers
- Access to models is tightly controlled using OCI's identity and security services

## 2. Dedicated AI Clusters

OCI provides dedicated GPU clusters for each customer.

### 2.1 GPU Isolation
- GPUs assigned to a customer are not shared with others
- Ensures isolation of:
  - Base models
  - Fine-tuned models
  - Customer data

### 2.2 Dedicated RDMA Network
- Each customer's GPU pool operates in a dedicated RDMA network for:
  - Low-latency communication
  - High-performance distributed training
  - Secure isolation from other customers

## 3. Model and Data Isolation

Each customer receives a fully isolated AI environment.

### 3.1 Model Isolation
- Base model endpoints and fine-tuned model endpoints run only within the customer's AI cluster
- Custom models from Customer A cannot be accessed by Customer B

### 3.2 Data Access Isolation
- Customer data remains restricted to the customer's own tenancy
- Only the customer's applications can access:
  - Their own base models
  - Their own custom model endpoints

**Example Scenario:**
- Customer 1 runs models X and Y in their cluster
- Customer 2 runs model Z in a separate cluster
- Customer 2's application cannot access models X or Y
- Strict separation ensures privacy and compliance

## 4. Integration with OCI Security Services

OCI Generative AI leverages core OCI security services to enforce additional protection layers.

### 4.1 OCI Identity and Access Management (IAM)
**Used for:**
- Authentication (who can call the models)
- Authorization (what models each app/user can use)

**Example:**
- Application X can access Custom Model X
- Application Y may only access a base model

**IAM controls:**
- Access policies
- User permissions
- Service principals

### 4.2 OCI Key Management
**Used to securely store and manage keys for encryption.**

**Key Uses:**
- Stores base model encryption keys
- Ensures secure management and rotation of keys
- All data is encrypted according to OCI's security standards

### 4.3 OCI Object Storage
**Used to store:**
- Fine-tuned model weights
- Base model weights

**Security Characteristics:**
- All objects are encrypted by default
- Encryption keys are managed through OCI Key Management
- Ensures safe storage of sensitive model parameters

## 5. Summary of Security Architecture

| Security Component | Purpose |
|-------------------|---------|
| Dedicated GPU Clusters | Prevent cross-customer model or data sharing |
| Dedicated RDMA Network | High-performance communication + isolation |
| Model Isolation | Base and custom models restricted to customer tenancy |
| Data Isolation | No cross-customer access to workloads |
| IAM | Authentication + authorization for model access |
| Key Management | Secure key storage and encryption |
| Object Storage | Encrypted model weights storage |

## 6. Key Takeaways

- OCI Generative AI guarantees strong isolation for both data and models
- Security is built using dedicated hardware, network isolation, and OCI's native security services
- IAM, Key Management, and Object Storage strengthen the platform's privacy and compliance posture
- Only the customer's own applications can use their models — ensuring full sovereignty and safety

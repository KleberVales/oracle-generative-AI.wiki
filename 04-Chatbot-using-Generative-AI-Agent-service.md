# Oracle Generative AI Agent

## 1. Service Overview and Architecture

### 1.1 What is the Generative AI Agents Service?

- A fully managed service that combines LLMs with an intelligent retrieval system.

- Goal: Create contextually relevant and actionable answers by searching external Knowledge Bases.

- Agents are pre-validated, ready-to-use LLM applications designed to mimic chain-of-thought processes and automate complex, multi-step tasks (e.g., booking flights/rooms).

### 1.2 The Agent Architecture

<img width="693" height="516" alt="Captura" src="https://github.com/user-attachments/assets/b9036916-70c2-4db2-b392-118451dbd09a" />


Component | Function
-- | --
Interface Layer | The point of user interaction (Chatbot, web app, voice interface).
LLM Inputs | Feeds information to the core model: Short/Long Term Memory (past context), Tools (APIs, databases), and Prompt (user query).
LLM Core Operations | The heart of the system, performing four key actions: Reasoning (logical responses), Acting (determining actions like querying databases), Persona (consistent tone/style), and Planning (organizing multi-step workflows).
External Knowledge Integration | Accesses databases/document repositories (RAG capability) to enrich responses with accurate, up-to-date data.
Feedback Loop | The agent's output feeds back into its short-term memory, enabling improved responses in ongoing interactions.




# Chatbot Demo using Object store
# Chatbot Demo using Oracle 23 ai
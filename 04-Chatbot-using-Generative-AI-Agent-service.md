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

## 2. Core Concepts and Terminology

### 2.1 Agent and Model

- Generative AI Model: The underlying LLM trained on vast datasets, enabling natural language understanding and generation.

- Agent: The autonomous system built on the LLM, facilitating natural language interactions. OCI supports RAG Agents.

- RAG Agent Requirements:

   - Answerability: Model can generate relevant responses to diverse queries.

   - Groundedness: Model responses can be traced back to specific data sources (citation).

### 2.2 Data Access Hierarchy

The agent accesses external data through a three-level structure:

- Data Store: The repository where raw data resides (e.g., Object Storage buckets, Oracle Database).

- Data Source: Provides the connection details to the Data Store.

- Knowledge Base: The vector storage system that ingests and organizes data for efficient retrieval by the agent.

## 3. Data Source Options and Guidelines

OCI Generative AI Agents offer three primary data source options:

### 3.1 Object Storage Data (Service Managed)

- Ingestion: Automatic and managed by the service.

- Storage Requirements:

   - One Data Source = One Bucket (only one bucket allowed per data source).

   - Supported Formats: PDF and Text files only.

   - Max File Size: 100 MB per file.

   - PDF Elements Limit (Images/Charts/Tables): Must not exceed 8 MB per element.

- Content Guidelines: Charts must be 2D with labeled axes. Reference tables and hyperlinks are supported. Empty folders can be created for later population.

### 3.2 Oracle Database 23ai Vector Store

- Management: Generative AI Agents does NOT manage the database; the user must set up the existing database.

- Required Table Structure: Must include fields for DOCID (PK), body (CLOB), and vector (VECTOR type).

- Required Database Function:

   - Must be created to return vector search results.

   - Required Input Parameters: p_query (query text) and top_k (number of results).

   - Required Return Fields: DOCID, body, and score. Aliases can be used if names differ.

- Embedding Model Consistency: The embedding model used by the Agent for the query (e.g., Cohere embed multilingual v3) MUST match the model used to generate the text_vec embeddings stored in the database.

## 4. Agent Creation and Management Workflow

- **Knowledge Base Creation:**

   - Choose Data Store Type (Object Storage or Oracle AI Vector Search).

   - For Object Storage: Specify bucket, enable hybrid search (optional), and start the ingestion job.

   - For Oracle 23ai: Set up DB connection and provide the vector search function (retrieval_func_ai).

- **Agent Configuration:** Provide agent name, welcome message, RAG generation instructions (optional), and select the Knowledge Base created in the previous step.

- **Endpoint Creation:** Create the Agent Endpoint (specific access point) for external communication. Configure Session, Moderation, Trace, and Citation settings.

- **Chat/Interaction:** Interact with the agent using the Agent Endpoint.

## 5. Session and Management Features

Feature | Function/Purpose
-- | --
Session | Represents the interactive conversation, maintaining context throughout the exchange.
Agent Endpoint | Specific access point for the agent to communicate with external systems or services.
Trace Functionality | Tracks and displays the chat history (prompts + responses) for monitoring and transparency.
Citation System | Provides source details (title, document ID, page numbers) for responses, enhancing trust and accountability (groundedness).
Content Moderation | Detects and filters harmful content (e.g., hate, exploitation) from user prompts, generated responses, or both.

### Default Resource Limits (Per Compartment)

Resource | Default Limit
-- | --
Knowledge Bases | 5
Data Sources per Knowledge Base | 10
Agents | 5
Endpoints per Agent | 5




# Chatbot Demo using Object store
# Chatbot Demo using Oracle 23 ai
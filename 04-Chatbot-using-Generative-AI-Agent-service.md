# Oracle Generative AI Agent


**Interface Layer:**
- Chatbot, web app, voice interface, or any application
- User inputs queries or commands

**LLM Inputs:**
- **Short/Long Term Memory:** Context from past interactions
- **Tools:** External APIs, databases, third-party systems
- **Prompt:** Specific query/task from user

### 2.2 LLM Core Operations

1. **Reasoning:** Analyzes input to generate logical, coherent responses
2. **Acting:** Determines actions (querying databases, calling APIs)
3. **Persona:** Maintains consistent tone, style, and brand alignment
4. **Planning:** Strategically organizes responses/actions in multi-step workflows

### 2.3 External Knowledge Integration
- Accesses databases and document repositories
- Enriches responses with accurate, up-to-date information
- Goes beyond internal training data (RAG capability)

### 2.4 Feedback Loop
- Output feeds back into short-term memory
- Enables improved responses in ongoing interactions
- Ensures scalability, adaptability, and enterprise efficiency

## 3. Core Concepts

### 3.1 Generative AI Model
- Large language model trained on vast datasets
- Processes inputs to produce coherent, contextually appropriate responses
- Enables natural language understanding and generation

### 3.2 Agent Types
- **RAG Agents:** Connect to data sources, retrieve pertinent information, enhance model responses
- **Requirements:** High answerability and groundedness

### 3.3 Data Access Hierarchy

**Three-Level Structure:**
1. **Data Store:** Repository where data resides (object storage buckets, databases)
2. **Data Source:** Provides connection details to the data store
3. **Knowledge Base:** Vector storage system that ingests and organizes data for efficient retrieval

## 4. Data Source Options

### 4.1 Object Storage Data
- **Service Managed:** Automatic data ingestion
- **Direct upload** to OCI Object Storage
- **Supported formats:** PDF and text files only
- **File size limit:** 100 MB per file
- **PDF elements:** Images, charts, reference tables (max 8 MB)

### 4.2 OpenSearch Data
- Bring your own ingested and indexed data from OCI Search with OpenSearch

### 4.3 Oracle Database Vector Store
- Bring your own vector embeddings from:
  - Oracle Base Database 23ai
  - Autonomous Database 23ai vector store

## 5. Object Storage Guidelines

### 5.1 Storage Requirements
- One data source = One bucket (only one bucket allowed per data source)
- Supported formats: PDF and text files
- Maximum file size: 100 MB
- PDF elements limit: 8 MB for images, charts, tables

### 5.2 Content Handling
- **Charts:** Must be 2-dimensional with labeled axes
- **Reference Tables:** Multiple rows and columns supported
- **Hyperlinks:** Extracted and displayed as clickable links in responses
- **Empty Folders:** Can be created for future data population

## 6. Oracle Database 23ai Guidelines

### 6.1 Database Setup Requirements
- Generative AI Agents does NOT manage the database
- User must set up existing database for agent connectivity

### 6.2 Required Table Structure
```sql

CREATE TABLE table_name (
    DOCID VARCHAR2(64) PRIMARY KEY,
    body CLOB,
    vector VECTOR
);

```

### 6.3 Database Function Requirements

Required Parameters:

p_query (query text)

top_k (number of results)

**Function Example:**

```sql

CREATE FUNCTION retrieval_func_ai(
    p_query IN VARCHAR2,
    top_k IN NUMBER
) RETURN SYS_REFCURSOR

```

### 6.4 Embedding Model Consistency

- Embedding model used for queries MUST match the model used to generate database vector embeddings

- Example: Cohere embed multilingual v3 must be consistent

### 6.5 Return Field Alignment

- Function must return: DOCID, body, score

- Use aliases if field names differ from table structure

## 7. Agent Creation Workflow

### 7.1 Knowledge Base Creation

**For Object Storage:**

- Provide name, compartment information
- Choose data store type
- Enable hybrid search (lexical + semantic)
- Specify data source (bucket with text/PDF files)
- Start ingestion job immediately or manually later

**For Oracle 23ai:**

- Provide name, compartment information
- Choose "Oracle AI vector search" data store type
- Set up database connection
- Provide vector search function
- Create knowledge base

### 7.2 Agent Configuration

- Provide agent information and welcome message
- Add RAG generation instructions (optional)
- Select knowledge base (Object Storage or Oracle 23ai)
- Configure endpoints for external communication

### 7.3 Endpoint and Session Management

- **Agent Endpoint:** Specific access point for external system communication
- **Session:** Interactive conversation maintaining context
- **Trace:** Tracks chat history (user prompts + agent responses)
- **Citation:** Sources of information used in responses
- **Content Moderation:** ilters harmful content from prompts/responses

## 8. Additional Features

### 8.1 Trace Functionality

- Displays chat conversation history
- Monitors interactions and decision-making processes
- Ensures transparency in agent operations

### 8.2 Citation System

- Provides source details for each response:
   - Title
   - External path
   - Document ID
   - Page numbers

- Enhances trust and accountability

### 8.3 Content Moderation

- Detects and filters harmful content:
   - Hate and harassment
   - Self-inflicted harm
   - Ideological harm
   - Exploitation

- Can be applied to user prompts, generated responses, or both

## 9. Default Resource Limits

### Resource Limits

| Resource                        | Default Limit |
|---------------------------------|---------------|
| Knowledge Bases per Compartment | 5             |
| Data Sources per Knowledge Base | 10            |
| Agents per Compartment          | 5             |
| Endpoints per Agent             | 5             |






# Chatbot Demo using Object store
# Chatbot Demo using Oracle 23 ai
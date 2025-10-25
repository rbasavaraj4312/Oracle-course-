## Gen AI Agents

Gen AI Agents are AI systems designed to perform tasks **autonomously** by combining language models with **tools**, **memory**, and **structured decision-making**.

They can:

- Understand goals
- Plan actions
- Execute tasks using tools or APIs
- Learn and adapt over time

---

### Key Components of AI Agents

| Component        | Role                                                                           |
| ---------------- | ------------------------------------------------------------------------------ |
| **LLM**          | Brain of the agent; understands and generates language                         |
| **Tools / APIs** | Allows agent to perform real-world actions (search, DB queries, booking, etc.) |
| **Memory**       | Allows agent to store and recall past information                              |
| **Planner**      | Breaks tasks into smaller steps                                                |
| **Executor**     | Executes plans and monitors progress                                           |

---

### Why Agents?

- Moves from **reactive chatbots** → **proactive task performers**
- Capable of multi-step workflows
- More reliable than simple prompt-based outputs

---

### Example Use Cases

| Area                | Agent Task Example                              |
| ------------------- | ----------------------------------------------- |
| Travel              | Book bus tickets, track arrival, plan itinerary |
| Customer Support    | End-to-end issue resolution, follow-ups         |
| Business Automation | Email generation, CRM updates, analytics        |
| Education           | Smart tutoring, assignment assistance           |
| Healthcare          | Appointment booking, symptom triage             |
| DevOps              | Auto debugging, code deployment                 |

---

### Example Workflow (Bus Enquiry Agent)

**Goal:** Help user book a bus ticket.

Steps executed by agent:

1. Understand route: "Ballari to Chikmagalur"
2. Retrieve schedules using RAG
3. Compare timing and cost
4. Ask user for seat preference
5. Call booking API
6. Send ticket confirmation

This is not just answering a question; the agent **achieves a goal**.

---

### Enabling Technologies

- **LLMs** (OpenAI GPT, etc.)
- **RAG** for grounded information
- **Action tools** (Search APIs, Payments, Database)
- **Memory systems** (short + long-term)

---

## Gen AI Architecture

- **LLM** + **RAG** + **Memory** + **Planner** + **Executor**
- ![Gen AI Architecture](Images/Gen_AI_Architecture.png)

## Agents Concepts

- **Generative AI model**  
  A large language model trained on massive datasets that can understand and generate human-like text.

- **Agent**  
  An autonomous system built on top of an LLM that can:

  - Understand user goals
  - Take actions using tools or APIs
  - Access external knowledge
  - Provide grounded and accurate responses

- **Knowledge Base**  
  A vector-based storage system where embeddings of documents are stored for retrieval.  
  Enables grounding through RAG and reduces hallucinations.

- **Data Source and Data Store**

  - **Data Source**: Where the original raw data lives (e.g., PDFs, databases, websites).
  - **Data Store**: A processed and searchable version of this data inside the knowledge base.

- **Data Ingestion**  
  The pipeline that:

  1. Extracts data from a data source
  2. Splits into chunks
  3. Converts to embeddings
  4. Stores in the knowledge base  
     Makes data ready for retrieval during agent responses.

- **Session**  
  A single conversation instance with an agent.  
  It keeps track of the context, memory, and user interactions during that session.

- **Agent Endpoints**  
  External facing API or interface through which users interact with the agent (UI, chat window, REST API).

- **Trace**  
  The full record of how an agent processed a request:

  - Steps taken
  - Tools used
  - Retrieval queries  
    Used for debugging, monitoring, and improving the agent.

- **Citation**  
  References or evidence provided by the agent from the retrieved documents to support its answer.  
  Helps build trust and ensure factuality.

- **Content Moderation**  
  A built-in system to detect and block:
  - Harmful content
  - Sensitive/private data leaks
  - Offensive or policy-violating outputs  
    Ensures safety and compliance of the agent.

## Object Storage Guideline

- **Data Sources** : Data for Generative Al Agents must be uploaded as files to an Object Storage bucket.
- **Buckets** : Only one bucket is allowed per data source.
- **File Type & Size** : Only PDF and txt files are supported. Each file must be no larger than 100MB.
- **PDF Content** : Files can include images, charts, and reference tables but these must not exceed 8 MB.
- **Chart** : No special preparation is needed for charts, as long as they're two-dimensional with labeled axes.
- **Table** : Use reference tables with several rows and columns.
- **URLS** : All the hyperlinks present in the PDF documents are extracted and displayed as hyperlinks in the chat response.
- **Data Not Ready** : If your data isn't yet available, create an empty folder for the data source and populate it later.

## Gen AI Agent on OCI – Key Services and Steps

Oracle Cloud Infrastructure (OCI) provides a set of services that allow us to build **fully functional Gen AI Agents** with grounding, tool usage, and secure deployment.

---

### ⭐ Key OCI Services Involved

| Service                                      | Purpose                                                              |
| -------------------------------------------- | -------------------------------------------------------------------- |
| **OCI Generative AI**                        | Provides LLMs used by the agent for text generation and conversation |
| **Vector Store / OCI OpenSearch / Database** | Stores embeddings for knowledge grounding (RAG)                      |
| **OCI Data Integration / Functions**         | Ingests data and prepares it for the knowledge base                  |
| **OCI API Gateway**                          | Exposes the agent endpoint to applications or users                  |
| **OCI Logging & Monitoring**                 | Stores traces, debugging information, and performance metrics        |
| **OCI Content Management**                   | Moderates unsafe or disallowed responses                             |
| **IAM (Identity & Access Management)**       | Secure access control and authentication                             |

---

### 🔧 Terminology Used

| Term               | What it means in the agent workflow                        |
| ------------------ | ---------------------------------------------------------- |
| **Agent Endpoint** | The public interface to interact with the agent            |
| **Knowledge Base** | Vector DB of embeddings used for retrieval                 |
| **Data Source**    | Original data location like PDFs, DB tables, websites      |
| **Data Ingestion** | Extracting, chunking, embedding, and storing data          |
| **Tools**          | External functions the agent can call (APIs, calculations) |
| **Trace**          | Execution history of agent steps for observability         |
| **Citation**       | References retrieved to support generated answer           |
| **Session**        | Maintains continuity within a single conversation          |

---

### ✅ Steps to Create a Gen AI Agent in OCI

1. **Define the Agent**

   - Set instructions, personality, and behavior (preamble)
   - Configure content moderation and grounding preference

2. **Connect Data Sources**

   - Upload PDFs, web content, or database records

3. **Ingest Data**

   - Chunk text
   - Create embeddings
   - Store embeddings in Vector DB

4. **Configure Retrieval Logic**

   - Select top-k / top-p search strategy
   - Set relevance filters

5. **Add Tools (Optional)**

   - APIs like bus schedule lookup, ticket booking, payment status

6. **Deploy Agent Endpoint**

   - Agent becomes usable via web/app/API interface

7. **Monitor: Trace Insights**
   - Inspect retrieved documents
   - Validate citations
   - Improve grounding and accuracy

---

### 🎯 What This Enables

- Grounded answers using organization data
- Real-time tool usage (like checking live bus status)
- Secure and scalable interaction
- Explainable responses with citations

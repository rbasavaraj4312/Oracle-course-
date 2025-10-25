# OCI Gen AI Intergrations

## LangChain Components

- **LangChain** is a framework for developing applications powered by language models (LLMs).
- It provides components to build **chatbots, QA systems, agents, and other LLM-powered apps**.
- Common components used in building chatbots:
  - **LLMs** – text completion models
  - **Prompts** – templates or instructions for the model
  - **Memory** – stores conversation context or state
  - **Chains** – sequence of calls (LLM + other logic)
  - **Vector Stores** – store embeddings for semantic search
  - **Document Loaders** – load data from files, websites, PDFs, etc.

---

### 1️⃣ LLMs vs Chat Models

- **LLMs**: Pure text completion models.
  - Input: single string prompt
  - Output: string completion
- **Chat Models**: Specialized for conversations.
  - Input: list of chat messages
  - Output: AI message as response
- LangChain integrates both depending on the application.

---

### 2️⃣ LangChain Prompts

- Templates or instructions that guide model behavior.
- Types:
  - **Simple Prompt:** Single input string.  
    _Example:_ “Summarize this paragraph.”
  - **Few-shot Prompt:** Includes examples in the prompt to guide the model.  
    _Example:_ “Translate English to French. Example: Hello → Bonjour. Translate: Good morning → ?”
  - **Dynamic/Variable Prompt:** Fill in placeholders at runtime.  
    _Example:_ “Given the weather in {city}, generate a travel recommendation.”

---

### 3️⃣ LangChain Chains

- Chains allow **sequencing multiple steps** with LLMs and other logic.
- Types:
  - **Simple Chain:** One LLM call.
  - **Sequential Chain:** Multiple LLM calls in order.  
    _Example:_ Extract keywords → Generate summary → Suggest actions
  - **Router Chain:** Choose which LLM or chain to use based on input.
  - **Custom Chains:** Include LLM + external APIs or tools.

---

### 4️⃣ LangChain Memory

- Memory stores **conversation context or state** for multi-turn interactions.
- Types:
  - **Conversation Buffer:** Keeps all previous messages.
  - **Key-Value Memory:** Stores specific information for quick access.  
    _Example:_ User preferences, previous answers.
  - **Summary Memory:** Stores a summary of past interactions to save space.
- Memory allows chatbots to remember context between messages.

---

### 5️⃣ Prompt, Model, and Chain Integration

- **Integration workflow:**
  1. **Prompt** → guide the model what to do.
  2. **LLM/Chat Model** → process the prompt and generate output.
  3. **Chain** → organize multiple steps for complex tasks.
  4. **Memory** → keep track of relevant past data for context.
- Example (Bus Enquiry Bot):
  - Prompt: “Check Bus 102 status for user {name}.”
  - LLM/Chat Model: Generates status message.
  - Chain: Fetch bus schedule → check real-time location → format response.
  - Memory: Remembers user preferences (e.g., always show next bus from Stop 5).

---

> **Summary:**  
> LangChain components work together to build LLM-powered applications that are **structured, context-aware, and capable of multi-step reasoning**.

## RAG (Retrieval Augmented Generation)

- **RAG** (Retrieval Augmented Generation) is a technique for **enhancing LLMs with external knowledge**.

## RAG Pipeline

![RAG Pipeline](Images/RAG_Pipeline.png)

Retrieval-Augmented Generation (RAG) combines **document retrieval** with **language model generation** to improve accuracy and reduce hallucinations.

---

### 1️⃣ Document Loading

- Document Loaders fetch documents from various sources.
- Supported formats:
  - PDF, CSV, HTML, JSON, Markdown, Web pages
- Can load multiple documents from a directory at once.
- **Example:** Load all PDF bus schedules from `/data/bus_schedules/`.

---

### 2️⃣ Chunking

- Text Splitters divide documents into **smaller chunks** for processing.
- **Why chunking?**
  - Many LLMs have **maximum input size limits**.
  - Chunking allows processing large documents piece by piece.

---

### 3️⃣ Chunk Size

- Determines how large each chunk will be (number of characters or tokens).
- Large chunks → more context, may exceed model limits.
- Small chunks → fit model input, but may lose context.

---

### 4️⃣ Chunk Overlap

- Overlapping characters/tokens between adjacent chunks.
- **Purpose:** Preserves context across chunks for better retrieval.
- **Example:** Chunk 1 ends with “Bus 102 arrives at…”  
  Chunk 2 starts with “… Stop 5 at 10:30 AM.”

---

### 5️⃣ Splitting Method

- Default separators: `["\n\n", "\n", " ", ""]`
- Keeps paragraphs → sentences → words together as much as possible.
- **Goal:** Maintain semantic meaning and context in each chunk.

---

### 6️⃣ Read and Split Documents

- Load the document → split into chunks using the above method.
- Each chunk becomes an **independent unit** for retrieval.
- **Example:** Bus schedule PDF → split into 1000-token chunks with 100-token overlap.

---

### 7️⃣ Embeddings Capture Semantic Relationships

- **Embeddings** convert text into numerical vectors that **encode meaning**.
- Similar meaning → vectors close together in multi-dimensional space.
- Useful for finding semantically similar chunks.

---

### 8️⃣ Vector Embeddings

- Can represent:
  - Words, phrases, sentences, paragraphs, or full documents.
- Enables **semantic search**:
  - Query: “Next bus from Ballari to Chikmagalur”
  - Model retrieves chunks about relevant buses, even if exact words differ.

---

### 9️⃣ Store in Vector DB

- Chunks are stored as embeddings in a **vector database**.
- Popular options: FAISS, Pinecone, Weaviate.
- Allows **fast similarity search** based on cosine similarity or other metrics.

---

### 🔟 Retrieval Work

- Query → convert to embedding → search vector DB → retrieve most relevant chunks.
- Retrieved chunks are passed to the LLM as **context**.
- LLM generates output **grounded in retrieved documents**.
- **Example:**
  - User asks: “When does Bus 102 leave Stop 3?”
  - RAG retrieves the relevant chunk from schedule → LLM generates precise answer.

---

### 1️⃣1️⃣ Comparing Vectors - Embedding Distance

- After converting chunks and queries into embeddings, measure similarity using:
  1. **Dot Product**
     - Sum of element-wise multiplications.
     - Higher value → more similar.
     - Fast to compute; works if embeddings are normalized.
  2. **Cosine Similarity**
     - Measures **angle between two vectors**, ignoring magnitude.
     - Formula: `(A · B) / (||A|| * ||B||)`
     - Range: -1 → 1 (opposite → similar)
     - Focuses on semantic meaning, preferred for retrieval.
- **Example:**
  - Chunk embedding: `[0.1, 0.2, 0.3]`
  - Query embedding: `[0.1, 0.21, 0.29]`
  - Cosine similarity ≈ 0.999 → very similar meaning.

---

### 1️⃣2️⃣ Faster Search - Vector Indexes

- Linear search over embeddings is slow for large datasets.
- **Vector indexes** allow **efficient similarity search**.
- Common techniques:
  1. **FAISS (Facebook AI Similarity Search)** – millions of vectors, approximate nearest neighbor search.
  2. **HNSW (Hierarchical Navigable Small World)** – graph-based, fast large-scale search.
  3. **Annoy (Approximate Nearest Neighbors Oh Yeah)** – tree-based, memory-efficient.
- **Workflow:**
  1. Build vector index from all document embeddings.
  2. Query → embedding → search index.
  3. Retrieve top-k most similar chunks quickly.
- **Benefit:** Enables **real-time retrieval** for large document collections.

---

### Full RAG Pipeline Flow (Summary)

1. **Load documents** → PDFs, CSV, HTML, JSON, Markdown.
2. **Split into chunks** → respect chunk size and overlap.
3. **Generate embeddings** → numeric representation capturing semantic meaning.
4. **Store embeddings in vector DB** → FAISS, Pinecone, Weaviate.
5. **Query processing** → convert query to embedding → search vector index → retrieve chunks.
6. **LLM generation** → generate output grounded in retrieved documents.
7. **Return output** → accurate, context-aware response.

**Bus Enquiry Bot Example:**

- Query: “When does Bus 102 leave Stop 3?”
- Steps:
  1. Query embedding → search vector DB
  2. Retrieve relevant chunk (Bus 102 schedule)
  3. LLM generates answer: “Bus 102 leaves Stop 3 at 10:30 AM.”

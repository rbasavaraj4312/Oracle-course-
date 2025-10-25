# OCI Generative AI Services

## Objectives

- Pretrained foundations models
- Prompt Engineering and LLM customization
- Fine -tuning and inference
- Generative AI Security architecture.

## Chat models

- Tokens : Large language model understand "tokens" rather than characters
- one token can be a part of word, an entire word or punctuation.
  - a common words, such as Apple is a token
  - a word such as friendship is made up of 2 tokens : "friend" and "ship"
- Number of Tokens/Word depend on the complexity of the text.
  - Simple text: 1 token/word (Avg.)
  - Complex text (less common words): 2-3 tokens/word (Avg.)

### Chat models paramerters

1. Maximum output tokens : max number of tokens the model can generate
2. Preamble override : custom prompt
3. Temperature : controls the randomness of the output

#### Preamble Override

- **Preamble** refers to an initial context, set of instructions, or guiding system message provided to a chat model before the user interacts.
- It establishes behavior, tone, formatting rules, safety guidelines, and constraints for the model.
- Usually invisible to the user.
- **Optional**, unless explicitly required for a specific task or controlled behavior.
- If not defined by the user or application, the **default preamble** of the model is used.
- **Preamble override** occurs when:
  - A user supplies explicit system-level instructions
  - A developer injects a new top-level prompt
  - A fine-tuned version or domain-specific model replaces default behavior
- Often used for:
  - Role-playing agents (e.g., tutoring, assistants, customer support)
  - Safety or policy adjustments
  - Domain-specific reasoning (coding, medical, legal)
  - Personality customization
- In short: The preamble is the model’s rulebook. Overriding it rewrites the rules.

#### Temperature & Sampling Methods

- **Temperature** controls randomness in language generation.

  - Low temperature (e.g., 0.1–0.3):
    - More deterministic
    - Focused, factual, repetitive output
  - High temperature (e.g., 0.8–1.5):
    - More creative
    - Diverse word choices
    - Increased risk of hallucinations

- Temperature is often combined with **sampling techniques** that decide which next token to pick from the model’s probability distribution.

---

##### Top-K Sampling

- Model keeps only the **top K most probable tokens**.
- All others are discarded.
- Then sampling occurs only among those K tokens.
- Controls the **size of the candidate set**.
- Example:
  - K = 10 → only the 10 highest probability words are eligible.

---

##### Top-P Sampling (Nucleus Sampling)

- Instead of a fixed count of tokens, select the **smallest set of tokens** whose **cumulative probability ≥ P**.
- P is usually around 0.9.
- Candidate set adapts dynamically depending on probability distribution.
- More flexible than Top-K because it follows the "confidence" of the model.

---

- **Combined Strategy** : Many modern LLMs use **temperature + top-P** together for better quality and flexibility.

##### Comparison Table

| Method      | Controls                 | Adaptive? | Typical Effect                          |
| ----------- | ------------------------ | --------- | --------------------------------------- |
| Temperature | Randomness               | Yes       | More creativity or more precision       |
| Top-K       | Max number of candidates | No        | Limits extreme randomness               |
| Top-P       | Probability mass         | Yes       | Smooth balance of coherence + diversity |

---

### Example: Top-K vs Top-P

Suppose a model predicts these next-word probabilities:

| Token       | Probability |
| ----------- | ----------- |
| "cat"       | 0.40        |
| "dog"       | 0.30        |
| "pizza"     | 0.15        |
| "spaceship" | 0.10        |
| "banana"    | 0.05        |

---

#### Top-K (K = 2)

- Keep only the **top 2** most probable tokens:
  - { "cat", "dog" }
- All others are thrown out like expired yogurt.
- Sampling only happens between:
  - "cat" (0.40) and "dog" (0.30)

**Possible outputs**: “cat” or “dog”

---

#### Top-P (P = 0.80)

- Collect tokens until **cumulative probability ≥ 0.80**:
  - "cat" → 0.40
  - "dog" → 0.40 + 0.30 = 0.70
  - "pizza" → 0.70 + 0.15 = 0.85 ≥ 0.80 ✔
- So nucleus set includes:
  - { "cat", "dog", "pizza" }

**Possible outputs**: “cat” or “dog” or “pizza”

---

Quick intuition:

- **Top-K** fixes the number of options.
- **Top-P** adjusts based on how confident the model is.

> Top-K says, “Only the top students may enter.”  
> Top-P says, “Anyone until the confidence meter fills up to P.”

## Embedding Models

- **Embeddings** are numerical vector representations of text.
  - Text can be: a word, phrase, sentence, paragraph, or full document.
- These vectors capture **semantic meaning** so that computers can understand relationships between pieces of text.
  - Similar meanings → vectors close together
  - Different meanings → vectors far apart
- Embeddings enable machines to perform **similarity searches**, **clustering**, **classification**, and **knowledge retrieval** more effectively than using raw text.

  ***

  #### Word Embeddings

  - Represent individual **words** as vectors.
  - Capture semantic relationships like:
  - “apple” and “mango” → close in vector space
  - “apple” and “rocket” → far apart
  - Classic models:
  - **Word2Vec** (Skip-gram, CBOW)
  - **GloVe** (Global Vectors)
  - Famous property:
  - king − man + woman ≈ queen
  - Limitation:
  - Every word gets a **single fixed meaning**
    - “bank” (money) vs “bank” (river) treated the same.

  ***

  #### Contextual Embeddings

  - Improved version of word embeddings used in transformers.
  - Same word gets **different vectors** depending on sentence context.
  - Example:
  - “He sat by the **bank** of the river.”
  - “He deposited cash in the **bank**.”
  - Enabled by models like:
  - **BERT, RoBERTa, GPT, T5**
  - Much better for real-world language tasks.

  ***

  #### Sentence Embeddings

  - Encode full **sentences or paragraphs** into a single vector.
  - Capture:
  - Meaning
  - Structure
  - Intent
  - Useful for:
  - Semantic search
  - QA pair matching
  - Document clustering
  - Popular models:
  - **Sentence-BERT (SBERT)**
  - **Universal Sentence Encoder**

  Example:

  - “How do I reset my password?”
  - “I forgot my login credentials.”
    → High similarity score

  ***

  #### Semantic Similarity

  - Measure of **how close** two embeddings are in meaning.
  - Typically computed with **Cosine similarity**.
  - Values usually between:
  - 1 → Highly similar
  - 0 → No similarity
  - -1 → Opposite meanings (rare in practice)

  Used in:

  - Duplicate detection
  - FAQs and chatbot retrieval
  - Recommendation engines
  - Document similarity analytics

  ***

  #### Embeddings for RAG

  - Retrieval systems store embeddings in a **vector database**:
  - (FAISS, Pinecone, Weaviate)
  - Query → Convert to embedding → Find nearest neighbors
  - Retrieved context improves LLM accuracy and reduces hallucinations.

  ***

### Why Embeddings Matter

- Computers struggle with text in its raw form.
- Embeddings translate language into **math**, where operations like distance and direction can express:
  - Synonyms
  - Contextual similarity
  - Topic closeness
  - Sentiment patterns

Example intuition:

> The vector difference between “king” and “queen” is similar to the difference between “man” and “woman.”

---

### Common Uses of Embeddings

- Semantic search (find similar meaning documents)
- Recommendation systems
- Text classification (spam vs. not spam)
- Clustering articles or user messages
- Retrieval-Augmented Generation (RAG)
- Deduplication / plagiarism detection
- Named entity linking
- Question-answer matching

---

### Dimensionality of Embeddings

- Embeddings are vectors with a specific number of **dimensions**.
- Dimensionality = how many numerical values represent the meaning of the text.
- Common sizes:
  - Word2Vec: 100–300 dimensions
  - BERT-style embeddings: 768–1024 dimensions
  - Modern embedding models: up to 1536+ dimensions

Higher dimensions help capture more subtle meaning, context, grammar, and relationships.

---

#### Why not just 2 or 3 dimensions?

- Small dimensions cannot encode all the nuances of language.
- Real-world language relationships are **multi-facet**:
  - Topic
  - Tone
  - Sentiment
  - Context
  - Syntax
  - Entity relationships
- More dimensions → richer representation

> Think of meaning as a sculpture.  
> 2D is a doodle, 3D is a statue, 1000D is a whole art museum.

---

#### Trade-offs

| Higher Dimensions                | Lower Dimensions               |
| -------------------------------- | ------------------------------ |
| More accurate meaning            | Faster & cheaper computation   |
| Better semantic similarity       | Less expressive                |
| Good for complex tasks (RAG, QA) | Good for simple classification |

Real systems try to balance both.

---

#### Tiny Numerical Example

Text:

- “cat” → `[0.12, 0.88, 0.55, ...]` (768 numbers)
- “dog” → `[0.14, 0.86, 0.57, ...]`

Even if you cannot visualize 768D space, math can measure their closeness (cosine similarity).

---

### Dimensionality Reduction

Sometimes large embeddings are **compressed**, especially for:

- Mobile / edge deployment
- Faster vector search

Techniques:

- PCA (Principal Component Analysis)
- t-SNE (visualization)
- UMAP
- Distillation methods

These help maintain meaning while shrinking size.

---

**In short:**  
Dimensionality is the size of the “meaning fingerprint.”  
More dimensions = more detail about what the text truly means.

## Customize LLM with your data:

### Training LLMs from scratch with my data?

- **Cost** : Expensive, ~ $1M per 10B parameters to train.
- **Data** : A lot of data is needed: E.g., Meta's Llama-2 7B model was trained on 2 trillion tokens (1T tokens ~ 20M novels ~ 1B legal briefs). And you need a lot of annotated data.
- **Expertise** : Pretraining models is hard: requires a thorough understanding of model performance, how to monitor for it, detect and mitigate hardware failures, and understand the limitations of the model.

### We have three options :

1. In context learning / Few short prompting
   - User provides demonstrations in the prompt to teach the model how to perform certain tasks.
   - Popular techniques include Chain of Thought Prompting.
   - Main limitation: Model Context Length
2. Fine tuning a pretrained model

   - Optimize a model on a smaller domain-specific dataset.
   - Recommended when a pretrained model doesn't perform your task well or when you want to teach it something new.
   - Adapt to specific style and tone, and learn human preferences.
   - Benifits of fine-tuning:
     - Improve Model Performance on specific tasks
       - More effective mechanism of improving model performance than Prompt Engineering.
       - By customizing the model to domain-specific data, it can better understand and generate contextually relevant responses.
     - Improve Model Efficiency
       - Reduce the number of tokens needed for your model to perform well on your tasks.
       - Condense the expertise of a large model into a smaller, more efficient model.

3. RAG (Retrieval Augmented Generation)

- Language model is able to query enterprise knowledge bases (databases, wikis, vector databases, etc.) to provide grounded responses.
- RAGs do not require custom models.

---

![Customize LLM](Images/Customize_LLM.png)

> Summary:  
>  Prompt = “What to say now?”  
>  RAG = “Look up the latest info.”  
>  Fine-tune = “Know the rules.”  
>  Hybrid = “Do it all smartly.” [prompt + RAG + fine-tune]

## Fine-tuning and Inference

### 1️⃣ Fine-tuning

- Fine-tuning: Taking a pretrained model and training it further on **custom data**.
- Purpose: Adapt the model to specific tasks, domains, or styles.
  ![Fine-tuning and Inference](Images/Fine_Tuning_Process.png)
- **Types of Fine-tuning:**
  1. **Vanilla Fine-tuning**
     - Updates **all (or most) model weights**.
     - Pros: Maximum flexibility and adaptation.
     - Cons: High training cost, longer time, expensive inference.
  2. **T-Few (Parameter-efficient Fine-tuning)**
     - Adds a small set of layers (~0.01% of model size).
     - Updates **only these T-Few layers**, keeping the base model frozen.
     - Pros: Faster training, lower cost, still effective.
  3. **LoRA (Low-Rank Adaptation)**
     - Freezes the original model weights.
     - Adds **low-rank trainable matrices** in specific layers.
     - Only these matrices are updated.
     - Pros: Efficient, memory-friendly, keeps pretrained knowledge intact.

## ![T-Few Fine-tuning](Images/T_Few_tuning.png)

### 2️⃣ Inference

- Inference: Using a trained or fine-tuned model to make **predictions or generate outputs** based on new input.
- With LLMs:
  - Input new text.
  - Model generates responses **based on what it learned** during training/fine-tuning.
- Example (Bus Bot):
  - Fine-tuned model knows bus schedules and delay patterns.
  - Inference: “Is Bus 102 late today?” → Model generates alert.

---

### 3️⃣ Key Differences

| Aspect          | Fine-tuning                    | Inference                             |
| --------------- | ------------------------------ | ------------------------------------- |
| Purpose         | Adapt or specialize model      | Use model to predict/generate outputs |
| Updates weights | ✅ Yes                         | ❌ No                                 |
| Cost            | High (Vanilla) / Medium (PEFT) | Low                                   |
| Time            | Long (Vanilla) / Short (PEFT)  | Instant                               |
| Flexibility     | High                           | Fixed (depends on trained model)      |

---

### 4️⃣ Visual Analogy

- Vanilla Fine-tuning: Retraining the **whole orchestra**.
- T-Few / LoRA: Retraining **just a few key sections**.
- Inference: Orchestra performing live using trained knowledge.

---

> Summary:
> Fine-tuning = teach the model something new.  
> Inference = ask the model to use what it already knows.

## Understanding Fine-tuning Results

When fine-tuning a model, two key metrics are used to evaluate performance: **Accuracy** and **Loss**.

---

### 1️⃣ Accuracy

- Measures how many **predicted tokens match the annotated tokens** in the dataset.
- Range: 0 → 1 (or 0% → 100%)
- **Example:**
  - Dataset token sequence: `["Bus", "102", "is", "late"]`
  - Model output: `["Bus", "102", "is", "late"]`
    - All tokens match → Accuracy = 1.0 (100%)
  - Model output: `["Bus", "102", "is", "on", "time"]`
    - 3 out of 5 tokens match → Accuracy = 0.6 (60%)
- **Interpretation:** Higher accuracy → better alignment with training data.

---

### 2️⃣ Loss

- Measures **how wrong the model’s predictions are**.
- Lower loss = model generating outputs closer to the target.
- Loss = 0 → perfect predictions
- High loss → model is generating random or very different outputs
- Loss decreases as the model improves during training.
- **Example:**
  - Target: `["Bus", "102", "is", "late"]`
  - Model output: `["Bus", "102", "is", "on", "time"]`
    - Loss is calculated using a formula (e.g., cross-entropy) → higher value than if output was perfect.
  - Model output: `["Bus", "102", "is", "late"]`
    - Loss = 0

---

### 🔑 Key Points

- Accuracy tells you **how many predictions were correct**.
- Loss tells you **how far off the predictions were**.
- In practice:
  - High accuracy + low loss = good fine-tuning results.
  - Loss is more sensitive than accuracy because it considers the **confidence of predictions**, not just matches.

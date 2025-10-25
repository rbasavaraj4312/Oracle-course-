# Fundamentals of LLM :

## Objectives :

- Bassics of LLM
- Prompting techniques
- Trainning and decoding
- Dangers of LLMs based Technologies deployment.
- upcoming cutting edge technologies of LLMs

## What is LLM :

- A language model is a probabilistic model of text.
  - LLM architecture
  - Prompting and training
  - Decoding

## LLM Architecture :

#### Transformer Basics

- All large language models (LLMs) are built on the Transformer architecture.
- Transformers work using two main components: Encoders and Decoders.
- Each part processes text differently depending on the task (understanding vs. generating).

#### Encoder Models

- Goal: Understand text → turn it into embeddings (numerical meaning).
- How it works (flow):

  - Input text (e.g., “The cat sat on the mat”) is split into tokens (words or pieces).
  - Each token is converted into a vector using embeddings.
  - The encoder reads all tokens at once (using self-attention) to understand their context.
  - Output = a set of contextual embeddings that represent the meaning of the text.

- Used for:
  - Text classification (e.g., sentiment analysis)
  - Semantic search
  - Information retrieval
  - Sentence similarity

#### Decoder Models [GPT-3, GPT-4, ChatGPT]

- Goal: Generate text → predict the next word in a sequence.
- How it works (flow):

  - Takes a starting text prompt (e.g., “Once upon a time”).
  - Looks at all previous tokens and predicts the next token.
  - Adds the predicted word back into the input and repeats.

- Output = a sequence of generated text.
- Used for:

  - Text generation (stories, code, chat, etc.)
  - Autocompletion
  - Translation

#### Encoder - Decoder Models

- Goal: Combine both understanding and generation.
- How it works:

  - Encoder reads the input text and creates embeddings.
  - Decoder takes those embeddings and generates the output text.

- Used for:

  - Machine translation (e.g., English → French)
  - Summarization
  - Question answering

![Different tasks image](images/Encoder_decoder.png)

## Prompting and Prompt Engineering

- Prompt : The text provided to an LLM as input, sometimes containing instructions or context.
- Prompt Engineering : The art of crafting prompts to guide the LLM to produce the desired output.
- Challenges of Prompt Engineering is, Prompt engineering is challenging, often unintuitive, and not guaranteed to work, and can lead to hallucinations.

### In-context Learning and Few-shot Prompting

- **In-context learning** : conditioning (prompting) an LLM with instructions and or demonstrations of the task it is meant to complete

  - Meaning : You “teach” the model what to do within the prompt itself, without retraining it.
  - You give instructions or examples in the input — and the model learns from that context on the fly.
  - How it works : You condition the LLM with instructions or demonstrations of the task before asking for the real answer.

    > Task: Convert sentences to past tense.
    >
    > Example:
    >
    > Input: I eat an apple.  
    > Output: I ate an apple.
    >
    > Now you:
    >
    > Input: She goes to school.<br />
    > Output:

- **k-shot prompting** : explicitly providing k examples of the task in the prompt.

  - Meaning : A specific kind of in-context learning where you show k examples of the task.

    - k = 0 → Zero-shot (no examples, only instructions)
    - k = 1 → One-shot (one example)
    - k = few → Few-shot (a few examples)

    > Task: Identify if the review is Positive or Negative.
    >
    > Example 1: <br/>
    > Review: I love this phone!  
    > Label: Positive
    >
    > Example 2: <br/>
    > Review: The battery life is terrible.  
    > Label: Negative
    >
    > Example 3: <br/>
    > Review: Great camera and smooth performance.  
    > Label: Positive
    >
    > Now you:
    > Review: The screen keeps freezing.  
    > Label:

### Advanced Prompting Techniques

1. **Chain-of-Thought Prompting** : prompt the LLM to emit intermediate resasonings steps.

   - How It Works (Conceptually)

     - You modify your prompt to encourage step-by-step reasoning, like:

       ```
       “Let’s reason this step by step.”
       or
       “Explain your reasoning before giving the answer.”
       ```

       - his signals the model to generate intermediate reasoning tokens before the final output.

   > Example<br />
   > Without CoT Prompting: <br />
   > Q: What is 12 × 13?
   > A: 156

   > Example<br />
   > With Chain-of-Thought Prompting:<br />
   > Q: What is 12 × 13?<br />
   > A: Let's think step by step.<br />
   > 12 × 10 = 120<br />
   > 12 × 3 = 36<br />
   > 120 + 36 = 156<br />
   > So the answer is 156.<br />

   - Why It Matters :

     - It improves logical reasoning and multi-step problem solving (especially math, coding, logic puzzles, and data analysis).
     - The model performs better because it breaks the problem down step by step instead of jumping to a guess.
     - Helps users understand the reasoning process and debug errors when the answer is wrong.

   - Here, the model’s reasoning steps are part of the response — that’s the “chain of thought.”

2. **Least-to-most** : prompt the LLM to decompose the problem and solve, easy-first.

   - Least-to-Most prompting is a reasoning technique where you ask the model to decompose a complex problem into smaller, simpler subproblems — and then solve them in order, from easiest to hardest.
   - It’s like teaching the LLM to “build up” to the full solution, rather than jumping in all at once.
   - Why It Matters
     - Helps the model handle complex or multi-step reasoning tasks more accurately.
     - Reduces confusion by breaking large reasoning chains into manageable pieces.
     - Often improves accuracy and interpretability, especially in math, logic, and coding tasks.
   - How It Works (Conceptually)
     - Step 1: The model first identifies or creates a sequence of simpler subproblems.
     - Step 2: It solves each subproblem in order — each step building toward the full answer.
     - Step 3: Combines all intermediate results into the final solution.

   ```
   🧠 Example:
   Task: Count how many vowels are in words that start with a consonant in the sentence
        “Dogs and elephants are amazing.”

   Least-to-Most Approach:
       Simplify: Identify each word → [Dogs, and, elephants, are, amazing]
       Filter: Keep words starting with a consonant → [Dogs]
       Count vowels in ‘Dogs’ → 1
       Final answer: 1
       So, the model solves “least complex” subproblems (word splitting, filtering) before the “most complex” (vowel counting and aggregation).
   ```

3. **Step-Back** : prompt the LLM to identify hight level concepts pertinent to specific task.

- **Step-Back prompting** means asking the LLM to first **pause and think at a higher level** — to identify the **core concepts, principles, or goals** related to the task — before diving into detailed reasoning or solving.
- It helps the model gain a **broader perspective** on what the problem is _really about_.

- **Why It Matters** :

  - Encourages the model to reason at a **conceptual level** instead of jumping straight into details.
  - Reduces logical errors caused by tunnel vision or focusing on irrelevant specifics.
  - Leads to more **generalizable and structured answers**, especially for open-ended or abstract tasks.

- **How It Works (Conceptually)**

  1. **Ask the model to “step back”** and think about the _type_ of problem and relevant high-level ideas.
  2. Once the core concepts are identified, **proceed to solve** using those guiding principles.
  3. This ensures reasoning stays aligned with the task’s overall purpose.

- **Example**

  **Task:** Write efficient code to sort a large dataset.

  **Step-Back Prompting Approach:**

  1. _Step back:_ “What high-level concepts matter here?”  
     → Efficiency, time complexity, memory usage, algorithm choice.
  2. _Then solve:_ Apply an algorithm (e.g., merge sort or quicksort) guided by those concepts.

  So instead of jumping straight into coding, the model identifies the **key factors** driving the solution.

---

### ⚔️ **Difference vs. Other Prompting Methods**

| Aspect          | **Chain-of-Thought**      | **Least-to-Most**              | **Step-Back**                             |
| --------------- | ------------------------- | ------------------------------ | ----------------------------------------- |
| **Focus**       | Detailed reasoning steps  | Solving in order of complexity | Identifying high-level concepts           |
| **Goal**        | Transparency of reasoning | Manage complexity              | Improve conceptual understanding          |
| **When to Use** | Logical, sequential tasks | Multi-step or layered tasks    | Abstract, open-ended, or conceptual tasks |

---

### Issues with Prompting

- **Prompt injection (jailbreaking)** - to deliberately provide an LLM with input that attempts to cause it to ignore instructions, cause harm, or behave contrary to deployment expectations

## Training:

- Most affective way altering the parameters of the model to improve its performance on a specific task is by training the model on the task-specific data.
- Training the model on task-specific data can help the model better understand the task and generate more accurate and relevant responses.
- Prompting alone may be inappropriate when: training data exists, or domain adaption is required.
- Domain-adaptation : adapting a model (typically via training) to enhance its performance outside of the domain/subject-area it was trained on.
- Prompting can be used in conjunction with domain-adaptation to fine-tune the model for a specific task.
- Its expencive to train the model on the task-specific data.
- Training different styles:

  1. **Full Fine-tuning**
     - You update all model weights on a new dataset. You’re basically continuing the model’s training, but with supervised data (task-specific examples).
     - In short: full control, full cost, full risk.
     - If you do it wrong, you end up with a worse model than before.
  2. **Parameter-Efficient Tuning (Parameter Tuning)**

     - You only adjust some parameters (e.g., adapters, LoRA layers, prefix tokens), freezing the rest of the model.
     - In short: the smart, modern compromise.
     - If you’re not an org with serious compute, this is how you adapt models safely.

  3. **Soft Prompting**
     - You learn a small vector embedding (a “soft prompt”) that is prepended to the model’s input embeddings. The model itself stays frozen.
     - In short: lipstick on a powerful model — works well only if the foundation is already strong.
  4. **Continous pre-training**
     - Unsupervised training (next-token prediction) on a large corpus before fine-tuning. You’re continuing the model’s pretraining phase on domain-specific text.
     - In short: you’re “re-educating” the model’s worldview. Powerful, but expensive and risky if you don’t know what you’re doing.

  | Method                                | What Changes      | Data Needed            | Compute   | Risk                | Best Use Case                    |
  | ------------------------------------- | ----------------- | ---------------------- | --------- | ------------------- | -------------------------------- |
  | **Fine-tuning**                       | All weights       | Labeled (large)        | High      | Forgetting, overfit | Deep specialization              |
  | **Parameter Tuning (LoRA, Adapters)** | Few weights       | Labeled (small–medium) | Moderate  | Moderate            | Efficient domain/task adaptation |
  | **Soft Prompting**                    | Prompt embeddings | Small labeled          | Low       | Low–Moderate        | Quick lightweight tuning         |
  | **Continuous Pre-training**           | All weights       | Unlabeled (huge)       | Very High | Forgetting          | Domain knowledge acquisition     |

## Decoding :

- Decoding : the process of generating text with an LLM.
- Decoding happens iteratively, 1 token/word at a time.
- At each step of decoding, we use the distribution over vocabulary and select 1 word to emit.
- The word is appended to the input, the decoding process continues.
- The process ends when the model generates a stop token or when the maximum length is reached.
- The output is the generated text.
- Deterministic Decoding : the process of generating text with an LLM can be deterministic, meaning that the output is the same for the same input.
- Non deterministic Decoding : the process of generating text with an LLM can be non-deterministic, meaning that the output can differ from run to run.
- There is a important parameter to consider when using LLMs: the temperature.
- The temperature controls the randomness of the output.
- The higher the temperature, the more random the output.
- The lower the temperature, the more deterministic the output.
- Three different types of decoding :
  - **Greedy Decoding** : At each step, the model chooses the token with the highest probability. Deterministic.
  - **Nucleus Sampling** : is: At each step, the model samples from the smallest set of tokens whose cumulative probability exceeds a threshold p. Non-deterministic.
  - **Beam Search** : Instead of picking the single most likely token at each step (like greedy), beam search keeps track of the top k sequences (beams) at each step and expands them, ultimately selecting the sequence with the highest overall probability.

| Method           | Deterministic? | Key Feature                                                       |
| ---------------- | -------------- | ----------------------------------------------------------------- |
| Greedy Decoding  | Yes            | Picks highest-probability token at each step                      |
| Nucleus Sampling | No             | Randomly samples from top-p cumulative probability tokens         |
| Beam Search      | Yes            | Keeps top-k sequences and chooses the highest overall probability |

## Hallucinations:

- Generate text is non-factual and/or ungrounded.
- The model may hallucinate or generate content that is not present in the training data.
- Hallucinations occur when an AI produces responses that sound plausible yet are factually incorrect, logically impossible, or completely made up out of thin, electrically charged air.
- Types of Hallucinations
  - Factual Hallucination
    - The model states false information as if it were gospel truth.
    - Example: “Einstein invented pizza in 1905.”
  - Logical Hallucination
    - The output ignores reasoning or context.
    - Example: If you say “2 + 2 = ?” and the model replies “Blue elephants enjoy jazz.”
  - Prompt-induced Hallucination
    - The user’s incomplete or misleading query pushes the model into guessing.
    - Example: “Tell me about the country of Wakanda’s real politics.”
  - Retrieval Hallucination
    - When the model tries to reference sources that do not exist.
    - Example: “According to Professor Kumquat’s 1997 study…”
- ✅ Why Hallucinations Happen
  - AI predicts the next likely words, not the true words
  - It tries to fill gaps when data is missing or unclear
  - It tends to prioritize fluency over accuracy
  - Overconfidence is basically its favorite hobby
- ✅ How to Reduce Hallucinations
  - Provide clear, specific prompts
  - Ask the model to cite sources or verify facts
  - Break tasks into smaller, checkable steps
  - Use retrieval models integrated with real-time data
  - Encourage uncertainty statements when unsure:
    - “I’m not fully certain, but...”
    - “According to available information...”
- Grounded : generated text is grounded in a document if the document supports the text.

## LLM Applications:

### RAG: Retrieval Augmented Generation

- Primary used in QA, where the model has access to support documents for a query.
- Claimed to reduce hallucinations by grounding responses in retrieved facts.
- Multi-document QA via advanced reranking and decoding methods.
- Idea has gained a lot of traction.
  - Used in dialogue systems, QA, fact-checking, slot-filling, entity-linking.
  - Non-parametric: knowledge lives outside the model weights.
  - Same model can answer questions about any new corpus as long as documents are provided.
- Helpful for applications requiring continuously updated knowledge.

---

### Code Models

- Used in code generation and code completion.
- Capable of producing semantically meaningful and syntactically correct code.
- Trained on large source code repositories and developer comments/docstrings.
- Examples:
  - GitHub Copilot
  - Codex
  - Code Llama
- Common capabilities:
  - Completing partially written functions
  - Synthesizing programs from descriptions
  - Suggesting bug fixes
  - Generating tests and documentation
- Largely successful in real usage:
  - Over 85% of Copilot users report increased productivity.
- Strong match between training data (code + comments) and real tasks (write code + comments).
- Code has structure and syntax rules, which makes learning easier for models.

---

### Multi-Modal Models

- Models trained on multiple modalities such as text, images, audio, and video.
- Architectures vary:
  - Autoregressive generative models (e.g., DALL-E)
  - Diffusion-based models (e.g., Stable Diffusion)
- Diffusion models generate complex outputs simultaneously rather than token-by-token.
- Hard to directly apply diffusion models to text because text is discrete/categorical.
- Capable of:
  - Text-to-image generation
  - Image-to-text captioning
  - Audio and video generation
  - Visual question answering
- Recent advances include retrieval augmentation for better factual consistency.

---

### Language Agents

- A growing research area where LLMs operate as autonomous agents.
- Key abilities:
  - Create plans and perform multi-step reasoning
  - Take actions based on environment feedback
  - Use external tools and APIs
- Notable techniques and frameworks:
  - **ReAct**:
    - LLM alternates between reasoning ("thoughts") and actions.
  - **Toolformer**:
    - Training method where placeholder text is replaced with actual tool/API calls.
  - **Bootstrapped Reasoning**:
    - LLM generates intermediate reasoning steps which become training data to improve future reasoning.

---

### Summary Table

| Application Type   | Key Strength          | Typical Use Cases          |
| ------------------ | --------------------- | -------------------------- |
| RAG                | Grounded knowledge    | Enterprise QA, search      |
| Code Models        | Logic + structure     | IDE assistants, debugging  |
| Multi-Modal Models | Sensory understanding | Creative AI, accessibility |
| Language Agents    | Autonomous action     | Automation, robotics       |

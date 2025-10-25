# Generative AI and LLM Foundations :

### Objectives :

- LLM
- Tranformers
- Prompt Engineering
- Fine tuning

## Generative AI :

- **what is AI?**
  - AI is the ability of machine learnings to imitate human intelligence.
  - Machine learning is a subset of AI where algorithms are used to learn from past data, and predict outcome on new data, or to identify trends from the past data.
- A type of AI that can create new content.
- Models that can create a wide range of outputs such as text, images, videos, and audio.
- Subset of Deep Learning where the models are trained to generate output on their own.

### How does Generative AI work?

- AI models are trained on large datasets of text and images.
- Learns the underlying patterns in a given data set and uses that knowledge to create new data that shares those patterns.

### Types of Generative AI Models :

- 2 main types of Generative AI models :
  - Text based [text, code, dialoude, articles, etc.]
  - Multimodel based [images, videos, audio, etc.]

### Applications :

- Image and video generation
- Creative content generation
- data augmentation and synthetic
- Medical image and drug discovery
- Natural language processing

## Large Lanuage Models (LLMs) :

- A language model is a probabistic model of text.
- Features :
  - Based on Deep Learning architecture (Transformer)
  - Enhanced contextual understanding.
  - Natural language understanding and processing tasks.
  - Trained on vast language data to recognise patterns.
  - Scaled to hunderds of millions to billions of parameters.

### Model size and Parameters:

- Parameters : adjustable weights in the models's neural network.
- Model size : memory required to store the models's parameters.
- Model size is directly proportional to the number of parameters.
- Model with large number of parameters has more capacity to learn complex patterns in the data.

## Transformers :

### Understanding language for machines can be tricky :

> "Jane threw the ball and her dog followed it."

- From above sentence the human can understand, where "it" refers to "ball"
- How do machines understand this sentence?- Here we use RNN(Recurrent Neural Network) to understand the sentence. RNNs have a feedback loop, as we saw in the previous chapter, that allows information to persist across different time steps, making them well-suited for tasks involving sequence of data or sequence of text.
- But RNN are slow and expensive to train. Because RNN can process one word at a time, they are limited to processing short sequences of text. So we use Transformers.
- Transformers can look at all the words in the sentence at once, and can process longer sequences of text more quickly than RNNs.

- There is also one topics called **Attention mechanism : adds context to the text**, so that the model can better understand the meaning of the sentence.
- Transformer architecture uses self-attention and cross-attention to capture the context of the sentence and to make predictions.
- Transformer doesn't just look at "it" but also "Pays attention" to all other words.
- The model can figure out "it" likely refers to the "ball".

  Transformers they are basically :

  - **Type of deep learning**.
  - **Self attention** : determining the relevance and importance of each word.
  - **Encoder and Decoder** : the transformer architecture basically has two submodules, an encoder and a decoder. The encoder module processes the input text and encodes into a series of numerical representations, also referred to as **vectors** that capture the contextual information of the input. And then the decoder module takes these encoded vectors and generates the output text.

## Encoder - Decoder :

- The Transformer models have two main parts : the encoder and the decoder.
- The encoder encodes the input text into a sequence of embeddings that capture the contextual information of the input text.
- Encoder reads the input text, encodes it into embeddings that capture meaning of the input text(using attention mechanism).
- Then, the decoder uses these embeddings to generate the output text.

#### Tokens :

- LLM models only understand "tokens" rather than sentences.
- One token can be a part of a word, an entire word or punctuation.
  - A commom word such as "apple" is a token.
  - A word such as "friendship" is made up of 2 tokens : "friend" and "ship".
- Number of tokens/word depend on the complexity of the text
- **Tokenization** : process of converting text into a sequence of tokens.
- Simply breaking the sentence into words/tokens.

#### Embeddings(vector representations) :

- Embeddings are a way to represent words in a vector space.
- Embeddings are numberical representations of a piece of text converted to number sequence.
- A piece of text could be a word, phrase, sentence, paragraph or one or more paragraphs.
- Embeddings make it easy for computers to understand the relationship b/w piece of text.
- Tokens are converted into embeddings, by the encoder.

#### Transformers model types:

- Encoder only :
- Decoder only :
- Encoder-Decoder :

## Prompt Engineering :

- Prompt : The input or intial text provided to the model.
- Prompt engineering : the process of creatively refining account for the purpose of extracting a particular style of response.

## Customize LLM's with your data :

- RAG (Retrieval Augmented Generation) : Retrieves information from a external knowledge base and then uses it to generate a response.
- LLM fine-tuning : Fine-tuning a pre-trained LLM on specific tasks.

### Fine tuning benefits :

- Improve model performance on specific tasks.
  - More effective mechanism of improving modern performance than prompt engineering.
  - By customising model to the domain specific data, it can better understand and generate contextually relevant responses.
- Improve model efficiency
  - Reduce the number of total needed for your model to perform well on your task.
  - Condense, the expertise of a large model into smaller, more efficient model.

![Customize LLM](images/Customize_LLM.png)

# AI Foundations :

## Objectives :

- Explain AI concepts
- Describe common AI domains and tasks
- Difference between AI and ML and DL

## What is AI?

- **Ability of machines to mimic the congnitive abailites and problem-solving capabilities of human intelligence.**
- Human Intelligence :
  - Learn new skills through observation
  - Things abstractly and reason
  - Communicate using a language and non-verbal cues
  - Handles complex situation in real time
  - Plans short and long-term
  - Create art, music, and inventions
- If we can replicate any of above capabilities in machines, that is **Artificial General Intelligence (AGI)**.
- When we apply AI to solve problems with specific, narrow objects, we call it **Artificial Intelligence(AI)**.
- Examples :
  - Classfying images
  - Spam mail classification
  - Writing computer lanuage code
  - Predicting old car price

### AI Termininology :

- ML : Machine Learning
- DL : Deep Learning
- DS : Data Science

### Why do we need AI?

- Automation of routine tasks
- Decision making
- Creative support

### AI Domains and Examples :

- Language translation
- Image classification
- Text to speech
- Cross-sell Product recommendation
- Detect fraudulent transactions
- Detect fake news
- Detect spam mail
- Self driving cars
- Weather forecasting
- Generate image from text

---

## AI - Tasks and Data :

Commonly used AI domains :
 - Lanuage 
 - Audio and speech
 - Vision

#### Language :
- Text related AI tasks
    - Detect language
    - Extract entities in a text
    - Extract key phrases
    - Understand sentiment of a text
    - Classify text based on context
    - Translate text
- Generative AI tasks
    - create story, poem, etc.
    - summarise text
    - answer questions
    - generate image captions
    - complete text
    - convert text to speech

> Text as Data : 
> - text as input 
> - Inherently sequential
> - Multiple words (Tokenization)
> - Varying sentence lengths (Padding)
> - Similar words (Embeddings)

> Language AI models:
> - AI models that are designed to understand, processes and generate natural language
>   - Recurrent Neural Networks (RNNs) : process, data sequence and store hidden states
>   - long short-term memory (LSTM) : processes, data sequentially, and can retain the context better through use of gates.
>   - Transformers : processes, data in parallel use concept of self attention to better understand the context.

#### Audio and Speech :
- Speech related AI tasks
    - Speech to text
    - Text to speech
    - speech recognition
    - Perform voice conversion
    - recognise speech emotions
- Generative AI tasks
    - Music compostion
    - Speech synthesis 

> Audio and speech AI models:
> - AI models are designed to process and understand audio data, including spoken language. 
> - Common audio AI models include: 
>   - recurrent neural networks, 
>   - long short-term memory, 
>   - transformers, 
>   - variational autoencoders, 
>   - waveform models, and 
>   - Siamese networks.

#### Vision :
- Image related AI tasks
    - classify image
    - identify objects in an image
    - identify boundaries in an image
    - extract text in an image
    - Count objects in an image
- Generative AI tasks
    - create image from text
    - generate image of specific style
    - generate high resolution images
    - repair, damaged images
    - perform image to image translation
    - get 3D views from 2D sketchers

> Vision AI models:
> - AI models are designed to process and understand visual data, such as images, videos, and 3D models. 
> - Common vision AI models include: 
>   - convolutional neural networks, 
>   - YOLO (you only look once),
>   - generative adversarial networks (GANs),

#### Other AI tasks:
- Anomaly detection
- Recommendations
- Forecasting ....

## AI vs ML vs DL:
- AI : Ability to mimic human intelligence
- ML : algorithms learn from past data and predict outcomes on new data or to identify trends from past data
- DL : algorithms learn from complex data using neural networks and predict outcomes or generate a new data

### Machine Learning :
- **Machine Learning (ML) is a subset of AI that focuses on algorithms that learn from data and make predictions or decisions based on it.**
- supervised learning : extracting rules from data (labeled data)
- unsupervised machine learning : extracting trends from data (unlabeled data)
- reinforcement learning : solving task by trial and error 

#### Supervised Learning - Learning from labeled data:
- **Supervised learning is a type of machine learning where the goal is to predict the outcome of a given input.**
- The model is trained on a dataset of labeled examples, where each example is a pair of input and output values.
- Examples : 
  - Spam mail classification
  - Image classification
  - Sentiment analysis
- Algorithms : 
  - Linear Regression
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - Support Vector Machine

#### Unsupervised Learning - Learning from unlabeled data:
- **Unsupervised learning is a type of machine learning where the goal is to discover patterns and relationships in data without any predefined labels.**
- The model is trained on a dataset of unlabeled examples and learns to identify patterns and relationships within the data.
- Examples : 
  - Clustering
  - Anomaly detection
  - Dimensionality reduction
- Algorithms : 
  - K-means clustering
  - DBSCAN (Density-based spatial clustering of applications with noise)
  - PCA (Principal Component Analysis)
  - t-SNE (t-distributed Stochastic Neighbor Embedding)

#### Reinforcement Learning - Learning by trial and error:
- **Reinforcement learning is a type of machine learning where the goal is to learn how to make decisions in an environment by interacting with it.**
- The model learns to make decisions based on the rewards it receives from the environment.
- Examples : 
  - Game playing
  - Robot navigation
  - Self-driving cars
- Algorithms : 
  - Q-learning
  - Deep Q-learning

### Deep Learning :
- **Deep learning is a subset of machine learning that uses neural networks with multiple layers to learn from data.**
- It is a type of machine learning that focuses on training neural networks with multiple layers, allowing them to automatically learn and extract, complex features and rules from data.
- Example : 
  - Image classification [ data does not speak -> can you identify an image is a cat or a dog by looking at one pixel? -> can we write rules to identify a cat or dog in image? ]
- Algorithms :
  - Convolutional Neural Networks (CNNs)
  - Recurrent Neural Networks (RNNs)
  - Generative Adversarial Networks (GANs)
  - Autoencoders

#### Neural Networks :
- made up of interconnected notes or neurons in a layered structure that resembles the human brain.
- Each layer performs a specific task and passes its output to the next layer.
- function approximation is an technique for estimating an unknown underlying function, using historical observations from the domain.


### Generative AI :
- **Generative AI (GAI) is a type of AI that uses machine learning and deep learning to generate new data or content.**
- 
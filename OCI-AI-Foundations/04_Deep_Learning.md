# Deep Learning :

### Objectives :

- Explain Deep Learning Concepts
- Desccribe how CNN works
- Provide an overview of Sequence Models

## What is Deep Learning?

- **A subset of Machine Learning that focuses on training Artificial Neural Networks (ANNs) with multiple layers.**
- Allows them to automatically learn and extract intricate representations from data.
- Example : Handwritten digit recognition (ANNs with multiple layers).

### Why do we need Deep Learning?

- ML needs us to specify features.
- DL extracts features frm raw and complex data.
- Internal representation of data is built using extracted features.
- DL algorithm allow parallel processing of data.
- DL can handle large datasets.
- That leads to better scalibitiy and faster performance.

### Select the right Deep Learning Alogorithm :

- Images and Videos : Convolutional Neural Networks (CNNs)
- Sequential, Time Series and Natural Language Processing :
  - Transformers.
  - Recurrent Neural Networks (RNNs)
  - Long Short-Term Memory (LSTM)
- Images, Text, Audio Generation :
  - Transformers.
  - Generative Adversarial Networks (GANs)
  - Diffusion Models.

### What is ANN?

- Inspired by human brain.
- Consists of interconnected nodes called neurons.
- Each neuron receives input from other neurons and passes its output to the next layer.
- Each layer is a representation of the data.
- The output of one layer is the input to the next layer.

### Building Blocks of ANN :

- Input layer
- Hidden layer
- Output layer
- Neurons : Computational unit from an input and produces an output.
- Weights : Determines the strengh of connection b/w neurons.
- Activation function : Works on the weighted sum of inputs toa neuron and produces an output.
- Bias : Additional input to a neuron that allows certain degree of flexibility.

### Network Architecture of Handwitten character recognition :

- the handwritten digits get converted into images of 28\*28 pixels.
- the output layer has a 10 neurons to represent the 10 digits from 0 to 9.
- there are two hidden layers of neurons, each contains 16 neurons.
- Layers are used for identifying the shapes, the make up a handwritten digit

### How do we train the ANN?

- Using Backpropogation algorithm.

### Backpropogation Algorithm :

- There are four steps repeated in the backpropogation algorithm :
  - Guess and compare
  - Measure error
  - Adjust the guess
  - Update the weights

## Deep Learning - sequence models :

- input data is in the form of sequences. The goal is to find the patterns and make predictions.
- Example : NLP, Speech recognition, Music generation, sign language translation.

### RNN - Recurrent Neural Network :

- handles with sequential data
- allows information to persist using feedback loop.
- maintain a hidden state or memory.
- Capture the dependencies like patterns and relationships.

### Types of RNN Architectures :

- One to One : Standard non-sequential data like FNN.
- One to Many : Music generation or sequence generation.
- Many to One : sentiment analysis based on reviews.
- Many to Many : Machine translation and named entity recognisation.

### What is LSTM(Long Short-Term Memory) ?

- works by using a specialised memory cell and gating mechanisms to capture long-term dependency and sequential data
- Working :
  - Input Processing.
  - previous Memory
  - Gating mechanism : input gate, forget gate, output gate
  - Update Memory
  - Output Generation.

## Deep Learning models :

- **FeedForward Neural Network (FNN)** : This is also called as Multilayer Perceptron, as MLP, and is the simplest form of neural networks
- **Recurrent Neural Network (RNN)** : RNN are designed to handle sequential data such as time-series data or natural language.
- **Convolutional Neural Network (CNN)** : This can automatically detect and learn local patterns and features in images and videos.
- **Autoencoders** : are unsupervised learning models used for feature extraction and dimensionality reduction and is commonly employed in data compression and anomaly detection
- **Long Short-Term Memory (LSTM)** :LSTM is a specialized RNN variant designed to handle long-term dependencies in sequential data.
- **Generative Adversarial Networks (GANs)** : This is a powerful deep learning model which is used for generating realistic synthetic data such as images, audio, and text.
- **Transformers** : Transformers are a type of deep learning model that is used for natural language processing tasks such as machine translation, text summarization, and question answering.

## Convolutional Neural Network (CNN) :

- type of deep learning model designed for processing grid like data
- is used for image classification, object detection, and image segmentation
- reduce this image into an easier to process form
- **CNN layers :**
  - **Input layer** : except 3D images with height with thunder depth representing RGB colour channels
  - **Feature extracting layers** : repeating patterns of convolution layer with ReLu activation function and cooling layer.
  - **Classification layers** - fully connected output layer where classification occur occurs.

### Limitations of CNN :

- requires large amounts of training data and computations.
- overfitting - Happens with limited training data.
- Interpretability - CNNs are black box models.
- Sensitivity to small changes in input data.

### Applications of CNN :

- Image classification
- Object detection
- Image segmentation
- Feature extraction
- Face recognition
- Medical image analysis
- Autonomous driving
- Remote sensing

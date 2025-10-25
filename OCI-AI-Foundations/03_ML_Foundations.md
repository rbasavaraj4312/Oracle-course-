# Machine Learning Foundations

## Objectives :

- Explain ML and its different flavors
- Describe how supervised works
- Explain Linear regression and classification
- Explain unsupervised lerning
- Describe how Reniforcement Learning works

## Machine Learning :

- **A Subset of artificial intelligence that focuses on creating computer systems that can learn and improve from experience**
- **Machine learning is a field of study that gives computers the ability to learn without being explicitly programmed.**
- **Powered by algorithms that incorporate intelligent into machines**

Training[Learning new capabilities from existing data] -> Inference(Trained Model) [Applying this capability to new data]

### Supervised Learning :

- uses labeled data
- Example : Spam mail classification, Disease prediction, Credict scoring, Weather forecast, Stock price prediction.
- Algorithms : Linear Regression, Logistic Regression, Decision Tree, Random Forest, Support Vector Machine
- Supervised learning is a type of machine learning where the goal is to predict the outcome of a given input.

### Unsupervised Learning :

- uses unlabeled data
- Example: Customers segmentation, Anomaly detection, Dimensionality reduction, Clustering
- Algorithms : K-means clustering, DBSCAN (Density-based spatial clustering of applications with noise), PCA (Principal Component Analysis), t-SNE (t-distributed Stochastic Neighbor Embedding)
- Unsupervised learning is a type of machine learning where the goal is to discover patterns and relationships in data without any predefined labels.

### Reinforcement Learning :

- Examples : Automated robots, Automated cars, video games
- Algorithms : Q-learning, Deep Q-learning

## Supervised Learning - Linear Regression and Classification :

- Model that learn from labeled data.
- Supervised is similar, where teacher teaching student and learns from data of mapping from input to output.
- Classification [Classify based on the output label whether it is continuous/categorical] :
  - Regression : Predicting a continuous value
  - Classification : Predicting a discrete value

### Regression [exaplme : House price prediction -> Linear Regression] :

- have continuous output with labels.
- There are 2 terminologies : Independent Variable and Dependent Variable
- Independent Variable : Basically input
- Dependent Variable : Basically output
  > **y = m \* x + c** / **f(y) = x**
- In this example : house size is the independent variable and house price is the dependent variable.
- Regression is used to predict continuous values.
- Linear Regression is a type of regression where the relationship between the independent variable and the dependent variable is linear.
- We scatter plot the points in the graph and draw a line through them to predict the output.
- We find best fit line using least square method to minimize the error.
- we can adjust the line passing through the data points to minimize the error, or else we can arrange line by changing the slope and bias.
- Loss is a number indicating how far the predicted value is from the actual value.
- Loss is measured by the sum of the squared differences between the predicted values and the actual values, which is to minimum then it is best model.

### Classification [example : -> Logistic Regression] :

- have categorical output with labels.
- There are further classified into 2 types :
  - Binary classification : 2 classes (spam or not spam)
  - Multi-class classification : more than 2 classes (pos, neg, neutral)
- A supervised ML technique used to categorise or assign data points into predicted classes based on their features or attributes.
- Logistic Regression helps in predicting something is True or False insted of predictinf something countinuous such as the house prices.
- Logistic regression uses sigmoid function to map the output to a probability between 0 and 1.
- A model built with using Logistic Regression can be used for classification.
- The function gives more than 0.5 then it is True and if less than 0.5 then it is False.
- Like student PASS or FAIL based on Hours of study. If hours of study is more than 0.5 then it is PASS else it is FAIL. Like PASS/FAIl is like 0/1 binary classification.

## Unsupervised Learning :

- uses unlabeled data
- Algorithms learn the patters in the data and group similar data items.
- Classified into 2 types, based on the task there are doing :
  - Clustering : Grouping of data points based on similarity.
  - Anomaly detection : Detecting data points that deviate from the normal pattern.
- Example :

  - Recommendation system,
  - Customer segmentation
  - Anomaly detection [card fraud detection, network intrusion detection, network traffic anomaly detection]

  #### Steps in unsupervised learning :

  1. Prepare the data - Remove missing data, normalize the data, and perform feature scaling.
  2. Create similarity matrix - Choose a similarity matrix based on nature of data and clustering algorithm used.
  3. Run clustering algorithm - use the chosen similarity metrics to cluster the data. (based on density/distance/similarity)
  4. Interpret results and adjust clustering - check the quality of your clustering output by verifying against expectations interatively.

### Clustering :

- Clustring is the grouping of similar data items.
- Data items are more similar within a clusetr than the items outside it.

### Anomaly detection :

- Anomaly detection is the detection of data points that deviate from the normal pattern.
- Example : Credit card fraud detection, Network intrusion detection, Network traffic anomaly detection.

## Reinforcement Learning :

- A type of mission learning that enables an agent to learn from its interactions with the environment.
- Receives feedback in the form of reports of penalties without any labour data data set.
- Rewards are given based on the performance of the agent.

### Terminology in RL :

- **Agent** : Interact with environment, take actions learn from feedback.
- **Environment** : External system, which the agent interacts.
- **State** : representing the current situation of the environment at a particular time.
- **Action** : Decision made by the agent to interact with the environment.
- **Reward** : Positive or negative feedback given to the agent by the environment.
- **Policy** : Decision making process of the agent.

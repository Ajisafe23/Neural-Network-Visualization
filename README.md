# Neural-Network-Visualization
Practical exploration of how neural networks learn, adapt, and improve through layers, neurons, weights, and optimization techniques.

## Overview
This project explores the structure and behavior of neural networks using the TensorFlow Neural Network Playground. The goal of this exploration was to better understand how different neural network components work together during model training and how changes in parameters such as hidden layers, noise levels, activation functions, and optimization settings affect the performance of a model.
Through experimentation with different datasets and neural network configurations, I observed how neural networks learn patterns from data and improve prediction accuracy over time. This framework also provides a simplified visual explanation of the major components that make up a neural network

## Neural Network Architecture Flow
 
Input Data → Input Layer → Hidden Layers → Output Layer → Prediction Result



## Simple Neural Network Flow Description
1.	Input data enters the neural network.
2.	The input layer receives the data.
3.	Hidden layers process the information through neurons.
4.	Weights adjust the importance of connections.
5.	Activation functions determine whether neurons activate.
6.	Predictions are generated at the output layer.
7.	Loss functions measure prediction errors.
8.	Optimization algorithms adjust weights to reduce errors.
9.	The process repeats until the model improves.

## Key Neural Network Components
**1. Layers**
Layers are groups of neurons that process information at different stages within the neural network.
**Types of Layers**
 <img width="1014" height="527" alt="image" src="https://github.com/user-attachments/assets/e51ea70d-308a-4e59-ac0c-a2c7c6aa409d" />
 
 **Observation**
Increasing the number of hidden layers generally improved the model’s ability to recognize more complex patterns, but it also increased training complexity and sometimes caused slower convergence.

**2. Neurons**
Neurons are the basic processing units inside a neural network. Each neuron receives input values, performs calculations, and produces an output.
**How Neurons Work**
 <img width="975" height="442" alt="image" src="https://github.com/user-attachments/assets/e4d03950-c5f7-4e08-b289-4fd1ffc091d7" />

**Observation**
Adding more neurons improved prediction boundaries in more complex datasets such as spiral and circular datasets.

**3. Weights**
Weights determine how strongly input values influence neuron outputs. During training, weights continuously change as the model learns.

**Purpose of Weights**
<img width="975" height="436" alt="image" src="https://github.com/user-attachments/assets/8450abea-82ea-465c-9a1e-731df3beb6d9" />

**Observation**
Poorly adjusted weights produced inaccurate classifications early in training, while optimized weights gradually improved the separation between classes.

**4. Activation Functions**
Activation functions determine whether neurons should activate and pass information to the next layer.
**Common Activation Functions**
<img width="975" height="431" alt="image" src="https://github.com/user-attachments/assets/df36fb06-49c7-4510-b0cc-42af86ae0ca9" />

**Observation**
ReLU and Tanh generally produced faster and cleaner learning patterns compared to Linear activation in more complex datasets.

**5. Loss Functions**
Loss functions measure how far predictions are from the correct answers.
**Purpose of Loss Functions**
<img width="975" height="473" alt="image" src="https://github.com/user-attachments/assets/9adb5b2f-1ac6-493d-9532-e43d5aacfa14" />

**Observation**
Higher loss values usually indicated poor predictions, while decreasing loss values showed that the model was learning successfully.

**6. Optimization Algorithms**
Optimization algorithms improve neural network performance by adjusting weights to minimize errors.
**Purpose of Optimization**
<img width="975" height="428" alt="image" src="https://github.com/user-attachments/assets/7b55171c-a5d8-4ba8-b260-d5dc4f963a94" />

**Observation**
Changing learning rates significantly impacted training behavior. Very high learning rates caused unstable learning while lower rates produced smoother convergence.


## Importance of Visualizing Neural Networks
Visualizing neural networks helped me better understand what is actually happening behind the scenes during model training. Instead of only reading about concepts like neurons, layers, weights, and activation functions, I was able to see how they interact together in real time as the model learns patterns from the data. Watching the training process visually made the overall structure of neural networks feel much easier to understand and less intimidating.
Key Insights Gained
•	Neural networks improve predictions by continuously adjusting weights during training. 
•	Hidden layers play a major role in recognizing more complex patterns within datasets. 
•	Activation functions greatly affect how the model learns nonlinear relationships. 
•	Adding noise to datasets can reduce model accuracy and make classification more difficult. 
•	Optimization settings such as learning rate strongly influence training stability and performance. 
•	Visualization tools like TensorFlow Playground make deep learning concepts easier to understand from a practical perspective rather than only theory. 

## Research Notes and Brainstorming

Using the TensorFlow Neural Network Playground honestly made neural networks feel much more understandable to me. Before this, most of the concepts felt very theoretical, but actually seeing how the network responds when adjusting layers, neurons, activation functions, and noise levels made the learning process feel more realistic and interactive.
One thing that stood out to me was how sensitive neural networks can be to small changes. Sometimes simply changing the number of hidden layers or adjusting the learning rate completely changed how well the model performed. I also noticed that simpler datasets trained very quickly, while more complicated datasets like the spiral pattern required deeper layers and more tuning before the model could properly classify the data.
Adding noise to the datasets was also interesting because it showed how messy real-world data can impact prediction accuracy and overall model performance. That part helped me better understand why model optimization and proper tuning are important in machine learning.
Overall, this exploration gave me a much clearer understanding of how neural networks learn, adapt, and improve through continuous training. It also made deep learning concepts feel less abstract and more practical from a real-world perspective.

## Self Practice
Go to the [Neural Network Playground](https://playground.tensorflow.org/#activation=tanh&batchSize=13&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=50&networkShape=3,2&seed=0.43708&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=regression&initZero=false&hideText=false) and practice training your own model using a neural network. Try different data types, levels of noise, sorting features, and neuron layers to see how they impact the training time, complexity, and resulting performance of the model.

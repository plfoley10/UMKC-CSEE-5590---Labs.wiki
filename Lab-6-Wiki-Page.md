1.0	Introduction


In this lab Convolutional Neural Networks (CNN), Recurrent Neural Networks (RNN), and Long Short-Term Memory (LSTM) Neural Networks are used for text classification. The accuracy of the different models are compared.


For text classification, the raw data must be modified prior to implementing a neural network. To do this, the sentences or words need to be represented as numbers in a matrix. Typically, a single row in a matrix represents a single word. One method is to use one-hot vectors to determine the vector to represent a word.


CNNs are designed to look for patterns by using a filter and sliding it over a matrix. The filter can vary in size and vary in functionality. However, the filter width for text classification typically is the width of the matrix. Varying the height of the filter determines how many words are examine at once. The functionality of a filter will depend on what layer the filter is being applied. Once the filter is applied to the input layer and the output is produce, an activation function is used to generate the input layer for the next layer. The activation functions for CNNs are nonlinear. The last layer for a CNN is a classifier.


RNNs can remember the information from the previous layer and apply that information to the current layer. This is beneficial in text classification since a sequence of words can determine the meaning of a word. However, standard RNNs are limited to remembering only couple previous layers. A major difference between CNNs and RNNs are the parameters used at each layer. Since RNNs have a memory the parameters are the same at each layer while CNN parameters change at each layer. In addition, for RNNs each layer performs the same task, but has a different input each time. The number of layers is determined by the number of words being examined. For example, a 3-word sentence would only have 3 layers. 


LSTMs are a subset of RNNs that fix the short-term memory issue of a standard RNN. LSTMs accomplish this task by deciding what information is kept and what information is passed on to the next step. To do this, sigmoid functions are used as the activation function to determine how much or how little the information should be kept.


2.0	Objective


For Lab 6, the objective is to understand the following:


2.1	Compare the accuracy of the models CNN, RNN, and LSTM on text classification.


3.0	Input/Output


3.1	Question 1


Build a CNN, RNN, and LSTM model for text classification. Once the model is built determine the accuracy of the model.


3.1.1	Approach


The general approach is to the following:


1.	Set the parameters
2.	Modify data to implement into Neural Network
3.	Build the model
4.	Train the model
5.	Test the model


3.1.2	Full Source Code


https://github.com/plfoley10/UMKC-CSEE-5590---Labs/tree/master/Lab%206/Source


4.0	Parameters


The following are the parameters used in the CNN model:


1.	Filter Size
2.	Pooling Window
3.	Pooling Stride
4.	Batch Size
5.	Max Document Length


The following are the parameters used in the RNN model:


1.	Hidden Size
2.	Batch Size
3.	Max Document Length


The following are the parameters used in the LSTM model:


1.	Max Document Length
2.	Embedding Size
3.	Hidden Size
4.	Attention Size
5.	Learning Rate
6.	Batch Size
7.	Lambda


5.0	Evaluation


Unfortunately, I was unable to evaluate the three different models. However, based on what I have been able to learn LSTM should have the best accuracy followed by RNN, and lastly CNN. This is due to LSTM models being able to learn from the previous steps and the ability to learn is not limited to the previous two steps. The learning ability is important in text classification since the context of the word can vary in different sentences based on the words surround the word being analyzed. One situation where CNN models may be used instead of LSTMs or RNNs is where speed is important. Since CNNs are not learning from the previous steps the model is faster than LSTMs and RNNs.


6.0	Conclusion


Overall, the best model for text classification is LSTM.

7.0	References


https://github.com
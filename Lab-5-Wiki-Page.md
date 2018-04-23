1.0	Introduction


In this lab text classification is examined. There are two different standard methods to classifying text. The first method is Recurrent Neural Networks and the second method is Convolution Neural Network (CNN). CNN will be examined in this lab.

2.0	Objective


For Lab 5, the objective is to understand the following:


2.1	To classify text by using a CNN model. Once the model has been built show the graph in TensorBoard. Compare the results when the learning rate is modified.

3.0	Input/Output


3.1	Question 1


Build a CNN model for text classification. Once the model is built show the graph in Tensorboard. Lastly, run the model again after changing the learning rate.


3.1.1	Approach


The problem is broken up into three different parts: data processing, model building, and model training. For the data processing the following steps were followed:


1.	Read the data set line by line.
2.	Break each sentence down into words
3.	Standardize the words by removing any special characters
4.	Generate labels
5.	Represent each word by a number.


Once the data set has been processed the next step is to build the CNN model. The following steps were followed:


1.	Create placeholders for X (features), Y (labels), and Dropout
2.	Create variables for the W (weights) and B (biases)
3.	Create convolution layers
4.	Create a combined feature vector
5.	Create a dropout layer. A dropout layer forces neuron to learn individually usefully features.
6.	Calculate the loss and accuracy of the model.


Once the model has been built. The model will need to be trained and tested. To do this the following steps were followed:


1.	Initialize all parameters
2.	Split the data into a training set and testing set. A split of 20/80 was used.
3.	Run the session and calculate the loss and accuracy at every step.
4.	Save the model after every 100 steps.


Lastly, once the training and testing session has been completed launch Tensorboard to view the graph generated.


3.1.2	Full Source Code


https://github.com/plfoley10/UMKC-CSEE-5590---Labs/tree/master/Lab5/Source

 
4.0	Datasets


The dataset that was selected was provided from Rotten Tomatoes. Rotten Tomatoes is a website that reviews every movie and provides commentary on each individual movie. This dataset is broken into two different sets. The first set contains the positive reviews and the second set contains the negative reviews. The total dataset has over 10 thousand review sentences. To train and test the model a split of 20/80 was used.


Prior to using the data in the model, the dataset must be cleaned up. The first step is to remove any special characters. After the dataset is strictly words, the maximum sentence length is determined. The maximum sentence length in this case was 59 words. Any sentence that does not contain 59 words will have pads added to the end of the sentence to make up the difference. The last part of data processing is to create a vocabulary index. To do this each word is given an integer to represent it. By doing this a sentence can be represented as a vector of numbers.


5.0	Parameters


The following are the parameters used in the CNN model:


1.	Size of Embedding
2.	Size of Filter
3.	Number of filters
4.	The initial dropout probability
5.	Learning Rate
6.	Size of batch


For this model the learning rate was changed from 1e-2 to 1e-4. All other parameters were kept the same.

6.0	Evaluation


To be able to evaluate the effects of a parameter only one parameter can change at a time. For the purposed of this lab the learning rate was examined. The first iteration the learning rate was 1e-2. The loss for this model was 0 and the accuracy was 1. However, when the learning rate was decreased to 1e-4 the loss became 0.00012 and the accuracy stayed the same. Therefore, by decreasing the learning rate the loss increases. However, in this case the learning rate did not affect the accuracy.


7.0	Conclusion


Overall, the model is accurate and can be used to classify text.

8.0	References


https://github.com
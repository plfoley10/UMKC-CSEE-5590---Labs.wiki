Author: Patricia Foley
1.0	Objective
For Lab 4, the objective is to understand the following:
1.1	To implement a Logistic Regression model and compare the results when the hyperparameters change.
2.0	Features
The following are the features for each question:
2.1	Question 1: This program compares the results of a Logistic Regression model when the hyperparameters change. The graph is shown as a TensorBoard.
3.0	Configuration
Pycharm was used for the programing which was installed on a Windows 10 64-bit operating system with Intel® Core™ i7-6600U CPU @ 2.60GHz processor. The installed RAM is 16.0 GB.
4.0	Input/Output
4.1	Question 1
Create a program using TensorFlow library to construct a Logistic Regression model. In addition, adjust the parameters of the original model and compare the results. The results should also be uploaded to a tensorboard.
4.1.1	Approach

4.1.2	Full Source Code
#Using MNIST data
#Model Logistic Regression
#Import the different libraries
import tensorflow as tf
from tensorflow.examples.tutorials.mnist import input_data

#Input the MNIST data set
#Set One_Hot to True means to use a vector to represent the data. All will be zero except the value will be set to 1.
Mnist = input_data.read_data_sets("MNIST_data/", one_hot=True)

# Parameters for the model
LearningRate = 0.01
TrainingEpochs = 25
BatchSize = 100
Step = 1

#These are the placeholders for the data X and Y
#Use 784 since MNIST data is an image with a shape of 28x28
X = tf.placeholder(tf.float32, [None, 784], name='X')
#10 classes since the digits are from 0 to 9
Y = tf.placeholder(tf.float32, [None, 10], name='Y')

#Create Variables for the models: weights and biases
W = tf.Variable(tf.zeros([784, 10]), name='Weights')
B = tf.Variable(tf.zeros([10]), name='Biases')

#Build the model and use softmax to normalize the model and produce the probability
Ypred = tf.nn.softmax(tf.matmul(X, W) + B)

# Minimize error using cross entropy
loss = tf.reduce_mean(-tf.reduce_sum(Y * tf.log(Ypred), reduction_indices=1), name = 'loss')

# Gradient Descent to minimize loss
optimizer = tf.train.GradientDescentOptimizer(LearningRate).minimize(loss)

#Start the session
with tf.Session() as sess:
    #Initialize all the variables
    sess.run(tf.global_variables_initializer())
    #Start the writer for tensorboard
    writer = tf.summary.FileWriter('./graphs/logistic_reg', sess.graph)
    # Train the model
    for epoch in range(TrainingEpochs):
        AvgLoss = 0.
        iterations = int(Mnist.train.num_examples / BatchSize)
        # Loop over all batches
        for i in range(iterations):
            batch_xs, batch_ys = Mnist.train.next_batch(BatchSize)
            # Run optimization op and cost op (to get loss value)
            _, l = sess.run([optimizer, loss], feed_dict={X: batch_xs,
                                                          Y: batch_ys})
            # Compute average loss
            AvgLoss += l / iterations
        #Display loss per epoch step
        print("Epoch:", '%02d' % (epoch + 1), "loss =", "{:.9f}".format(AvgLoss))

    #Close the writer for tensorboard
    writer.close()

    #Test the model
    correct_prediction = tf.equal(tf.argmax(Ypred, 1), tf.argmax(Y, 1))
    #Calculate accuracy
    accuracy = tf.reduce_mean(tf.cast(correct_prediction, tf.float32))
    print("Accuracy:", accuracy.eval({X: Mnist.test.images, Y: Mnist.test.labels}))

5.0	Deployment
The programs are written in python 3 which can be installed from the following link: https://www.python.org/downloads/. Next, the source code can be downloaded from the following location: https://github.com/plfoley10/UMKC-CSEE-5590---Labs/tree/master/Lab4/Source. Download the following libraries: tensorflow and the MNIST data set available on the tensorflow tutorial examples.
6.0	Limitation
6.1	The

7.0	References
https://github.com





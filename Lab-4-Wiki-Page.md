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


Create a program using TensorFlow library to construct a Logistic Regression model. In addition, adjust the parameters of the original model and compare the results. The results should also be uploaded to a TensorBoard.


4.1.1	Approach


The first step in building the model is to bring in the dataset. For this logistic regression model, the MNIST data set was used. The following code is used to upload the dataset.


		from tensorflow.examples.tutorials.mnist import input_data
		Mnist = input_data.read_data_sets("MNIST_data/", one_hot=True)


Next, the parameters need to be set. The different parameters are the learning rate, the number of epochs, the batch size, and the step. For the first run the following parameters were used:


LearningRate = 0.01
TrainingEpochs = 25
BatchSize = 100
Step = 1


Next the columns and the labels are broken out of the dataset. Placeholders are used for the columns and labels since the items will not change. The following code was used:


X = tf.placeholder(tf.float32, [None, 784], name='X')
Y = tf.placeholder(tf.float32, [None, 10], name='Y')


Next the weights and biases are created. Since the weights and biases will change during the training of the model variables need to be used. The following code was used to initialize the weights and biases:


W = tf.Variable(tf.zeros([784, 10]), name='Weights')
B = tf.Variable(tf.zeros([10]), name='Biases')


After all the variables, parameters, and placeholders are created the model needs to be built. In this case a simple Y = XW + B is used. The following code was used:


		Ypred = tf.nn.softmax(tf.matmul(X, W) + B)


Before the model is trained the last item that needs to be initialized is the loss function and the optimizer to minimize the loss. The loss function that was used in the model is the cross-entropy method and to minimize loss the gradient decent was used. This is demonstrated in the following code:


loss = tf.reduce_mean(-tf.reduce_sum(Y * tf.log(Ypred), reduction_indices=1), name = 'loss')
optimizer = tf.train.GradientDescentOptimizer(LearningRate).minimize(loss)


Once the model is built it must be trained. To do this a session needs to be started. The following code is used to start a session:


		with tf.Session() as sess:


The first thing that needs to occur in the session is to initialize all global variables. In this example it would just be the weights and biases. The following code is used to initialize the variables during the session:


		sess.run(tf.global_variables_initializer())


Next, since TensorBoard is going to be used a writer needs to be created. This will be used to upload the information from the session to TensorBoard. The following code was used:


		writer = tf.summary.FileWriter('./graphs/logistic_reg', sess.graph)


The next step is to train the model. To do this the following code was used:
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


After the model was trained the writer needs to be closed and the accuracy was determined. The following code was used:


		writer.close()
		correct_prediction = tf.equal(tf.argmax(Ypred, 1), tf.argmax(Y, 1))
		accuracy = tf.reduce_mean(tf.cast(correct_prediction, tf.float32))


4.1.2	Full Source Code



5.0	Deployment


The programs are written in python 3 which can be installed from the following link: https://www.python.org/downloads/. Next, the source code can be downloaded from the following location: https://github.com/plfoley10/UMKC-CSEE-5590---Labs/tree/master/Lab%204/Source. Download the following libraries: TensorFlow and the MNIST data set available on the TensorFlow tutorial examples.


6.0	Limitation


6.1	The limitations for using TensorFlow for logistic regression is it isn’t the best library to handle logistic regression. Logistic Regression is a simpler model and sklearn can handle the logistic regression easily. However, for more complicated models such as neural networks are better suited for TensorFlow.


7.0	References


https://github.com

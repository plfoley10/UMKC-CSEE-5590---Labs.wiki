1.0	Objective


For Lab 4, the objective is to understand the following:


1.1	To implement a Logistic Regression model and compare the results when the hyperparameters change.


2.0	Features


The following are the features for each question:


2.1	Question 1: This program compares the results of a Logistic Regression model when the hyperparameters change. The graph is shown as a TensorBoard.


3.0	Configuration
Pycharm was used for the programing which was installed on Windows 10. The operating system is 64-bit with Intel® Core™ i7-6600U CPU @ 2.60GHz processor. The installed RAM is 16.0 GB.


4.0	Input/Output


4.1	Question 1


Create a program using TensorFlow library to construct a Logistic Regression model. In addition, adjust the parameters of the original model and compare the results. The results should also be uploaded to a TensorBoard.


4.1.1	Approach


The first step in building the model is to bring in the dataset. For this logistic regression model, the MNIST data set was used. Next, the parameters need to be set. The different parameters are the learning rate, the number of epochs, the batch size, and the step. For the first run the following parameters were used:


LearningRate = 0.01
TrainingEpochs = 25
BatchSize = 100
Step = 1


Next the columns and the labels are broken out of the dataset. Placeholders are used for the columns and labels since the items will not change. To do this tf.placeholder() is used.
Next the weights and biases are created. Since the weights and biases will change during the training of the model variables need to be used. To do this tf.Variables() is used.


After all the variables, parameters, and placeholders are created the model needs to be built. In this case a simple Y = XW + B is used. The following code was used:


		Ypred = tf.nn.softmax(tf.matmul(Xmatrix, Weights) + Biases)


Before the model is trained the last item that needs to be initialized is the loss function and the optimizer to minimize the loss. The loss function that was used in the model is the cross-entropy method and to minimize loss the gradient decent was used. This is demonstrated in the following code:


	losscalc = tf.reduce_mean(-tf.reduce_sum(Ymatrix * tf.log(Ypred), reduction_indices=1), name = 'losscalc')
	opt = tf.train.GradientDescentOptimizer(LearningRate).minimize(losscalc)


Once the model is built it must be trained. To do this a session needs to be started. When the session has started the first thing that needs to occur in the session is to initialize all global variables. In this example it would just be the weights and biases. The following code is used to initialize the variables during the session:


		sess.run(tf.global_variables_initializer())


Next, since TensorBoard is going to be used a writer needs to be created. This will be used to upload the information from the session to TensorBoard. The following code was used:


		writertb = tf.summary.FileWriter('./graphs/logistic_reg', sess.graph)


The next step is to train the model. After the model is trained the writer needs to be closed and the accuracy determined. Lastly, to view Tensorboard use the terminal located in Pycharm with the following instructions:


	python filename.py
	tensorboard --logdir="./graphs" --port 6006


Once the commands are entered click on the link generated.



4.1.2	Full Source Code


https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab%204/Source/Question%201.py


5.0	Deployment


Python 3 was used for this program which can be installed from the following link: https://www.python.org/downloads/. Next, the source code can be downloaded from the following location: https://github.com/plfoley10/UMKC-CSEE-5590---Labs/tree/master/Lab%204/Source. Download the following libraries: TensorFlow and the MNIST data set available on the TensorFlow tutorial examples.


6.0	Limitation


6.1	The limitations for using TensorFlow for logistic regression is it isn’t the best library to handle logistic regression. Logistic Regression is a simpler model and sklearn can handle the logistic regression easily. However, for more complicated models such as neural networks are better suited for TensorFlow.


7.0	References


https://github.com
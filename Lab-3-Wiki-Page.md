1.0	Objective

For Lab 3, the objective is to understand the following:

1.1	To understand the differences between Linear Discriminant Analysis and Logistic Regression.

1.2	To understand how to implement Support Vector Machine classifications and to understand the differences between the Linear Kernel model and RBF Kernel model.

1.3	To understand how to use lemmatization, bigrams, and frequency of the bigrams to output a summary of a text file.

1.4	To understand how the value of K affects the accuracy of the K Nearest Neighbor algorithm.

2.0	Features

The following are the features for each question:

2.1	Question 1: This program compares Linear Discriminant Analysis and Logistic Regression.

2.2	Question 2: This program compares the accuracy for the Linear Kernel model and the RBF Kernel model.

2.3	Question 3: This program takes a text file and summarizes the file using lemmatization, bigrams, and the frequency of the bigrams.

2.4	Question 4: This program shows how varying the K value in the K Nearest Neighbor model affects the accuracy.

3.0	Configuration

Pycharm was used for the programing which was installed on a Windows 10 64-bit operating system with Intel® Core™ i7-6600U CPU @ 2.60GHz processor. The installed RAM is 16.0 GB.

4.0	Input/Output

4.1	Question 1

Create a program using sklearn library and demonstrate the differences between Linear Discriminant Analysis and Logistic Regression. In addition, discuss the differences between the two methods.

4.1.1	Approach

To begin, the wine dataset in the sklearn library was selected. The dataset contains 3 classes with 13 different features.  To analyze the dataset the features for each instance was set to a variable X and the targets were set to a variable Y shown in the following code:

X = wine.data[:,11:]
		
Y = wine.target

Next, cross validation was used to determine the accuracy of the model that was developed. To do this, training data points and test data points from the dataset were selected using train_test_split() function. The random_state was set to zero to ensure the model would not change with each iteration of the program. The following code demonstrates how the train_test_split() function was used:

Xtrain,Xtest,Ytrain,Ytest=train_test_split(X,Y,test_size=0.2, random_state=0)

Next, the features are rescaled, which adjusts the properties of the feature to more closely resemble a standard normal distribution. This allows for each feature to be weighed equally even if the units vary from feature to feature. This is done using the following code:

Xscale = StandardScaler()
Xtrain = Xscale.fit_transform(Xtrain)
Xtest = Xscale.transform(Xtest)

The model is then developed to fit the dataset using the training variables:

clf.fit(Xtrain, Ytrain)

“Clf” changes depending on which analysis is being used either Linear Discriminant Analysis or Logistic Regression Analysis.

Using this model, classes can be predicted for the test variables and compared to the actual classes for the test variables. When this is done the accuracy of the model is determined.


expected = Ytest
predicted = clf.predict(Xtest)
print('The accuracy of the', model,  'method is:',metrics.accuracy_score(expected,predicted))

Lastly, graphs are developed to show the differences in the boundary lines. To do this the following code was used: 

plt.contourf(Xaxis,Yaxis, clf.predict(np.array([Xaxis.ravel(),Yaxis.ravel()]).T).reshape(Xaxis.shape),alpha = 0.75,
cmap = ListedColormap(('blue','red','green')))

Xaxis and Yaxis are two (2) arrays of values for the x-axis and y-axis respectively.

4.1.2	Explanation of the differences between Logistic Regression and Linear Discriminant Analysis

Both methods are used for linear modeling. However, Logistic Regression and Linear Discriminant Analysis are fundamentally different. Logistic Regression looks at the conditional probability of something occurring given a situation. On the other hand, Linear Discriminant Analysis looks at the joint probability. Joint probably is the probably of something occurring at the same time as something else. Another difference is that Logistic Regression is not based on a normal distribution and Linear Discriminant Analysis is based on a normal distribution. Lastly, Linear Discriminant Analysis uses assumptions. One assumption is that the model takes a sample set of n-dimensions and tries to reduce the number of dimensions which can help reduce over-fitting.

4.1.3	Full Source Code

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab%203/Source/Question%201.py

4.2	Question 2

Create a program that demonstrates the differences between the Linear Kernel method and the RBF Kernel method. In addition, discuss how the accuracy of the model can be increased and which Kernel method worked best for the dataset that was used.

4.2.1	Approach

The approach for question 2 is the same as question 1 except the following:

1.	The dataset that was selected was the iris dataset.

2.	Instead of using Linear Discriminant Analysis and Logistic Regression, Linear Kernel and RBF Kernel were used.

4.2.2	Increasing Accuracy of Model and Best Suited Model for the Dataset

Using the Iris dataset, both the Linear Kernel and RBF Kernel had the same accuracy.
There are a couple methods that can be used to help achieve a higher accuracy. First, feature selection. If a dataset has a high number of features, certain features may have a low impact on determining what the class of an instance is versus other features that have a high impact. Therefore, selecting the features that have a high impact can help with achieving a higher accuracy. In this case, fine tuning the features does not help the accuracy. If all four (4) features are used an accuracy of 100% is achieved.  
Another option is to fine tune the parameters. For example, the RBF kernel has a gamma and a C parameter that can be adjusted. The gamma parameter determines the influence of a training set and the C parameter is a balance between misclassification and simplicity of the model.

4.2.3	Full Source Code

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab%203/Source/Question%202.py

4.3	Question 3

Develop a program that takes a text file and summarizes the text using lemmatization, bigrams, and word frequency.

4.3.1	Approach

The overall picture for question 3 is an introduction to Natural Language Processing and utilizing the techniques to summarize a text file. In this case, an article by Natalie Jacewicz about the usefulness of tea, honey or lemon on alleviating the symptoms of a sore throat was used as the text file. The link for the full article can be found in the reference section below.

The steps that were used in this program are the following:

1.	Break down the text file into individual sentences. 

sent = sent_tokenize(File)

2.	Then the text file is broken down into words and all punctuation is removed.
words = wordtokenizer.tokenize(File)

3.	Next, the words are put in their stem form using lemmatization. Lemmatization is used instead of stemming to allow for a better accuracy of determining the stem word. 
word = lem.lemmatize(w)

4.	The words are then checked for capitalization. If a word is capitalized, then the word is changed to all lowercase letters.
templem.append(word.lower())

5.	Next, the bigrams and their frequency are determined. Bigrams are two words that appear next to each other in a sentence. The frequency is determined to help locate phrases that occur multiple times in the article.
finder = BigramCollocationFinder.from_words(templem)
scored = finder.score_ngrams(bigram_measures.raw_freq)

6.	Once the frequencies are determined, the five (5) bigrams with the highest frequency are selected.
topbigrams = (sorted(finder.nbest(bigram_measures.raw_freq, 5)))

7.	Lastly, any sentence that contains the five (5) highest frequency bigrams is printed as the summary of the article.

4.3.2	Full Source Code

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab%203/Source/Question%203.py

4.4	Question 4

Develop a program that demonstrates how the accuracy is affect when K is varied in the K Nearest Neighbor algorithm. Explain why the accuracy changes based on the value K.

4.4.1	Approach

The development of the model and determining the accuracy is the same method used in question 1 and question 2. The only difference is K Nearest Neighbors was used. In addition, the program looks at the accuracy and how it is affected by varying the K value. This is done by the following code:
Krange=range(1,50)
accuracy=[]

for k in Krange:
    #Update the model for different K values
    kneigh=KNeighborsClassifier(n_neighbors=k)
    kneigh.fit(Xtrain,Ytrain)
    #Using the updated model classify each of the instances
    predict=kneigh.predict(Xtest)
    #Determine the accuracy of the model
    accuracy.append(metrics.accuracy_score(Ytest,predict))

Once all the accuracies for each K value is determine, the data is plotted using the following code:
plt.plot(Krange,accuracy)
plt.xlabel("value of k")
plt.ylabel("testing accuracy")
plt.show()


4.4.2	Explanation on Varying K and the Effects on Accuracy

Whenever a model is developed, the goal of the model is to have minimal error. The error is based on the bias and variance of a model. A high variance model is a model that predicts different classes for an instance depending on the model.  A high bias model is a model that inaccurately predicts the class of multiple instances. Bias is therefore related to accuracy that is computed using the sklearn library. When a model has low bias, this means the model has high accuracy of predicting the class correctly.
In this example the bias and variance of the model is affected by changing the value of K. If K is small this means that there are a small number of classes that the instances can be separated into. The boundaries are typically more jagged and causes the overall bias to be low since the model can ignore the overall distribution. Since the overall distribution is ignored the variance will be high. However, the accuracy of the model will be high since the bias is low.
When K is high, the boundary line will become smoother and ignore any instances that deviates from the norm. This will cause the bias to become high. Thus, causing the accuracy to be low.

4.4.3	Full Source Code

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab%203/Source/Question%204.py

5.0	Deployment

The programs are written in python 3 which can be installed from the following link: https://www.python.org/downloads/. Next, the source code can be downloaded from the following location: https://github.com/plfoley10/UMKC-CSEE-5590---Labs/tree/master/Lab3/Source. Download the following libraries: sklearn, matplotlib, numy, and nltk. Lastly, run the program in python.

6.0	Limitation

6.1	For Question 1, the wine dataset has thirteen (13) different features. To be able to plot the data only two features were used. The accuracy only using two features was 88% for both the Logistic Regression and Linear Discriminant Analysis. However, when all features are used the accuracy is 97.2% for Linear Discriminant Analysis and 100% for Logistic Regression. In addition, for and if loops were used to plot multiple graphs. However, loops slow down the program.

6.2	For Question 2, for and if loops were used to plot multiple graphs. However, loops slow down the program.

6.3	For Question 3, RegexpTokenizer(r’\w+’) was used instead of the generic word tokenizer. RegexpTokenizer removes all punctuation from a sentence including apostrophes and separates the contraction into two words. Another limitation is that lemmatization was used instead of stemming. Lemmatization is beneficial when trying to summarize an article since it looks at the context of a sentence versus just the word when trying to determine the base word. However, lemmatization slows the program down compared to stemming.


6.4	For Question 4, the K range that was selected was based on what was instructed in the lab assignment (0 to 50). However, going to 50 is not necessary to explain the trend between the accuracy of the model and the K value of the model.

7.0	References

https://github.com

scikit-learn.org/stable/

https://www.npr.org/sections/thesalt/2018/02/23/586515159/tea-honey-and-lemon-does-this-classic-trifecta-actually-help-a-sore-throat

https://kevinzakka.github.io/2016/07/13/k-nearest-neighbor/

http://scott.fortmann-roe.com/docs/BiasVariance.html






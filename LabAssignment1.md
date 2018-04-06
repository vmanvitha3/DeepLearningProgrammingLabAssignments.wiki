### Deep Learning Lab1 Report
### Source Code Link:
<a href="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab1/Source/LogisticRegression.py">Click Here</a>
***


### I.	Introduction

Implementation of Logistic regression using iris dataset in TensorFlow. We try to classify flower species present in the dataset (classification problem) using the logistic regression. Used softmax regression to categorize data of multiple classes (more than two classes) into numerical values and used softmax cross entropy with logits to calculate loss

### II.	Objectives

Objective is to predict the flower species using the features present in iris dataset. Logistic regression uses binary classification approach. But there are more than 2 classes of species so we use softmax regression to do multiclass regression. We give each flower species a number based on which we classify to which species group flower belong to. While implementing this, we have assumed a different numerical values for each species of flower

### III.	Approaches/Methods

* Load the iris dataset from csv file
* Apply data pre-processing on data

        * Remove column from dataset which contain Id

	        iris = iris.drop('Id', axis=1)

	* Replace flower species names to numerical values 

                iris['Species'] = iris['Species'].replace(['Iris-setosa', 'Iris-versicolor','Iris-virginica'], [0, 1, 2])

* Convert categorical data (features and labels) into numerical values using One-Hot Encoding

        oneHot = OneHotEncoder()
        oneHot.fit(X_features)
        X_features = oneHot.transform(X_features).toarray()
        oneHot.fit(y_labels)
        y_labels = oneHot.transform(y_labels).toarray()

* Split our dataset into training and testing data

	
        X_train, X_test, y_train, y_test = train_test_split(X_features, y_labels, test_size=0.2, random_state=3)

* Set hyperparameters for the model

        learning_rate = 0.0001
        num_epochs = 1000

* Add placeholders for features and labels

* Initialize weight and bias values

* We use softmax regression to predict outputs since we have more than two classes.

	y_prediction = tf.nn.softmax(tf.add(tf.matmul(X_features, W), b))

* Then we calculate loss using softmax cross entropy with logits

	loss = tf.nn.softmax_cross_entropy_with_logits(labels=y_labels, logits=y_prediction)

* To minimize loss, we use gradient descent optimizer

	optimizer = tf.train.GradientDescentOptimizer(learning_rate=learning_rate).minimize(loss)

* We train the model by initializing session and 

        * Initialize all variables

	* Write summary to generate graph

              writer = tf.summary.FileWriter('./graphs/logistic_reg', sess.graph)

* We calculate loss for each iteration/epoch by running optimizer and adjust weight and the bias to reduce the loss.

* We use test data to test the predicted model. The actual values are compared with the predicted values and accuracy is calculated finally.

* Change hyper parameters and repeat the above process and check for accuracy

        learning_rate = 0.001
        num_epochs = 1000


### IV.	Workflow

Using Tensorboard, we build the below graph

 <img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab1/Documentation/Graph1.png">

### V.	Datasets

* This is a small dataset contains 150 observations. 
* This dataset contains four features and 3 classes/labels where each class contains 50 instances.
* By measuring petals and sepals, the flower is classified into one of the three species. 
* The three species are Iris setosa, Iris versicolor and Iris virginica.

### VI.	Parameters

* In dataset it has features and labels
        •Features contains
             * SepalLengthCm
             * SepalWidthCm
             * PetalLengthCm
             * PetalWidthCm
        •Labels contains
	     * Iris setosa
	     * Iris versicolor 
	     * Iris virginica
* 	We use hyper-parameters to build model
	* learning_rate = 0.0001
	* num_epochs = 1200

### VII.	Evaluation & Discussion

learning_rate	num_epochs	random_state	Accuracy
  0.0001	   1000	             3	          0.96
   0.001	   1000	             3	          0.96
  0.0001	   1200	             0	          0.93
  0.0001	    10	             0	          0.9
   0.001	   120	             0	         0.933
   0.001	    10	             0	          0.9

When we used learning rate 0.001 and 10 epochs the accuracy was 90% whereas for 120epochs it’s 93.3%. There is 3.3% decrease in loss over 110 epochs from 10epochs.
For 0.0001 learning rate, it gives 90% accuracy (which is same as for 0.001 learning rate), whereas there is no change in accuracy till 1200 epochs whose accuracy is 93.3%.
The above results are for random state 0 during training and test data split.
When we use random_state as 3 for learning curve 0.0001 and 1000epochs it gives accuracy of 96.6%. It also gives same accuracy for 0.001 learning rate.

### VIII.	Conclusion

Learning rate determines how quickly or slowly we get our final optimal weights. If we use large values as learning rate there is change that we might skip the optimal weights. If we use smaller value then we need to iterate a lot before we get optimal solution. Therefore, it is required to choose the learning rate correctly.
When random_state 3 is used there is no much difference in accuracy when we change hyperparameters.
For random_state 0, there is decrease in loss by 3.3% from 10 epochs to 120epochs over 0.001 learning_rate, whereas there is decrease in loss by 3.3% from 10 epochs to 1200epochs for 0.0001 learning_rate. The decrease in loss is faster with 0.001 learning rate than for 0.0001.
From what we have applied for the regression, learning_rate 0.001 is suitable for this implementation purpose when compared with 0.0001.

### Lab Assignment-2 Report

Source Code: <a href="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/tree/master/Lab2">Click here</a>
***

**I.	Introduction**

Implementation of Text Classification using CNN model in TensorFlow. In this model, we use a function of sliding window on a matrix and this is used in the detection of spam, categorizing topics and also for sentiment analysis especially where classification is necessary like image recognition or text classification. 

**II.	Objectives**

To train a CNN model which classifies movie reviews into 5 different classes. By calculating loss and accuracy we can evaluate the performance and predict the test data.

**III.	Approaches/Methods**

We perform following steps:

* Load data from the text file
* Process the data by cleaning it then build vocabulary and shuffle data. Define all the required parameters (like batch_size, num_filters, dropout_keep_prob, filter_sizes, etc.,), initialize them and generate the graph
 <img src= "https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab2/Documentation/init.PNG">
* Split data into training(0.9%) and testing data (0.1%)
* Embedding layer is the first layer where we map word indices into a low dimensional vector, which is a lookup table
 <img src= "https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab2/Documentation/embedding.PNG">
* Then we start building convolution layers and max-pooling. In this step, we produce differently shaped tensors using different sized filters, which in turn creates a layer and finally merge everything into one large feature vector
 <img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab2/Documentation/maxpool.PNG">
* To minimize cost during training we use AdamOptimizer.
 <img src= "https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab2/Documentation/optimizer.PNG">
* Using this optimizer, we calculate total loss of training data
* Once we train the mode, we test the model using test data to evaluate the accuracy of the model.
* We then change hyperparameters like dropout_keep_prob, learning_rate, and num_epochs to find better accuracy.

**IV.	Workflow**

We build the following graph using Tensorboard

 
<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab2/Documentation/graph_run%3D.png">

**V.	Datasets**

Movies data from rotten tomatoes is used as the dataset to test this model. It consists of 10,662 sentences. They are equally divided into positive and negative. But to make it into 5 class model, it is further divided into 3 more classes. They are very positive, positive, negative, very negative and neutral. The dataset is very small.

**VI.	Parameters**

To build this model we have used the following parameters:

* embedding_dim = 128
* filter_sizes = 3,4,5
* num_filters = 128
* dropout_keep_prob = 0.5
* l2_reg_lambda = 0.0
* batch_size = 64
* num_epochs = 200




**VII.	Evaluation & Discussion**

<img src = "https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab2/Documentation/acc_table.PNG">

When we used 200 epochs and learning rate 0.001 the accuracy was 39.11% whereas for 25 epochs it's 38.75. we couldn’t see much change from 25 to 200 epochs. And for different drop out probability of 0.2 and 0.7 and learning rate of 0.01 and 0.1 it showed even less accuracy rate compared to learning rate of 0.001 and drop out probability of 0.5. 

**VIII.	Conclusion**

After a certain number of epochs the accuracy won't change even with different drop out probability. The best accuracy is given with learning rate of 0.001 and dropout probability of 0.5.

Using larger learning rates for this model skips the optimal weights, therefore, the accuracy decreases. And using smaller learning rates needs more iterations to get better accuracy. Therefore, the optimal learning rate is required for better results

The dataset used to model CNN is very small. It was originally meant to classify only positive and negative reviews, but I further classified into 3 more classes which led to such less accuracy rate. Therefore, we need a bigger dataset with different labels to get better accuracy results.



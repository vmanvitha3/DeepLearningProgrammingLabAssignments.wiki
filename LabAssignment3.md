### Deep Learning Assignment 3 Report

### Source Code:
<a href="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/tree/master/Lab3/Source/Lab3">Click Here</a>


***


**I. Introduction**


Text Classification is used to classify text into categories which are predefined. We are using three models to predict accuracy for the same dataset here.
CNN is a model used for Text/Image classification and it is known to works better for Image Classification purposes. It uses feedforward network with convolution layers. It doesn’t have memory to remember previous layers that it had learnt. Useful for language processing.
RNN is good for ordered or sequential data. It uses backward propagation. To process input sequences, rnn’s use their internal memory. RNN has the issue of forgetting past data for longer steps. It has vanishing gradient issue.
LSTM is a type of RNN which overcomes vanishing gradient problem by introducing gates. These can maintain their memory for long periods of time.


**II. Objectives**

We are asked to compare implementations of CNN, RNN, and LSTM models for Text Classification and find which is the better model out of all 3 models for the same dataset based on result accuracy.


**III. Approaches/Methods**

* Load IMDB data from keras dataset
* We process the data by cleaning and reshaping data
* We set the hyperparameters required for training
* Next, we build the models for CNN, RNN, and LSTM
* We compile the model using Adam optimizer
* We evaluate accuracy, loss and try to minimize loss.


**IV. Workflow**
	
**CNN Model**
 

<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/CNNGraph.png">


**RNNModel**

 
<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/RNN.png">



**LSTM Model**
 

<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/LSTM.png">


**V. Datasets**

Used one of the keras datasets. IMDB movies datasets which contain 25000 movie reviews and they are classified into positive and negative reviews.

**VI. Parameters**


<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/hyperparameters.PNG">



**VII. Evaluation & Discussion**

We have trained all models for 5 epochs and every model shown improvement in accuracy from epoch 1 to 5.
CNN showed better performance out of all 3 models. LSTM performance is almost close to CNN. RNN is behind CNN and LSTM in both training and validation accuracies. So CNN is the first best model and LSTM is second best.



<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/TrainingAccuracy.PNG">



<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/ValidationAccuracy.PNG">



**Loss and Accuracy Graphs:**

**CNN Model**


<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/Accuracy_CNN.PNG">



**RNN Model**

 
<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/Accuracy_RNN.PNG">



**LSTM Model**


<img src="https://github.com/vmanvitha3/DeepLearningProgrammingLabAssignments/blob/master/Lab3/Documentation/Accuracy_LSTM.PNG">
 
		
**VIII. Conclusion**

The best model out of CNN, RNN and LSTM is Convolution Neural Network(CNN) model with 96.19% accuracy. Next is LSTM model with 94.04% accuracy. We only used 5 epochs and if we increase it to 200 even LSTM might do equally good with CNN. In Conclusion, we can use either one of them. 

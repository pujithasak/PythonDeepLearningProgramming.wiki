# **Deep Learning In Class Programming(ICP)- 5**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Types in ANNs and Recurrent Neural Network**
### **Overview:**
The main objective of this ICP is to understand and implementation of ANNs and Recurrent Neural Network.
### **Software Requirements:**
* Anaconda
* GitHub

### **Task 1:**
**_Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)_**

**Implementation:**
Import the required libraries. Read the CSV file using pandas data frame. Take only necessary two columns in the data frame. Replace the special characters in the text data. Convert the text data into lower case. Maximum features taken is 2000. Use tokenizer and perform fit to text and text to sequence methods on the text data. Initialized the sequential layer. Added the embedded layer, dropout is 0.2 and output layer is softmax
Loss used is categorical_crossentropy, the optimizer is Adam and Metics is accuracy. Converting the categorical Y data to the numerical format and split it into test and train data. Called the model Fit on the train data to calculate accuracy and loss values.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Source/DL_ICP_5_1.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c1_1.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c1_2.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c1_3.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c1_4.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c1_5.JPG]]

### **Task 2:**
**_Apply GridSearchCV on the source code provided in the class_**

**Implementation:**

Follow the same steps as question 1 but the model used here is KerasClassifier. Used the grid search CV to find out the best hyper parameters to train the model. Initialized the Grid Search Model with the above parameters while fitting the model on the train data. Found the accuracy for the tuned parameters.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Source/DL_ICP_5_2.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c2.JPG]]


### **Task 3:**
**_Apply the code on spam data set available in the source code._**

**Implementation:**
Followed same steps of question 1. Used spam data set to create data frame. Removed unnecessary columns. Removed special characters from text data. Converted text data into integer using Label Encoder. Split the data into train and test data. Initialized model and compiled. Found the accuracy and loss.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Source/DL_ICP_5_3.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c3_1.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c3_2.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c3_3.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c3_4.JPG]]

### **Task 4:**
**_Bonus: Visualize Loss and Accuracy_**

**Implementation:**
Get the history object by passing the train and test object to model.fit() Take accuracy and value_accuracy and plotted the graph. For loss, take loss and loss values using the history object from given code to plot object. Plotted graph for both loss and accuracy.

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/b1.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Documentation/c3_5.JPG]]
# **Deep Learning In Class Programming(ICP)- 1**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Basics in Keras**
### **Overview:**
The main objective of this ICP is about introduction to Deep Learning programming on Kera and applications of the Deep Learning in the area of vision and NLP.

### **Software Requirements:**
* Pycharm
* Anaconda
* GitHub

### **Task 1:**
**_Use the use case in the class: Add moreDense layersto the existing code and check howthe accuracy changes._**

**Implementation:**
* In the given source code, added one more dense layer with input argument 60.
* There is a increase in mapping parameters value to 1260.
* Loss score is 0.54 and accuracy is 0.73

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Source/DL_ICP_1.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Documentation/q1.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Documentation/q1o.JPG]]

### **Task 2:**
**_Change the data source to Breast Cancer dataset available in the source folder and make required changes_**

**Implementation:**
* Initially,loaded the dataset using pandas
* Then slice the data into x and y
* Now fit label encoder and return encoded labels
* Later split the data into train and test using train_test_split() method
* Then create a Sequential model by creating a classifier for sequential()
* Add the hidden and output layers to classifier
* Compile the classifier to define the loss function, the optimizer and the metrics.
* Fit the data into model using the classifier
* Get the summary and Evaluate the model by applying summary() and evaluate()
* Loss score is 0.14 and accuracy is 0.95

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Source/DL_ICP_1.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Documentation/q2.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Documentation/q2o.JPG]]

### **Task 3:**
**_Normalize the data before feeding the data to the model and check how the normalization change your accuracy_**

**Implementation:**
* Initially create a classifier for StandardScaler() to normalize the data
* Then fit transform the data
* Create a Sequential model by creating a classifier for sequential()
* Add the hidden and output layers to classifier
* Compile the classifier to define the loss function, the optimizer and the metrics.
* Fit the data into model using the classifier
* Get the summary and Evaluate the model by applying summary() and evaluate()
* Got loss score is 0.13 and accuracy is 0.96

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Source/DL_ICP_1.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Documentation/q3.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP1/Documentation/q3o.JPG]]


### **YouTube Video link:**

[Click Here ](https://youtu.be/eSfdwKzK_wQ) for video.
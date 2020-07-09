# **Deep Learning In Class Programming(ICP)- 2**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Basics in Keras**
### **Overview:**
The main objective of this ICP is understating and implementation of Neural Network, Backpropagation, Activation Function,Linear Regression, Cost/Loss Functions, Gradient Descent and Learning Rate

### **Software Requirements:**
* Anaconda
* GitHub

### **Task 1:**
**_Using the history object in the source code, plot the loss and accuracy for both training data and validation data._**

**Implementation:**
* Take loss and loss values using the history object from the given code to plot object.
* Take accuracy and value_accuracy and plotted the graph.
* Plotted graph for both loss and accuracy

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/tree/master/Deep_Learning/DL_ICP2/Source) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/c1.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/o1.JPG]]

### **Task 2:**
**_Plot one of the images in the test data, and then do inferencing to check what isthe prediction of the model on that single image in the test data_**

**Implementation:**

Took 50th index value of the test data to find out the predictions and Applied predict_classes on the 50th index value of test data then plotted graph on that value which is 6th value in the class.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/tree/master/Deep_Learning/DL_ICP2/Source) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/c2.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/o2.JPG]]

### **Task 3:**
**_We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens_**

**Implementation:**
* Added two hidden layers with activation sigmoid
* Observed the loss has been increased and accuracy is almost same with slight difference 

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/tree/master/Deep_Learning/DL_ICP2/Source) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/c3.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/o3.JPG]]


### **Task 4:**
**_Run the same code without scaling the images, how the accuracy changes?_**

**Implementation:**
* Removed the scaling values from the given code
* After removing the scaling, loss has been increased and the accuracy got reduced.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/tree/master/Deep_Learning/DL_ICP2/Source) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/c4.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/o4.JPG]]


### **YouTube Video link:**

[Click Here ](https://youtu.be/ozY02jfrQes) for video.
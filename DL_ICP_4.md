# **Deep Learning In Class Programming(ICP)- 4**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Image Classification with CNN **
### **Overview:**
The main objective of this ICP is to understand image Classification with CNN by Training the and Evaluating the model.
### **Software Requirements:**
* Anaconda
* GitHub

### **Task 1:**
**_Follow the instructions given(for a)and then report how the performance changed._**

**Implementation:**
The 3 mistakes in the code given are:

* Importing required libraries keras, cifar10, numpy
* Read the cifar10 data
* Split the data into train and test
* Change into float type and dividing it by 255to normalize the data.
* Change the categorical data to numerical data.
* Initializing the deep learning sequential model.
* Adding below layers to the existing model
* Adding Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3
* Adding dropout layer 0.2
* Adding Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3
* Adding MaxPooling2D layer of pool size (2,2)
* Flatting the layer
* No of neurons in the dense layer is 1024, activation: Relu and dropout of 0.2
* No of neurons in the dense layer is 512, activation: Relu and dropout of 0.2
* Adding a final layer of softmax to generate the predicted outputs.

Observation: After adding the required layers given in the ICP, the accuracy have reduced to 48.34%. It is obvious that adding an extra layers with different feature maps, the complexity of the model increases reducing the accuracy.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Source/DL_ICP4.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Documentation/c1.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Documentation/o1.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Documentation/o1.1.JPG]]

### **Task 2:**
**_Predict the first 4 image of the test data. Then, print the actual label for those 4 images_**

**Implementation:**

* Find predicated value using model.predict by passing the test image
* Find predict class using model,predict_classes to the same test image
* Loop through the above steps for the range of 4

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Source/DL_ICP4.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Documentation/c2.JPG]]


### **Task 3:**
**_Visualize Loss and Accuracy using the history object_**

**Implementation:**
* Get the history object by passing the train and test object to model.fit()
* Take accuracy and value_accuracy and plotted the graph.
* For loss, take loss and loss values using the history object from given code to plot object.
* Plotted graph for both loss and accuracy

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Source/DL_ICP4.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Documentation/c3.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Documentation/o3.JPG]]

### **Task 4:**
**_Bonus: Program the question 2 using the saved mode_**

**Implementation:**
* Save the model from the question 1
* Get predicated value using model.predict by passing the test image
* Get predict class using model,predict_classes to the same test image
* Loop through the above steps for the range of 4

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Source/DL_ICP4.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP4/Documentation/c4.JPG]]

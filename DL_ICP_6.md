# **Deep Learning In Class Programming(ICP)- 6**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Autoencoders**
### **Overview:**
The main objective of this ICP is to understand and implementation of Auto encoders.
### **Software Requirements:**
* Anaconda
* GitHub

### **Task 1 & 2:**
**_Add one more hidden layer to autoencoder to the given source code._**

**_Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib._**

**Implementation:**
Import the required libraries. Create the encoding model. Add one more hidden layer with relu activation. Create the decoder model. Compile the auto encoder model. Create train and test data and split it. Fit the autoencoder model and create the history object with 5 epochs. Now use autoencoder to predict the data on test data. Plotted 10 figures for original and reconstruction model figures.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Source/DL_ICP_5_1.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP6/Documentation/c1.JPG]]


### **Task 3:**
**_Repeat the question 2 on the denoisening autoencoder._**

**Implementation:**

Used task 1 code and added noise factor 0.5 to the train and test data. Create the decoder model. Compile the auto encoder model. Create train and test data and split it. Fit the autoencoder model and create the history object with 5 epochs. Now use autoencoder to predict the data on test data.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Source/DL_ICP_5_2.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP6/Documentation/c2.JPG]]


### **Task 4:**
**_Plot loss and accuracy using the history object._**

**Implementation:**
Plotted the loss and accuracy plots for both task 1 and 2. Get the history object by passing the train and test object to model.fit(). Take accuracy and value_accuracy and plotted the graph. For loss, take loss and loss values using the history object from given code to plot object. Plotted graph for both loss and accuracy.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP5/Source/DL_ICP_5_3.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP6/Documentation/c3.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP6/Documentation/c4.JPG]]


### **Task 4:**
**_Bonus: Visualize the compressed version of the input data in the middle layer_**

**Implementation:**
Created encoder images using test data with predict method. Using matplot, plotted the images for test data and encoded image data.

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP6/Documentation/c5.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP6/Documentation/c6.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP6/Documentation/c7.JPG]]
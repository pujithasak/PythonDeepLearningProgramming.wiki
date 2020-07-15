# **Deep Learning In Class Programming(ICP)- 3**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Word Embedding**
### **Overview:**
The main objective of this ICP is understating and implementation of types of ANNs and Recurrent Neural Network.
### **Software Requirements:**
* Anaconda
* GitHub

### **Task 1:**
**_In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run._**

**Implementation:**
The 3 mistakes in the code given are:

* Input dimensions or input_dim haven't been defined in the code which should be same as number of columns of the X_train after performing train test split, which is 2000.
* The neurons in the output layer should be 3 as there are three classes (pos, neg, unsup) in the target column(label) of dataset.
* The activation function in the output layer should be softmax as it works best for the multi class classification because the number of classes we have is three here.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP3/Source/DL_Icp3.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/c1.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/o1.JPG]]

### **Task 2:**
**_Add embedding layer to the model, did you experience any improvement?_**

**Implementation:**

* Initially, prepare the data for embedding layer by tokenizing it and calling the pads_sequence class. 
* Then encode the target column using labelEncoder() and then split the data into train and test based on the data prepared from the above steps.
* Next we add the embedding layer. 
* After the embedded layer, we use flatten to get a compatible dense layer as the output of an embbedding layer is a two dimensional output.
* From the two graphs, it is observed that the performance has decreased comparatively.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP3/Source/DL_Icp3.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/c2.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/o2.JPG]]

### **Task 3:**
**_Apply the code on 20_newsgroup data set we worked in the previous classes_**

**Implementation:**
 We follow the same procedure as we did for the previous program, except that here we are using 20newsgroup data and the change the output neurons to 20.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP3/Source/DL_Icp3.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/c3.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/o3.JPG]]


### **Task 4:**
**_Bonus: Plot the loss and accuracy using history object and Predict over one sample of data and check what will be the prediction for that._**

**Implementation:**
* Removed the scaling values from the given code
* After removing the scaling, loss has been increased and the accuracy got reduced.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP3/Source/DL_Icp3.ipynb) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/c4.JPG]]


[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Deep_Learning/DL_ICP2/Documentaion/o4.JPG]]


### **YouTube Video link:**

[Click Here ](https://youtu.be/cmwX8FaGYHw) for video.
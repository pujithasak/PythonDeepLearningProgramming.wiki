# **Python In Class Programming(ICP)- 4**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Python Programming**
### **Overview:**
The main objective of this ICP is to implement Classification algorithms, Scikit learn and Advanced concept related to machine learning algorithm like overfitting, underfitting, cross validation, evaluation for clustering methods.

### **Software Requirements:**
* Pycharm
* Anaconda
* GitHub

### **Task 1:**
**_Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?_**

**Implementation:**
* Firstly, created data frame for trained data set.
* Then mapped Female to 1 and mail to 0 in sec column.
* Found the correlation between two columns i.e survived and sex columns.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Source/Question1.py) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Documentation/Q1.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Documentation/Q1Op.JPG]]

**Conclusion:**

The above results show that the female ratio of survival is high compared to male. So, this clearly shows that the female have higher chance of survival. This feature is thus important and has to be kept in future.

### **Task 2:**
**_Implementing Naïve Bayes method using scikit-learn library_**

**Implementation:**
* In this program, created data frame from the given data set. and created x and y frames for the model.
* Then split the data into test and train for the model to train and used GaussianNB() object model to implement Navy Bayes algorithm.
* Found predictions using X_Test data and accuracy score from the test data and predicted data.
* Displayed classification report for the test and predicated data.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Source/Question2.py) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Documentation/q2.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Documentation/q2op.JPG]]

### **Task 3:**
**_Implementing Linear SVM method using scikit-learn library_**

**Implementation:**
* In this program, created data frame from the given data set. and created x and y frames for the model.
* Then split the data into test and train for the model to train and used SVC() object model to implement linear SVM algorithm.
* Found predictions using X_Test data and accuracy score from the test data and predicted data.
* Displayed classification report for the test and predicated data.

**Code:**

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Source/Question3.py) for source code.

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Documentation/q3.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Documentation/q3op.JPG]]


**Conclusion:**
For this problem with this dataset, Naive Bayes worked more better than SVM's based the accuracy results of both the mosels. Naive Bayes model is more applicable for this kind of data sets.


### **YouTube Video link:**

[Click Here ](https://youtu.be/sKwG8fWpd1Y) for video.
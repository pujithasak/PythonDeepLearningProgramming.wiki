# **Python In Class Programming(ICP)- 5**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Python Programming**
### **Overview:**
The main objective of this ICP is to learn and implementation of Regression techniques like Linear Regression, Multiple Regression.

### **Software Requirements:**
* Pycharm
* Anaconda
* GitHub

### **Task 1:**
**_Delete all the outlierdata for the GarageArea field (for the same data set in the use case: House Prices)._**

**Implementation:**
* Initially, created data frame for given data set.
* Then displayed a scatter plot for the GarageArea field and the SalesPrice column. The resulted plot is as follows.

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q1C1.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q1O1.JPG]]

* Anamoly are removed by using zscore. So, these data has to be eliminated and then plotted. The code is as shown below.

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q1C2.JPG]]

The part of the code z = np.abs(stats.zscore(t)), modified = t[(z < 2).all(axis=1)] Chooses those data and filters them And the result is as follows.

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q1O2.JPG]]


[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Source/Question1.py) for source code.

### **Task 2:**
**_Create Multiple Regression for the “wine quality” datasets. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score._**

**Implementation:**
* Initially, created data frame for given data set.
* The below part of code displays the null values present in the dataset. It counts the entire null values and results the null count. 

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q2C1.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q2O1.JPG]]

* Then to find the top 3 most correlated features to the target label(quality). Below part of code deals with the numeric data and the .corr() function correlates the data with the target variable and it prints the top 3 variables.

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q2C2.JPG]]

* If any null values are found, the following code deletes the following data.

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q2C3.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q2O2.JPG]]

* Now after handling the null values, fitting the regression model,using the following code.It uses the test_train_split function for splitting the data and then fitting the model.
*The scores are calculated using the following code.

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q2C4.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q2O3.JPG]]

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_5/Documentation/Q2O3.JPG) for source code.

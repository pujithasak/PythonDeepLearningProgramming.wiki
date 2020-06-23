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

[[]]

**Output:**

[[]]

* From the plot it is clear that the plot has anamoly data after 1000 and below 200. So, these data has to be eliminated and then plotted. The code is as shown below.

**Code:**

[[]]

The part of the code train.GarageArea < 200 and train.GarageArea >1000 chooses those data and filters them. And the result is as follows.

**Output:**

[[]]

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Source/Question3.py) for source code.

### **Task 2:**
**_Create Multiple Regression for the “wine quality” datasets. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score._**

**Implementation:**
* Initially, created data frame for given data set.
* The below part of code displays the null values present in the dataset. It counts the entire null values and results the null count. 

**Code:**

[[]]

**Output:**

[[]]

* Then to find the top 3 most correlated features to the target label(quality). Below part of code deals with the numeric data and the .corr() function correlates the data with the target variable and it prints the top 3 variables.

**Code:**

[[]]

**Output:**

[[]]

* If any null values are found, the following code deletes the following data.

**Code:**

[[]]

* Now after handling the null values, fitting the regression model,using the following code.It uses the test_train_split function for splitting the data and then fitting the model.
*The scores are calculated using the following code.

**Code:**

[[]]

**Output:**

[[]]

[Click Here ](https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_4/Source/Question3.py) for source code.


### **YouTube Video link:**

[Click Here ](https://youtu.be/sKwG8fWpd1Y) for video.
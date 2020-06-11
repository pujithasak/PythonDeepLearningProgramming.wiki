# **Python In Class Programming(ICP)- 2**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Loops, List, Tuples, Functions in python**
### **Overview:**
The objective is to understand basics of Loops, List, Tuples, Functions in python and implementation of Tuples, Lists, Functions, Dictionary and  Various kinds of Loops: definite and indefinite loops, using files in loops, Nested Loops and so on.

### **Software Requirements:**
* Pycharm
* Anaconda
* GitHub

### **Task 1:**
**_Write a program, which reads weights (lbs.) of Nstudents into a list and convert these weights to kilograms in a separate list using: Loops and List comprehensions_**

* **Sample Input:** [150,155, 145, 148]
* **Sample Output:** [68.03, 70.3, 65.77, 67.13]

**Implementation:**
* Initially, two lists are taken, and number of students value is taken from user as an input.
* Each student weight in Lbs is taken as input from user and appended the values to the lbs list.
* Then by using comprehensive loop each value in lbs list is converted into kilograms and inserted into kgs list
Comprehensive loop is more efficient since it uses all the declaration,variable and iteration in the loop. 

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_2/Documentation/Q1code.PNG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_2/Documentation/Q1OutPut.PNG]]

### **Task 2:**
**_Write a program that returns every other char of a given string starting with first using a function named “string_alternative”_**

* **Sample Input:** Good evening
* **Sample Output:** Go vnn

**Implementation:**
* In this program, user input was taken for performing string alternate.
* Then string_alternative method was called from main method and user input as parameter for that method.
* In string_alternative method [::2] statement was uses in order to get alternate characters from the input string.
* The return value of string_alternative method is printed as output from then main method.

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_2/Documentation/Q2Code.PNG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_2/Documentation/Q2OutPut.PNG]]

### **Task 3:**
**_Write a python program to find the word countin a file for each line and then print the output.Finally store the output back to the file._**

**Implementation:**
* In this program, a file is read in 'r'(read mode) and by using for loop each line of the file are converted to lower case for consistency.
* Then all words in the line are split with blank space and assigned to 'words' variable.
* The frequency of words in words list are counted by using dictionary, 
* Initially, the words have count as 0 and then when the word is added to the dictionary as a key, then its value is assigned as 1. When the word gets repeated, then its count gets incremented respectively.
* The input file is opened in 'a' (append) mode and the dictionary key, value pairs are stored in the input file as output.

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_2/Documentation/Q3Code.PNG]]

**Text Input File:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_2/Documentation/Q3InputTextFile.PNG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_2/Documentation/Q3Output.PNG]]

**Output Text File:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_2/Documentation/Q3OutputFile.PNG]]


### **YouTube Video link:**

[https://youtu.be/hz-rLBXZn3k](https://youtu.be/hz-rLBXZn3k)
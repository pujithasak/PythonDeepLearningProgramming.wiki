# **Python In Class Programming(ICP)- 7**

### **Submitted By**
Pujitha Sakhavarapu,

Class Id: 40,
Student Id: 16299783
# **Python Programming**
### **Overview:**
The main objective of this ICP is to learn and implementation of text processing like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model.
### **Software Requirements:**
* Pycharm
* Anaconda
* GitHub

### **Task 1:**
**_Change the classifier in the given code to:_**

* SVM and see how accuracy changes.
* change the tfidf vectorizer to use bigram and see how the accuracy changes
* Set argument stop_words = 'english'and see how accuracy changes

**Implementation:**
* For this task, initially created the tfi-df vectors for all the cases. Then called the SVC and NB Models.
* Then fit the models with the train data given for all the cases.
* Now for each case, created the test data from the given dataset
* Then calculate the predicted values with which we validate the test scores using accuracy score metrics

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/q1c.JPG]]

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/q1c1.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/q1o.JPG]]

### **Task 2 & 3:**
**_Extract the following web URL text using BeautifulSoup and Save it in input.txt file._**

**Implementation:**
* In this task, initially extracted the wiki page using urllib.request() method.
* Then parsed the contents of the wiki page to html using Beautiful Soup Package. 
* Here the class - mw-parser-output is the content of the google wikipedia page. 
* Then saved the output in input.txt file.

**Code:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/q2c.JPG]]

**Output:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/q2o.JPG]]

### **Task 4:**
**_Apply the following on the “input.txt”and show output:_**

* Tokenization 
* POS 
* Stemming 
* Lemmatization 
* Trigram 
* Named Entity Recognition

**Implementation:**
* In this task, initially imported nltk library and required packages.
* Then applied word_tokenization and sentence_tokenization on the file.
* POS is applied by using nltk.pos_tag() method after tokenization.
* Next applied PorterStemmer, LancastersStemmer and SnowballStemmer algorithms.
* Lemmatization is applied on the tokenized content.
* Tngrams with count 3 is applied on the tokenized content.
* Applied Name Entity Reorganization.

**Tokenization:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/token.JPG]]

**POS:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/POS.JPG]]

**Stemming:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/Stemming.JPG]]

**Lemmatization:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/Lemma.JPG]]

**Trigram:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/Tri.JPG]]

**Named Entity Recognition:**

[[https://github.com/pujithasak/PythonDeepLearningProgramming/blob/master/Python_Programming/Python_ICP_7/Documentation/Name.JPG]]


### **YouTube Video link:**

[Click Here ](https://youtu.be/QWuSRAGKxd0) for video.
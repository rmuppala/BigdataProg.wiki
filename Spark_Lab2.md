Name: Trinada Rajeswari Muppala, Class Id: 6

Name: Trinadha Muppala, Hari Nagaraju Velivela, Class Id 6,12

## [Link to source code](https://github.com/rmuppala/BigdataProg/tree/master/Spark_lab2)

## PART 2

## Machine learning models

2. Use Absence data and build Naïve model, Decision Tree , Random Forest :

Preprocessing Data :
Absence data is ; delimited with response of absence, month, day , no of hours absence
We would like to use number of absence and build classification model
Preprocessed the data classified if number of hours < 4 label 0, 4-40 label – 1 , above 40 – 2


![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/pr.jpg)

Data before processing

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/data1.JPG)

Data after processing
![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/data2.JPG)


All the models split the data to 70% , 30% and build the models
![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/nb1.JPG)

Build Naïve Bayes model and test , create confusion matrix and find accuracy
![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/nb2.JPG)

Build Decision Tree model and test , create confusion matrix and find accuracy
![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/dc1.JPG)

Random Forest model and test , create confusion matrix and find accuracy
![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/rf1.JPG)

b. Report the Confusion matrix, Accuracy based on FMeasure, Precision & Recall for all the algorithms

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/NaiveCon.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/dccon.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/rfcon.JPG)

Precision, fMeasure , recall results :

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/nbresults.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/DC_results.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/rfresults.JPG)


Part III :
Twitter streaming find out word counts: 

Twitter streaming takes the credentials from twitter4j.properties

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/tw1.JPG)

Finding word counts from each tweet from twitter streaming

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/tw2.JPG)

No of words from the tweet results :

![](https://github.com/rmuppala/BigdataProg/blob/master/Spark_lab2/Documentation/tw_nowords.JPG)

Name: Trinada Rajeswari Muppala, Class Id: 6

Name: Hari Nagaraju Velivela, Class Id :12

## [Link to source code](https://github.com/rmuppala/BigdataProg/tree/master/Lab2)

## PART I

## 1.Hive


Hive provides the best infrastructure to store and retrieve the information withe the query execution.
it gives the easy data summarization  and ad-hoc query analysis on large volume of data. Hive is mainly designed to perform the data warehousing tasks.

hive supports primitive and complex data types. 


![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive/primitive.JPG)

in the given data sets used superheros data set:

https://www.kaggle.com/claudiodavi/superhero-set/data


creating the database and Hive table with help of queries.

here are the screenshots for the procedure:

**CREATE TABLE superheros (id STRING, name STRING, Gender STRING, Eye_color STRING, Race STRING, Hair_color STRING,
 Height array<INT>,Publisher STRING, Skin_color STRING, Alignment STRING, Weight array<INT>)
 row format delimited fields terminated by ',' stored as textfile.**

Data is loaded through the command:

**load data local inpath '/home/cloudera/Downloads/heroes_information.csv' into table superheros;**

Where are the screenshots for the quereis:
![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive/hive_q1.JPG)

![](https://github.com/rmuppala/BigdataProg/tree/master/Lab2/hive/hive_q2.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive/hive_q3.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive/hive_q4.JPG)


![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive//hive_q5.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive/hive%20_q6.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive//hive_q7.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive/hive_q8.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive/hive_q9.JPG)

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/hive/hive_q10.JPG)



## PART II - SOLR

## [Data used for SOLR](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/heroes_information.csv)

Created core for superheros




![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/1.JPG)

Added fields from the superheros file and loaded data

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/2.JPG)

Queries:
1.	Need heroes who has no Hair and publisher Marvel Comics by using  multi term query

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/m_t.JPG)

2. Find all the heors who got yellow or blue eyes for audition – used OR operator

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/q_or.JPG)


3. Skin color not provided for the heors

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/3_q.JPG)

 4.	Same Height and Weight -99.0

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/4_q.JPG)

 5.	Fuzzy search

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/5_q.JPG)

 6.	Find Marvel Comics with Alignment bad

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/6_q.JPG)

 7.	Find out all the Female and sort by Publisher

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/7_q.JPG)

8.  Find who got hair Blond and weight 90

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/8_q.JPG)

 9.	Find Race Android order by Height desc

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/9_q.JPG)

 10.	Publisher : WildStorm

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/10_q.JPG)




## PART III - cassandra
User Case: Coursera provides multiple courses online. Each course got many details and multiple users try learn from Coursera. Provide the courses user looking for by the topic or whether courses offered by universities or companies, how difficult is the course for the user to decide based on his current skill set if he/she can do the course

## [Data used for Coursera usecase](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/solr/heroes_information.csv)

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/Cassandra/coursera.csv)

Creation of the Table:

CREATE TABLE coursera (
course_id int,
Course_Name text,
About_Course text,
Created_By text,
Thought_by text,
Basic_Info text,
Level text,
Language text,
How_to_pass text,
Rate decimal,
	PRIMARY KEY(course_id, Created_By)
);

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/Cassandra/21.PNG)

Created data for courses related to Data Science and Java :

Introduction to Data Science in Python
What is Data Science?
SQL for Data Science
HTML, CSS, and Javascript for Web Developers
Java Programming: Solving Problems with Software

Import the data using:

COPY coursera (course_id,Course_Name,About_Course,Created_By,Thought_by,Basic_Info,Level,Language,How_to_pass,Rate) FROM 'coursera.csv' WITH HEADER=True AND DELIMITER='|';


Create Index for course_name and About_course :


CREATE CUSTOM INDEX crname_index ON coursera(course_name) 
USING 'org.apache.cassandra.index.sasi.SASIIndex' 
WITH OPTIONS = {
'mode': 'CONTAINS', 
'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.NonTokenizingAnalyzer', 
'case_sensitive': 'false'};


CREATE CUSTOM INDEX abt_course_index ON coursera(About_Course) 
USING 'org.apache.cassandra.index.sasi.SASIIndex' 
WITH OPTIONS = {
'mode': 'CONTAINS', 
'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.NonTokenizingAnalyzer', 
'case_sensitive': 'false'};


Queries:

1.	Find out the course by the topic:

select course_name, created_by, rate from coursera where course_name like '%Data Science%';

As Index added on course name can search course name like


![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/Cassandra/22.PNG)

2.	Find out if the course is offered by Johns Hopkins University 

select course_name, created_by, thought_by , language from coursera where created_by = 'Johns Hopkins University’


![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/Cassandra/23.PNG)

3.	Find out level of difficulty for Java courses  what is the criteria to pass that way user can decide which course to take

select course_name, basic_info, level ,how_to_pass from coursera where course_name like '%Java%' ALLOW FILTERING;


![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/Cassandra/24.PNG)


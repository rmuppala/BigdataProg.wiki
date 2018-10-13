Name: Trinada Rajeswari Muppala, Class Id: 6

## [Link to source code](https://github.com/rmuppala/BigdataProg/tree/master/Lab2


## PART III - cassandra
User Case: Coursera provides multiple courses online. Each course got many details and multiple users try learn from Coursera. Provide the courses user looking for by the topic or whether courses offered by universities or companies, how difficult is the course for the user to decide based on his current skill set if he/she can do the course

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/Cassandra/table.JPG)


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

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab2/Cassandra/21.JPG)


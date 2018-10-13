Name: Trinada Rajeswari Muppala, Class Id: 6




## PART III - cassandra
User Case: Coursera provides multiple courses online. Each course got many details and multiple users try learn from Coursera. Provide the courses user looking for by the topic or whether courses offered by universities or companies, how difficult is the course for the user to decide based on his current skill set if he/she can do the course

Created Table with the coursera with the following fields, PRIMARY KEY for this table are (course_id, Created_By)

Field Name         Type                 Details
course_id  	 int                 Unique number for each course
Course_Name	 text               Name of the Course
About_Course 	text                Description about the course
Created_By 	text                Who created the course (Universities/Companies like IBM)
Thought_by	 text               Who is teaching the course
Basic_Info 	text                Short description of the course what do they cover
Level 		text                Level of the course (Basic/Intermediate etc)
Language 	text                What are the languages course is supported
How_to_pass 	text                Details to pass the exam (how many tests or assignments)
Rate 		decimal         Rate of the course 
	


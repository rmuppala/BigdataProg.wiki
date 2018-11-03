Name: Trinada Rajeswari Muppala, Class Id: 6

Name: Hari Nagaraju Velivela, Class Id :12

## [Link to source code](https://github.com/rmuppala/BigdataProg/tree/master/Lab3/src/main/scala)

https://github.com/Githubhari9966/Bigdata-Programming/wiki/Lab-assignment-3

Part I - Find common friends for face book users
1.	Input file is giving friends list as the following, but user 112 does not given 19 as his friends list. 

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab3/Documents/0.JPG)


Read each line split by “ “. Create forward users friends list and reverse list. Union both of those that way can add 19 to 112 user friends list

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab3/Documents/1.jpg)

2. Group data by keys will each user and all his friends list

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab3/Documents/2.JPG)

3. Create key value pair. Key as main user and each friend , values all the friends list. If main user id is less than her friend id then sort the ids, key value 2 ids will be in ascending order

![](https://github.com/rmuppala/BigdataProg/blob/master/Lab3/Documents/3.JPG)

4. Reduce results find out intersection of the fiends list to find out common friends
![](https://github.com/rmuppala/BigdataProg/blob/master/Lab3/Documents/4.JPG)

5. Common friends list out put
![](https://github.com/rmuppala/BigdataProg/blob/master/Lab3/Documents/5.JPG)


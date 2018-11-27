Name: 
Trinadha Raji Muppala,6
 Hari naga raju velivela, 12



## [Link to source code](https://github.com/rmuppala/BigdataProg/tree/master/SPARK_ICP6)


# ICP_6 Spark
       

you tube video link:  https://www.youtube.com/watch?v=RY-MjUNZ5EE&feature=youtu.be


as part of the spark module icp_6 we need to perform some operations on the graphframe.


Triangle Count

Find Shortest Paths w.r.t. Landmarks

Apply Page Rank algorithm on the dataset

Save graphs generated to a file

1.data frame creation:

using the trip data and station data files create the dataframes. the code for the data frame creation is:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/code1.JPG)

the data frames are:

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/DF1.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/DF2.JPG)

2. creating the graph by providing the above two dataframes as inputs and here are the vertices and edges of that graph.

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/vertices.JPG)

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/edges.JPG)

3.Triangle count:

triangle count gives the number of triangle count passing through the each vertex.


![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/triangle_count.JPG)


![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/triangle_count.1.JPG)

4.finding the shortest path:

Computes shortest paths from each vertex to the given set of landmark vertices, where landmarks are specified by vertex ID. Note that this takes edge direction into account.

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/shortest%20path.JPG)


5.page rank algorithm:

There are two implementations of PageRank.

--> The first one uses the org.apache.spark.graphx.graph interface with aggregateMessages and runs PageRank for a fixed number of iterations. This can be executed by setting maxIter.
-->The second implementation uses the org.apache.spark.graphx.Pregel interface and runs PageRank until convergence and this can be run by setting tol.

![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/page%20rank.1.JPG)

6.now saving the graphs to a file. for this those graphs are stored as parquet files.


## [parquet files](https://github.com/Githubhari9966/Bigdata-Programming/tree/master/spark_icp6/Source)


7.Bonus:

label propagation algorithm:

 Label Propagation Algorithm for detecting communities in networks.

Each node in the network is initially assigned to its own community. At every superstep, nodes send their community affiliation to all neighbors and update their state to the mode community affiliation of incoming messages.

LPA is a standard community detection algorithm for graphs. It is very inexpensive computationally, although (1) convergence is not guaranteed and (2) one can end up with trivial solutions


![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/lpa.JPG)

BFS:

Breadth-first search (BFS) finds the shortest path(s) from one vertex (or a set of vertices) to another vertex (or a set of vertices). The beginning and end vertices are specified as Spark DataFrame expressions.


![](https://github.com/Githubhari9966/Bigdata-Programming/blob/master/spark_icp6/Documentation/bfs.JPG)

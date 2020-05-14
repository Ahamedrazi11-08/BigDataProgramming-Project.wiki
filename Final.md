# AIM : Running queries in Itversity Cloud on different big data tools (HIve-MR, Hive-Tez,SparkSQL,SparkDF) and comparing the runtimes of the queries and visualizing them in clearly.

TEAM # 2

TEAM LEADER
NAME : BHAVAZ AKULA,
ID : 16282638,
Class ID : 3

Name: Ahamed Raziuddin,
Id: 16275183
Class id: 15

Name: Dinesh Kumar Reddy Kusam,
ID : 16291692,
Class Id : 9

Name: Acsenvil Alex
Student Id: 2251438
Class id: 2

* We want to check the run time of queries like ’like’,  ‘groupby’ ,’order by’, ‘count’, ‘pattern-match’, etc and help the users tell which one is best for which query and save their time from selecting which tool to be used.
* I’m using the flight data set  called ‘data expo 09’
* I’m setting up a hive, spark environment in ITversity labs 
CREDENTIALS :
Username: apandit7
Password : Ik0i0a6ti4aenguezei2Chie3Eupie0d 
* It has around 400 GB of ram and it just cost me just around 29$.

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/1.ITversity.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/2.ITversity%20console.png)

* I have runned the Group-by, Order-by,Count, Patten-Match query in Hive , Hive with Tez , SparkSQL and SparkDataFrame.

* I have run these queries approximately around 100 times to get accurate average runtime value. Its difficult to take the screenshots of all the 100 executions so i have mentioned only few here.

* And I Just showed you the Pattern-Match Query in the wiki so that i Can the entire project in the Final Review.

# Running queries in HIVE environment 

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/3.%20Hive%20database.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/4.like%20query%20hive.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/5.%20like%20query%20hive%20.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/6.%20hive%20like.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/7.%20hive%20like.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/8.%20hive%20like.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/7.1%20hive%20like.png)

# RUNNING QUERIES IN HIVE using TEZ ENGINE 

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/9.%20set%20tez%20envirnment.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/10.%20TEZ.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/11.%20hive%20like%20tez.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/12%20.%20hive%20like%20tez.png)

# RUNNING QUERIES USING SPARK SQL

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/spark%20like%20.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/13.%20sparksql.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/14%20.%20spark%20submit%20cmd.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/15%20.%20running%20spark%20submit%20cmd.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/16.%20spark%20submit%20op.png)

# Running queries in SparkDF

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/Spark%20DF/3.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/Spark%20DF/4.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/Spark%20DF/5.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/Spark%20DF/6.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/avg%20.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/Spark%20DF/7.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project-/blob/master/Documentation/Spark%20DF/8.png)

We are using Plotly Dash  to visualize the outputs.
We  deployed dash in Heroku server so that our Dynamic web server is available for everyone

# PLOTLY - DASH :
 
Dash is Plotly's main product which is an open-source Python and R framework for building web-based analytic applications

# Heroku : 

Heroku is a cloud platform as a service (PaaS) supporting several programming languages. One of the first cloud platforms, Heroku has been in development since June 2007, when it supported only the Ruby programming language, but now supports Java, Node.js, Scala, Clojure, **Python**, PHP, and For this reason, Heroku is said to be a polyglot platform as it has features for a developer to build, run and scale applications in a similar manner across most languages. 

### Output :

i have created a python server using Dash and deployed it in heruko server.

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/1.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/2.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/3.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/4.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/5.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/6.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/7.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/8.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/9.png)

![](https://github.com/Ahamedrazi11-08/BigDataProgramming-Project/blob/master/Documentation/Final/10.png)

Project Link : http://kkrv.herokuapp.com

Responsibilities :


* Bhavaz Akula     : ITversity setup, Tez queries execution, Dash server setup and code in dash, deployment in 
                     heroku app, visualization and documentation. 
* Dinesh Kusam     : Hive Maprreduce queries execution 
* Ahamed Raziuddin : Spark Dataframe queries execution 
* Alex Acsenvil    : Spark SQL queries execution 

References :

* https://www.youtube.com/watch?v=9VXrWKrNuoU

* https://towardsdatascience.com/how-to-build-a-complex-reporting-dashboard-using-dash-and-plotl-4f4257c18a7f?gi=f482a77feaa5
 
* You can view my work in [https://labs.itversity.com/user/lab](https://labs.itversity.com/user/lab) using my credentails mentioned above 

My directory spark : cloudproj/spark
my hive databse : cloud_flight_data

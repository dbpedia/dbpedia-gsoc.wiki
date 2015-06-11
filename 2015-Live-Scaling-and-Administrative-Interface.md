**Abstract**: This project is divided in two parts: the first is to remove the MySQL database used as cache in the Live extraction; the second is to create an administrative interface where the user will be able to start, stop, queue items and explore a variety of statistics. To remove the MySQL database I’ll introduce an instance of a NoSQL database, MongoDB. The administrative interface will use the open source library Jetty and the real-time updates will be implemented using AJAX.

# Week 1

This week I installed [MongoDB](http://www.mongodb.org/) and read some of its documentation.
Using the test database I created the collection that I will be using from now on to implement the new cache.
The collection is called **dbplCache** and was created using the following command in mongo.exe:
`db.createCollection("dbplCache")`

MongoDB gives the option to configure the collection with some options, as documented [here](http://docs.mongodb.org/manual/reference/method/db.createCollection/), but I choose to use the default values.

# Week 2

I had the option to choose which driver I would use to connect to the MongoDB server, Java or Scala. This will impact on everything I'll do in the next weeks. I chose Java since its the language in which I'm most familiarized  and have the most practice.

I had the concern of *how will I (and MongoDB) deal with multi-threading access to the database?*. In my research I found that a MongoClient instance actually represents a pool of connections to the database so I will only need one instance of class MongoClient even with multiple threads.

Previously there were two files that had code to access the MySQL database: JDBCUtil and DBpediaSQLQueries. I chose to create a new class, MongoUtil that will work as a junction of the other two. Instead of having "generic" methods that were fed the SQL query and the parameters, I created a method for each query, since in Mongo we can work with objects and its methods to communicate with the database. Most of the logic is the same in these methods as the ones used before. One important difference is in the getCacheUnmodified method: I had to create the timestamp manually in Java because MongoDB, unlike MySQL, doesn't support anything like "now() - INTERVAL 5 DAY". Another difference is that when inserting a new value to cache, I have to set the *updated* field with a date (I chose "0/0/0 00:00:00") because, unlike MySQL, when I tried to find the items that weren't updated in some time, the ones that didn't have an *updated* field weren't being selected.

[Quick Tour](http://mongodb.github.io/mongo-java-driver/3.0/driver/getting-started/quick-tour/) of the MongoDB Java driver.

**Abstract**: This project is divided in two parts: the first is to remove the MySQL database used as cache in the Live extraction; the second is to create an administrative interface where the user will be able to start, stop, queue items and explore a variety of statistics. To remove the MySQL database I’ll introduce an instance of a NoSQL database, MongoDB. The administrative interface will use the open source library Jetty and the real-time updates will be implemented using AJAX.

# Week 1

This week I installed [MongoDB](http://www.mongodb.org/) and read some of its documentation.
Using the test database I created the collection that I will be using from now on to implement the new cache.
The collection is called **dbplCache** and was created using the following command in mongo.exe:
`db.createCollection("dbplCache")`

MongoDB gives the option to configure the collection with some options, as documented [here](http://docs.mongodb.org/manual/reference/method/db.createCollection/), but I choose to use the default values.


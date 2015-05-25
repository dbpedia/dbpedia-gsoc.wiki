## Introduction
This wiki page contains the updates relevant to the project developed by [Pablo Estrada](https://github.com/pabloem), along with mentors [Ruben Verborgh](https://github.com/RubenVerborgh) and [Dimitris Kontokostas](https://github.com/jimkont) for the Google Summer of Code 2015. The project aims to provide the [Linked Data Fragments Server](https://github.com/LinkedDataFragments/Server.js)(LDFS), developed by Ruben, with live updates just like the Live DBPedia.

This page is written from the perspective of Pablo. : )

I have [forked](https://github.com/pabloem/Server.js) the Server.js repo; and changes to the Server.js code will be available there.

## Progress
This section presents an outline of the weekly progress in the project.

#### May 22 to 29, 2015
##### Outline and thoughts
The current progress is:
* ChangesetManager, ChangesetCounter and Changeset functionality for retrieval of changesets is almost complete. They download changesets from the live dbpedia, and decompress them.
* The interface between the PollingAgent and the ChangesetManager is not ready yet. I'll work on that.
* I'll also work on using the RDF package within the ChangesetManager.
#### May 14 to 21, 2015
##### Outline and thoughts
This week I decided to focus on retrieving the changesets for the DBPedia live; until we have enough knowledge about HDT to determine how we'll work in that side of the project. Regarding the retrieval of changesets, the following decisions are on the table:
* To interface the dbpedia-live-mirror Java implementation or to make an implementation of it on Node.js
    * On this, I am inclined to do a Node.js implementation, as it seems that the reuse of the Java code won't gain us much - implementing the retrieval of changesets seems simple enough to be done in Node.js.

For a Node.js implementation of the 'changeset retrieval' functionality, then, a very rough diagram of the classes that I propose to implement is:

![UML diagram of classes to implement.](http://i.imgur.com/qee25U6.png)

The HdtLiveDatasource is the class that interfaces with the LDF server.
The UpdatePollingAgent is in charge of managing all polling-related functionality: Spawning the polling task, as well as controlling the frequency of polling.
The ChangesetManager is the class that is in charge of downloading, and administering the data of the changesets.

Regarding the 'storage' functionality, we might need other classes for that, but I'll consider that later on.

##### Results and conclusions
This week I worked on classes to manage downloading changesets. Specifically, I worked on the [ChangesetManager](https://github.com/pabloem/Server.js/blob/master/lib/changesets/ChangesetManager.js), [ChangesetCounter](https://github.com/pabloem/Server.js/blob/master/lib/changesets/ChangesetCounter.js) and [Changeset](https://github.com/pabloem/Server.js/blob/master/lib/changesets/Changeset.js) classes. As of right now, these classes already download lists of changesets from a specific period, and decompress them. The next thing to work on is to improve their logic, and their pairing with the polling process.

A challenge that I faced was getting used to the asynchronous model in Node.js. It took me a while to figure out how to work out downloading a set of files that might vary in size, while trying to be careful not to get an extremely large memory usage. As of right now, I have coped with that by downloading changesets from a limited period of hours (10, by default); and working with that.

#### May 7 to 14, 2015
On May 7 we had the first Hangouts call. We contemplated the two possibilities for the direction of the project:
* Work on the high level, adding a mechanism to the LDFS to regenerate its underlying data file repeatedly upon the arrival of updates.
* Work on the low level, modifying the HDT interface to accept append, remove, and update of triples. This option seems like the more elegant one, but it also seems very challenging, and , potentially, unfeasible.

Since my knowledge about HDT is still insufficient, this week was allocated to do research regarding how feasible it is to implement the extension of HDT. I've been studying the code of Ruben's [HDT-Node](https://github.com/RubenVerborgh/HDT-Node) [1] interface between Node.js and the original [hdt-cpp](https://github.com/rdfhdt/hdt-cpp) [2] C++ implementation; as well as [a specification of HDT](http://www.w3.org/Submission/2011/SUBM-HDT-20110330/) [3]. I have found the main interfaces in both code bases (HDT-Node and hdt-cpp), and roughly understood the structure of an HDT file. Current issues/challenges are:
* HDT has different ways of being stored in disk (see sections 3.3, 3.4, 3.4.1, 3.4.2, 3.4.3 in [3]). Adding Append/Remove/Update methods would require them to be implemented once for each different storage option (or we'd have to restrict the kind of files that we can work with).
* It seems that the most commonly used Triples representation in HDT is 'Bitmap Triples'(see 3.4.3 in [3]). This is a succinct representation that packs the triples in sets of Byte and Bit arrays.
    * Would it be worth it reviewing literature on read-write succinct data structures/arrays/etc?

##### Conclusion
I don't feel like I'm prepared to make a decision over options 1 or 2 yet. On the other hand, I feel I'm ready to work on obtaining updates from the extraction framework. I'll work with Dimitris on this, while still researching HDT on the side.
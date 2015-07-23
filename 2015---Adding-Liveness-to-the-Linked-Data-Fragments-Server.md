## Introduction
This wiki page contains the updates relevant to the project developed by [Pablo Estrada](https://github.com/pabloem), along with mentors [Ruben Verborgh](https://github.com/RubenVerborgh) and [Dimitris Kontokostas](https://github.com/jimkont) for the Google Summer of Code 2015. The project aims to provide the [Linked Data Fragments Server](https://github.com/LinkedDataFragments/Server.js)(LDFS), developed by Ruben, with live updates just like the Live DBPedia.

This page is written from the perspective of Pablo. : )

I have [forked](https://github.com/pabloem/Server.js) the Server.js repo; and changes to the Server.js code will be available there.

### Status of the classes
* `ChangesetCounter` [**Consistent**]
* `ChangesetDownloader` [**Consistent**]
* `OperationList` [**Consistent**]
* `ChangesetManager` [**Consistent**]
* `PollingAgent` [**Almost consistent**]
* `OffsetCache` [**Consistent**]
* `LiveHdtDatasource` [**Consistent**]

### Lifecycle of the `LiveHdtDatasource`
#### Applying changes
    1- Receive set of removed and added triples
    2- Remove all intersections between new added triples and previously removed triples
    3- Remove all intersections between new removed triples and previously added triples
    4- Now add all the 'added' triples to the 'added' dataset, and 'removed' triples to the 'removed' datastore
    5- Add all the 'removed' triples to the Bloom Filter of removed triples, for quick lookup.
#### Answering queries
The algorithm that we use to query the dataset relies on smaller working parts, such as the `OffsetCache`, a Bloom filter, and the Levelgraph auxiliary datastores. Here's a small sketch of how it works:

    ExecuteQuery(query,query.offset,query.limit)
    1- Find in the OffsetCache the highest cached offset that is lower than query.offset
    2- From the HDT File, obtain a large number of triples that match the query (**See Note 1**)
    3- For each triple, look it up from the removed triples dataset
       3.1 First look them up in the in-memory quick store (Bloom filter)
       3.2 If not found in Bloom filter, do nothing more to this triple
       3.3 - If it was found in the  Bloom filter (i.e. 'possibly in the dataset'), look it up in removed triples dataset
       3.4 - If it is found, added to a 'removed triples N3.Store'
    4- For each triple (cycle through them again)
       4.1- If the triple is in the removed triples N3.Store, ignore it and go to the next
       4.2- If we are within query.offset and query.offset+query.limit, serve the triple to the user
       4.3- If we've served enough triples, go to step 6
    5. If we have not served enough triples
       5.1- If we have triples remaining in the HDT file, go back to step 2
       5.2- If not, query the 'added' triples
    6. Finish

**Note 1** - The number of triples that we fetch, we take a probabilistic approach - to keep the probability of re-query close to 1.

## Progress
This section presents an outline of the weekly progress in the project.
#### July 17 to 23, 2015
This time I've spent writing the HDT consolidator (a program that merges all three databases together); and also doing 'integration' testing for all the components of the project. 

The consolidator is not yet ready. Alsom the testing has exposed some bugs, and I'm addressing them little by little.

#### July 11 to 17, 2015
The querying algorithm is completely implemented. I spent a lot of time coding, debugging, testing and writing tests for this. I'm pretty comfortable with it by now.
Now, the stuff that's left to add:
* Utility to regenerate the HDT file
* Glue it all together
* Performance testing, and extensive testing

#### July 3 to 10, 2015
I have added the `OffsetCache` class, and testing. This is a small class that keeps a limited amount of in-memory structures to quickly compute the number of triples that have been removed in different offsets of the HDT file. This is important, because we use it to calculate the pages that we present to the user.
#### June 26 to July 3, 2015
This week I've been working on the function to execute queries. It is pretty difficult, since we have paging.

#### June 12 to June 26, 2015
During this time, I worked on finishing the addition of new changes to the underlying levelgraph databases. I also encountered some bugs, which I've solved. I am now coding tests to make sure these features work as expected.

#### June 4 to June 11, 2015
The following is a proposal of the list of settings to pass to the `LiveHdtDatasource` constructor.

    { 
        file: 'data/dbpedia.hdt', // As originally in the HdtDatasource class
        pollingInterval: 60,
        maxChangeset: 500,
        latestChangeset: '2014/06/30/16/000003',
        workspace: 'data/dbpedia/',
    
    // The following are accepted, but not necessary, as they are not likely to
    // be different from their default values
        liveUpdatesUrl: 'http://live.dbpedia.org/changesets/',
        changesetManager: 'ChangesetManager.js'
    }
* `workspace`. String. A directory to which the `ChangesetManager` gets write access, to keep all necessary metadata.
* `pollingInterval`. Integer. Amount of minutes between each check for new updates.
* `maxChangeset`. Integer. Maximum number of changesets to apply to an HDT file. If we find more than these, we apply them in batches of `maxChangeset` files.
* `latestChangeset`. String. Latest changeset applied to the Hdt file. We'll start downloading from there. An issue is that we will have to write this to the file whenever we 
* `liveUpdatesUrl`. String. Base URL for live updates. Defaults to `http://live.dbpedia.org/changesets/`
* `changesetManager`. The class that implements the `ChangesetManager` functionality. It only needs implement the `checkForChangesets` function.

Since we will want to update the `LiveHdtDatasource`'s settings dictionary, we might want to keep a separate settings file for it, apart from the LDF server's configuration file. Feedback on this?

#### May 29 to June 4, 2015
This week, I focused on preparing a demo to show the progress of the project. While preparing it, I had to make a few changes. Here are the changes that were necessary:
##### Move and rename `changesets` directory into `datasources/live`
I made this decision under the design principle of avoiding triangular dependencies between directories. The 'liveness' will be masked behind the `Datasource` abstraction.
##### Asynchronous computation of list of operations
Another problem arose in the section of the code that takes a list of changesets, and reduces them into a list of triples to add or remove. This section is very expensive computationally speaking; and it was a synchronous operation that could block the server for several minutes. 

I considered using a synchronous task management library (like async); but I feel confident with the way `ChangesetManager` manages asynchronous tasks, and decided to just create a new class for the asynchronous task of calculating the set of operations. This is the [`OperationList`](https://github.com/pabloem/Server.js/blob/master/lib/datasources/live/OperationList.js) class.

##### Instructions to run the demo
The demo is better run in an interactive console

    $> git clone https://github.com/pabloem/Server.js
    $> cd Server.js/lib/datasources/live
To run in interactive mode:

    $> node
    node> // Now paste here the content of livenessDemo.js
Otherwise

    $> node livenessDemo.js


#### May 22 to 29, 2015
##### Results and conclusions
The section of the project concerned with downloading the most recent changesets from the live DBpedia, and preparing them to be committed to the datastore is almost complete. This section is inspired by Dimitris' [https://github.com/dbpedia/dbpedia-live-mirror/](Dbpedia Live Mirror) (DLM); but it works differently.
The classes that I have implemented, along with their 'maturity' until now are:
* **`ChangesetManager` [Almost consistent]** - This is the main class managing the retrieval of changesets and committing to the datasource. The function to trigger a cycle of downloading changesets and adding them to the datasource is `ChangesetManager.checkForChangesets`, which calls, in order, `ChangesetManager.retrieveChangesetList`, `ChangesetManager.downloadChangesets`, and `ChangesetManager.applyAndCleanup`. The downloading and parsing of changeset lists, and changeset files is asynchronous. 
* **`ChangesetCounter` [Consistent]** - This class is similar to the DLM's ChangesetCounter class. It keeps track of the structure of the live dbpedia changeset database, and generates paths to query it. It also helps compare if changesets are equal or smaller than each other.
* **`Changeset` [Almost consistent]** - This class is a really small one. Its mission is just to download, decompress, and parse the contents of a changeset file, store them, as well as the operation to run for these ('added' or 'removed'), and the url that Changeset belongs to.
* **`PollingAgent` [Immature]**- This class is in charge of controlling how often the ChangesetManager class should attempt to query the live dbpedia changeset database. This class is in an early stage, bit it might not have much more work remaining.

###### Questions and issues
* I am not experienced with software practices in Node.js. I have been adding code to the `lib/changesets/` folder, but I'd like your feedback on how to organize this.
* I'm using Ruben's N3 module to work with RDF files. I have an N3.Parser parsing a string from memory. How can I run this synchronously? (See [Changeset.js:23](https://github.com/pabloem/Server.js/blob/master/lib/changesets/Changeset.js#L23))
* I am not entirely confident of the interface for ChangesetManager. Any feedback on it would be helpful.
* I need to improve documentation in the code : )
* Considering the move forward, I was thinking we could design an interface called `LiveDatasource` that defines a couple more methods to add/remove data, so that anyone can implement their own Live Datasource.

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
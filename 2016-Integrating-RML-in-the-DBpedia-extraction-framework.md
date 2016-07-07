## Introduction
This is the progress report of the GSoC project (Integrating RML in the DBpedia extraction framework [1]), which will be developed by Wouter Maroy, along with mentors Anastasia Dimou, Dimitris Kontokostas and Alexandru Todor. 

## Abstract
This project is about integrating RML in the Dbpedia extraction framework. Dbpedia is derived from Wikipedia infoboxes using the extraction framework and mappings defined using the wikitext syntax. A next step would be replacing the wikitext defined mappings with RML. To accomplish this, adjustments will have to be made to the extraction framework.

## Progress
#### Week 1 (11/05-18/05)

* First meeting with mentors of GSoC (11/05)
* Planning progress for the coming two weeks
* Looking deeper into the code of the extraction framework
* Thinking about the implementation for the first feature (loading RML documents and converting them) 


During the first phase of the project the first feature to implement is the loading of the RML documents and mapping them to the currently used data structure. The current mapping files are stored as an XML file, we want to add the feature of storing them as RML documents. There is an XML parser in the extraction framework (XMLSource singleton) that loads Wiki pages from an XML stream using the MediaWiki export format. I'll need to implement this feature too for RML as a first step. I'll be using the MapDocHandler[2] to parse the RML documents. From this week on, I'll be having a meeting with my mentors every Wednesday to discuss the progress of this project.

#### Week 2 (19/05-25/05)

* Second meeting with mentors of GSoC 
* Start of the implementation of the first feature

First week of implementation has passed and some progress has been made. Writing the RML parser has been done successfully (MapDocHandler[2] made this possible) and the conversion of the parsed data to the mapping data structures has been done partially. This is done by the RMLMappingsLoader, which is based on the original MappingsLoader. The RMLMappingsLoader generates the mapping data structures from the parsed data. Only the SimplePropertyMappings can be loaded at the moment because the given RML mappings do not support the other types yet (DateIntervalMappings, ...) . This will be supported in the coming weeks. The added features are also written in Scala (the RML parser is a Java-to-Scala conversion though, since the MapDocHandler[2] is a Java library).

### Week 3 & 4 (26/05-09/06)

* Had two meetings with mentors of GSoC 
* Study time for me (exams at my University)
* RML mapping specifications defined
* Discussed next steps 

The RML mapping specifications were defined for most of the DBpedia mapping types by my mentor Anastasia Dimou. However, the current RML mappings that are present in the extraction framework are not updated with the newly defined specifications. This has to happen first before I can continue with aligning the RML mappings to the DBpedia mapping data structures. To do this, I'll need to update or replace the current code that generates the RML mappings from the DBpedia mappings. For this feature I'm going to make use of the Apache Jena API.

### Week 3 & 4 (10/05-24/06)
* Had a meeting with mentors of GSoC
* Still studying 
* Did some initial translation work

During this period I was mainly studying. Some translation work has been done, some classes were added to set up a little framework to create the RML Mappings (with the use of the Apache Jena API).

### Week 5 (27/05 - 03/06)
* Exams are over
* Started working in the office with my mentor Anastasia
* Defining the RML Mappings to support the important cases
* Classes to generate the RML Mappings extended
* Tested the extractors with the RML Simple Property Mappings (successful!)

From now on, I'll be working in the office of Anastasia. We continued my translation work and added the needed classes to support this. However, the translation to RML went not as easy as I thought in the beginning. The DBpedia mappings are quite expressive and to support all the functionality we had to do some research on the extraction framework. This took more time than expected, because we wanted that the RML mappings do not only work for the first part of the project but also for the second part. We had to keep this in mind while we were creating the mappings. As a test for the first part, I checked if the extraction was possible with the RML mappings. The tests were successful so I can continue with working on the other mappings. 

[1] https://summerofcode.withgoogle.com/projects/#6213126861094912

[2] https://github.com/RMLio/RML-MapDocHandler/tree/6b2845f3170662ee0b357f590361f5fd4723d79c
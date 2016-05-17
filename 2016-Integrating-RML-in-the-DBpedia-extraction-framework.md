## Introduction
This is the progress report of the GSoC project (Integrating RML in the DBpedia extraction framework), which will be developed by Wouter Maroy, along with mentors Anastasia Dimou, Dimitris Kontokostas and Alexandru Todor. 

## Abstract
This project is about integrating RML in the Dbpedia extraction framework. Dbpedia is derived from Wikipedia infoboxes using the extraction framework and mappings defined using the wikitext syntax. A next step would be replacing the wikitext defined mappings with RML. To accomplish this, adjustments will have to be made to the extraction framework.

## Progress
#### Week 1 (09/05-15/05)

* First meeting with mentors of GSoC
* Planning progress for the coming two weeks
* Looking deeper into the code of the extraction framework
* Thinking about the implementation for the first feature (loading RML documents and converting them) 


During the first phase of the project the first feature to implement is the loading of the RML documents and mapping them to the currently used data structure. The current mapping files are stored as an XML file, we want to add the feature of storing them as RML documents. There is an XML parser in the extraction framework (XMLSource singleton) that loads Wiki pages from an XML stream using the MediaWiki export format. I'll need to implement this feature too for RML as a first step. I'll be using the MappingDocHandler [1] to parse the RML documents.

[1] https://github.com/RMLio/RML-MapDocHandler/tree/6b2845f3170662ee0b357f590361f5fd4723d79c
# Gsoc 2016: DBpedia Lookup Improvement
[Demo](http://titan.informatik.uni-leipzig.de:11001/api/search/KeywordSearch?QueryClass=person&QueryString=Berlin&Language=en)
## Project Description:
The DBpedia Lookup is a web service that allows users to obtain various DBpedia URIs for a given label (keywords/anchor texts). The service provides two different types of search APIs, namely

1. Keyword Search:  It allows user to search DBpedia resources based on a string (contains one or more word(s)).

1. Prefix Search:  This module targets to implement auto completion and is able to return resources based on a partial match from the input string.

The lookup service currently returns the query results in XML (default) and JSON formats and works on English language. It is based on a Lucene Index providing a weighted label lookup, which combines string similarity with a relevance ranking in order to find the most relevant matches for a given label.

## Goal
### New Tool
The goal of this project is to develop a new search Module for RDF knowledge bases using Lucene Indexing. This Lookup module can be integrated with the Dbpedia and other RDF knowledge bases/projects requiring search. 

### Existing Lookup 
* **JSON-LD output** - As mentioned, currently the DBpedia lookup returns the output in XML (default) and JSON (by passing an argument). The first task is to add an additional output format, namely JSON-LD, that is a serialisation format for RDF graphs. The JSON-LD module would be independent of the XML output module. The XML is required as a separate module for consistency. The API of the lookup module should be changed to follow the structure of the [Google Knowledge Graph API](https://developers.google.com/knowledge-graph/).


* **i18n Support** - The lookup currently is tweaked to work in English. The hard-coded language parameters should be refactored to be set using configuration files in order to implement the lookup services to be easily adapted to specific languages.

* **API Documentation** - The third task is the development of the new modules (described in point 1 and 2) and the integration with the existing modules using the RESTful API Description Languages, preferably Swagger that is also known as OpenAPI Specification in order to automatically update the documentation for the code along with the versions.


## Task Plan 
### New Tool
The whole task of creating the new search tool has been primarily divided into two phases. 

__Phase 1- Develop the Lucene Index Creator__

In this phase, we will develop a module that can generate the Lucene index for classes, instances and properties from SPARQL end point and RDF dumps. This module will also assign page ranks to each of the resource (classes, instances and properties).


__Phase 2- Enhance Surface Forms with Corpus__

In this phase, we improvise the surface forms by deriving the labels from the text of the corpus and incorporating it in the search module. This phase will also involve evaluation on different knowledge bases. 

### Lookup Code

**TO BE DONE BEFORE MID TERM EVALUATION**

In the existing lookup code we intend to implement the Google KG like interface first. The next task would be to implement the swagger documentation for the lookup code and generation of the static website.

**TO BE DONE AFTER MID TERM EVALUATION**

Implement the i18n for the lookup code.



# Code Repository (In Progress) 
[Autoindex](https://github.com/Kunal-Jha/autoindex.git)


[DBpedia Improvements] (https://github.com/dbpedia/lookup/tree/V2_improvements)

# Tasks Completed

## Dbpedia Lookup
All the above mentioned tasks have been implemented for the lookup code. Currently the new version for ß-testing of lookup is up and running [here](http://titan.informatik.uni-leipzig.de:11001/api/search/KeywordSearch?QueryClass=person&QueryString=Berlin&Language=en).

Instructions to set up the Lookup locally as well as the Query Description can be found [here](https://github.com/dbpedia/lookup/blob/V2_improvements/README.md).

A sample query may look like 

    http://titan.informatik.uni-leipzig.de:11001/api/search/KeywordSearch?QueryClass=person&QueryString=Berlin&Language=en

The following tasks were accomplished for the lookup code:

1. The output of the results can be obtained in the similar format like Google Knowledge Graph by putting the following header.
     
     `curl -H "Accept: application/json+ld" "http://titan.informatik.uni-leipzig.de:11001/api/search/KeywordSearch?QueryClass=person&QueryString=Berlin&Language=en"`

1. The documentation is now maintained through _**swagger.yaml**_ file. Once updated this file automatically generates a static html pages. The file can be copied and viewed on the [Swagger editor](http://editor.swagger.io/#/) giving the details of every module of the code for a better understanding for the developers. 

1. The i18n has now been implemented for three [languages](https://github.com/dbpedia/lookup/blob/V2_improvements/README.md#available-languages) . Further more languages can be added following the [instructions](https://github.com/dbpedia/lookup/blob/V2_improvements/README.md#rebuilding-the-index). The languages can be changed by changing the value of _Language_ parameter to  _"de/es/en"_ for German, Spanish and English respectively. 

1.  The setting up of DBpedia can now be achieved through Docker making it easier for the non-developers to set up the project. The instructions for the same can be found [here](https://github.com/dbpedia/lookup/blob/V2_improvements/README.md#1-using-docker).


## New Tool
1. The **_Phase 1_** of the new tool was completed i.e., the new tool can query and get data from a sparql endpoint for classes, instances and properties and can generate dynamic indexes along with answering the query.
1. Google KG like output was achieved for the new tool too. 


## Weekly Updates 
> The section describes the every week work completed in order to obtain the aforementioned results.

## Week 1: 10 May - 13 May, 2016
1. Conducted an initial idea meeting with Axel and Tim. 
1. Studied and Implemented Examples on Lucene Indexing.
1. Had a close look at [Ginseng](http://ginseng.aksw.org/) and studied a sample indexing [code](https://www.pastery.net/cdbtdj/)
1. Started looking into the papers by Dr Elena Simperl for label for resource as directed by Tim. 


## Week 2: 14 May - 20 May, 2016
1. Read papers by Dr. Elena Simperl for label marking.
1. Made a detailed ToDo List in order to achieve my Phase 1 goal.
1. Tweaked and integrated the code for basic triple indexing into my module.  
1. Studied SPARQL and implemented code for running basic SPARQL queries using Jena API.
 
## Week 3: 21 May - 27 May, 2016
1. Successfully Implemented the input moodule to extract labels, pagerank and uri of classes, instances and properties.
1. Replaced and discussed about the page rank attribute of properties.
1. Generated Lucene index over the classes.
1. Tested the label search for the same. 
1. I still have bugs implementing the same for Instances and properties. I intend to solve them over the next few days.

## Week 4: 28 May - 3 June, 2016
1. Fixed bugs in implementing the index for Instances and properties. 
1. Achieved my June 1 Deadline.
1. Worked on extracting data from RDF Dump.
1. Started looking into swagger for documentation of the tool.

## Week 5: 4 June -  10 June, 2016
1. Implemented the Reading of RDF Dump
1. Changes the interface to look like Google KG API
1. Started documentation of tool using Swagger.

## Week 6: 12 June -  17 June, 2016
1. Set up the Lookup Code
1. Filled my mid term evaluation for Dbpedia doc.
1. Implemented the Google KG look alike interface for Lookup Code

## Week 7: 19 June -  24 June, 2016
1. Implemeted the swagger yaml file for the lookup code.
1. Completed my mid-term Evaluation at GSOC website.
1. Generated static html pages for the Github pages.
1. Almost completed implementing auto deployment of gh-pages using Travis.
1. Tried to implement auto generation of yaml files from code (Not required at the moment). Will require changing of server for the lookup.

## Week 8: 25 June -  1 July, 2016
1. Successfully passed my GSOC midterm evaluation.
1. Cleaned up the code.
1. Started working on the i18n task.

## Week 9: 2 July -  10 July, 2016
1. Completed the i18n Code
1. Started working on wrapping the code in Docker to generate Indexes

## Week 10: 11 July -  16 July, 2016
1. Put the whole dbpedia code in Docker for indexing
1. Cleaned up auto index and fixed KG API look alike.
1. Started implementing generic endpoints feature for auto index
1. Ran the indexer on server and waiting for results.

## Week 11: 17 July -  22 July, 2016
1. Generated Indexes on the server. 
1. Tested and Cleaned the code for the i18n.
1. Updated the ReadMe and the swagger files as per the latest code.
1. Put the lookup code in the container and deployed on the Titan Server. 
1. Participated in answering queries for Lookup project. 

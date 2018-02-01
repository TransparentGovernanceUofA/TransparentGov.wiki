# Project Overview

The University of Alberta hosts various standing GFC committees which discuss issues and make decisions regarding the future of courses, instruction, and policy at the university. The content of these meetings are public record, but as they stand are incredibly difficult to filter and find relevant information for a given topic. 

Therefore, the first objective of this project is to **provide a search service for the minutes of the various standing GFC committees**, to support transparency with the public.

Additionally, a secondary objective is to add a system that will scan these minutes and parse out various topics into a database - enabling basic visualizations and deeper question asking systems to be built upon this one in the future. 


# Project Glossary
**Citizen:** A citizen is anyone who uses the services provided by the application. The citizen is able to perform queries and view it's results. Citizens may have limited knowledge as to what data they can find.  

**Admin:** An admin is anyone who has control of the back end of the application. The admin has the ability to add or remove information that can be queried by a citizen. 

**Member:** A member is anyone who belongs to any governing board or produces the documents. A member is also a citizen, but has inherent knowledge of what can be found through the application.

**Sharepoint:** Repository of all raw data where data dumps originate from. Contains all governance information.

**Data Dump:** Excel files created from Sharepoint. Data dumps contain information regarding committees, members, departments etc.

**Entities:** Words or key phrases a system uses to recognize content.

**Basic Search:** A 1 word search. Results of basic search returned in 2 seconds or less.

**Advanced Search:** Up to a 7 word search. Results of advanced search returned in 5 seconds or less.

**Interactive Visualization:** Display of search results frequency that a citizen or member can interactive with.

# Storyboarding
![](https://github.com/TransparentGovernanceUofA/TransparentGov/blob/master/doc/StoryBoard_UI_Diagram.png)

Please find the UI Navigation Diagram on [this](https://github.com/TransparentGovernanceUofA/TransparentGov/blob/master/doc/StoryBoard_UI_Diagram.png) page.

A similar working example of the visualization can be found [here](https://cdn.rawgit.com/hkelly93/d3-relationshipGraph/master/examples/index.html).

Please note that the visualization for the results page is subject to change. Nevertheless, the _flow_ of the diagram will not change (e.g., advanced search page => results page). 

For the visualization, we are considering the following alternatives:
 1. [Story Map](https://i.ytimg.com/vi/DWR1LbXMImY/maxresdefault.jpg)
    * Every 'story' is a mention; every 'column' is a committee; each month is a 'row'. This way, all meetings across all committees in the same month are in the same row. Selecting a mention will show the user the item he or she is searching for, as opposed to scrolling through a list. 


# User Stories

For this project we decided to use "User Stories" to help clarify and specify the requirements of the project. User stories are short descriptions of actions certain users will take to accomplish specific tasks. This way, if in the final deliverable product if those stories can be accomplished we know that the product requirements have been met. Please view the list of User Stories on [this](https://github.com/TransparentGovernanceUofA/TransparentGov/wiki/User-Stories) page.


# UML Class Diagram
![](https://github.com/TransparentGovernanceUofA/TransparentGov/blob/master/doc/UML_Class_Diagram.png)

Please find the UML Class diagram file on [this](https://github.com/TransparentGovernanceUofA/TransparentGov/blob/master/doc/UML_Class_Diagram.png) page.


# UML Component Diagram
![](https://github.com/TransparentGovernanceUofA/TransparentGov/blob/master/doc/Component_Diagram.png)

Please find the UML Component diagram file on [this](https://github.com/TransparentGovernanceUofA/TransparentGov/blob/master/doc/Component_Diagram.png) page.

Components
* Website - This subsystem handles all components related to the website; the delivery of web pages, retrieving user interactions on the website, and producing visual components that the end-user will see.
  * Webserver - This component handles the delivery of webpages, and the retrieval and delivery of user requests (such as searches), passing them off to the appropriate component to handle.
  * SearchEngine - This component deals with coordinating searches that have been submitted to the site. It passes off the search string, handles the result sets that are returned, and provides the result set to the visualizer to obtain visualizations before returning the complete result set formatted ready for the webserver to deliver.
  * Visualizer - This component handles creating visualizations from a search result set. It produces the appropriate visualization, or in the case of multiple options the requested visualization type, and then returns the visualization in a web ready format.
* AnalysisTools - This subsystem deals with the controlling and analyzing data that has been collected elsewhere in the system.
  * NaturalLanguageProcessor - This component handles the detection and tagging of entities and keywords that are found in unstructured text data provided to it. It returns these tags and meta data in a structured format for other components to use.
  * ElasticSearch - This component handles the storage and searching of keywords and meta data that have been collected by the system.
* IngestionTools - This subsystem handles the intake of raw data from the governance data dumps, this includes both unstructured and structured data.
  * PDFScraper - This component handles obtaining text from PDF files and seperation of individual PDF documents when several are grouped together. It uses the NaturalLanguageProcessor to deal with string of text it finds, and returns structured data and organized split PDFs.
  * DataDumpParser - This component handles obtaining a data dump from a user, understanding where to send the data and when to call other components to transcribe or tag data when needed, and sends the results to be stored.
  * DatabaseManager - This component handles the storage and retrieval of all collected data.

# High Level Diagram
![](https://github.com/TransparentGovernanceUofA/TransparentGov/blob/master/doc/High_Level_Diagram.png)

Please find the UML Component diagram file on [this](https://github.com/TransparentGovernanceUofA/TransparentGov/blob/master/doc/High_Level_Diagram.png) page.

# Technical Resources
* **NLTK** for NLP
* **Elasticsearch** for search
* **pdfquery** for PDF scraping
* **Bootstrap** for HTML/CSS/JQuery
* **D3.js** for visualizations
* **Django** for web framework


# Similar Products
[City of Edmonton Council and Committee Meetings Motions](https://data.edmonton.ca/City-Administration/2013-2017-Council-And-Committee-Meetings-Motions/smk2-dtnx/data)

[Google book search](https://books.google.com/)

[City of Calgary Council and Committee Agendas, Minutes](http://www.calgary.ca/CA/city-clerks/Pages/Legislative-services/Agenda-Minutes.aspx)



# Release Planning

### [[Gantt Chart|Gantt-Chart]]

### Timeline of Major Deliverables

#### Sprint 1: Feb 1
* Requirements Specifications
* UI Navigation Diagram
* High Level Design
* Release Planning
* Project Overview
* Weekly Meetings

#### Sprint 2: Feb 26
* Front-End Prototype
  * Basic UI that can pull data from Elastic Search
  * No filtering
  * No searching
  * [US.12](User-Stories)
* PDF-Scraping
  * Split the pdf docs by section and store in elasticsearch
  * [US.2](User-Stories)
* Natural Language Processing
  * Starting to find keywords from the pdf segments and store in Elastic Search
  * [US.4](User-Stories)
* Databases
  * Elastic Search
  * [US.1](User-Stories)
  * [US.3](User-Stories)



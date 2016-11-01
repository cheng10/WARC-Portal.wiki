#Meetings
* [Client Meeting 1 | September 19th, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#client-meeting-1)
* [Diego Hadoop Meeting | September 23rd, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#diego-meeting)
* [Client Meeting 2 | September 23rd, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#client-meeting-2)
* [TA Meeting 1 | September 27th, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#ta-meeting-1)
* [TA Meeting 2 | October 3rd, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#ta-meeting-2)
* [TA Meeting 3 | October 11th, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#ta-meeting-3)
* [Professor Meeting 1 | October 6th, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#professor-meeting-1) 
* [Architecture Meeting | October 14th, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#architecture-meeting)
* [TA Meeting 4 | October 18th, 2016](https://github.com/cheng10/WARC-Portal/wiki/Meetings#ta-meeting-4)

# Client Meeting 1
## September 19th, 2016 | CSC 3-26

***Attendance: Mate, Cheng, Kevin, Adriano, Meysam, Dr. Qasim***

***

### Topic A: Project Overview
1. Review project document

- Archive.org started archive websites before, and has versions of the website from previous years. Web Archiving takes a snapshot of the website. It takes everything - HTML, CSS, and images - that can help re constitute the whole website. The time machine can help you go back and see old full versions at the website. 
- EG: The wayback machine
- WARC is a standard file format created by archive.org. It's packaged like a zip file, but there are no GUIs to open the things. These files include all typical files
- In terms of crawling, there are ways to scope the crawling, in order to make sure crawling isn't growing and spiralling out.
- Python based libraries to work with the WARC files
- Wayback machine also has a subscription service that allows Libraries to crawl whatever they want.
- Topics of interest lately: Canadian Government, Fort McMurray Wildfires
- webarchives.ca -- describes the entire project
- They have crawled a huge collection of government websites, and they provide comparisons, proximity, and compare how different parties use words in political communication. This can reveal some interesting things.
- We will be provided WARC files to work with. Collections to work with. 
- The information can be used to see themes and patterns
- The WARC files are at Waterloo, Dr. Qasim will get files and provide them to us. 
- Working with text extraction and doing cleanup
- two steps
  - Extract the WARC file and then analyze it. 
  - There will be many versions of the same website, thinking about avoiding duplication and version control.
- There is information in the files that allow for understanding where and when they are from.
- WARCat is a python library to open the files
- We will be given WARC Files for testing or initial tests

### Topic B: Requirements Elicitation
1. Functional Requirements and Features

- Desktop application, running on Windows OR Web App with public access
- Image Extraction: extraction of all images from a WARC File, extracted and downloadable
- Uploading: the user will be able to upload a WARC File, and then be able to navigate into a control panel to analyze the file
- Persistence is not-existence
- Duplicate Text Detection - search 
- Search engine

**Requirement 1:** the user can open a WARC file to extract images out of it

**Requirement 2:** the user can open a WARC file and the program will determine if the same content appears on multiple instances of the same website, and only show one copy of duplicated content. Style is not a matter of importance in this case.

**Requirement 3:** The user will be able to enter a keyword or phrase into a search box to traverse the WARC file, and information matching the term will be displayed to the user.

**Requirement 4:** Using SparkX graph library, the user will be able to show a network graph of the sources in the WARC File

**Requirement 5:** The user will be able to call up a ranking of the most commonly used words in the WARC file

**Requirement 6:** The system will extract archiving dates from HTML files to show the date the file was archived. The date will be shown on search results.

**Requirement 7:** The system will be able to analyze how many times an exact match of a string occurs in the corpus of the article. 

**Requirement 8:** The system will work nicely with Spark-notebook

2. Quality Requirements

Cancelled -- questions need to be answered before this discussion

### Topic C: Deadlines and Schedule
1. Deliverables

To be determined.
	
### Topic D: Logistics

1. Collaboration from other programmers

Non-existent

2. GitHub

Collaborators will email usernames.

# Diego Meeting
## September 23rd, 2016 | CSC 3-26

***Attendance: Mate, Cheng, Kevin, Diego***

***

Hadoop is offline framework so cannot do real time analytics.

Spark Apache can be used in real time. 

Hadoop has a bunch of scheduled jobs which it uses to populate a database. Webpage then talks to a backend which queries the database. 

Ask Eleni for more resources regarding higher file size and more machines.

Probably make Django backend, web front end (leaning towards React), and Hadoop running on server. All on one server for now.

# Client Meeting #2
## September 23rd, 2016 | Cameron

***Attendance: Adriano, Cheng, Kevin, Dr. Qasim***

***

browsing has filters

Uploading: select which warc files you want 

User auth: perform all computation and store in backend

Landing: similar to webarchive.ca and webarchive.prg.uk

Images: separate image search. Any image that has fire in name or metadata. Do not search documents. 

tf-idf: search only through a collection or everything.

collection = units for individuals. Could have one or more warc file.

Login to keep user's own collections. Bare minimum admin login.

n-gram not as high priority. tf-idf is high priority.
Priority is tf-idf, basic searching, image extraction, dupes then linkgraph and n-gram graph are low

link graph get back to us

Spark notebook: GONEZO

real tiem queries: no need right now.

Publishing date of the website not crawl date.

Search filters.

# TA Meeting 1
## September 27rd, 2016 | CSC

***Attendance: Adriano, Cheng, Kevin, Mate, Meysam***

***
Feedback will be released soon, after vetting from Dr. Stroulia.

Wiki is very organized +1

At a very high level of detail, this means:
1) uploading the data (WARC files) to HDFS and unzipping them
2) developing a set of map-reduce processes to analyze the files (we will have to unzip the WARC archives before hand) and collect meta-data about them like
- image properties (dates, sizes, captions, color histograms) - http://hipi.cs.virginia.edu/ (may be an overkill)
- HTML files (dates, sizes, headers, word histograms, n-grams) -see http://www.ibm.com/developerworks/library/bd-mapreduce/
- ...
3) developing a typical web-based application to search through the extracted data (which should be stored in a database like MySQL likely)

Talked about MAP REDUCE

React front end
Django / Python back-end
MySQL database

S2 requirements 
* UML
* Requirements
* Front End -- Walking skeleton
* Project Management: manage the user stories, and plan it around midterms. Task assigned plan for the third sprint! 

For the next sprint, we are expected to learn everything. Learn the minimum amount to get your hands dirty with the specialization. Next week is the learning week.

# TA Meeting 2
## October 3rd, 2016 | CS

***Attendance: Mate, Adriano, Meysam***
***

* Spent the week getting accustomed to all the pieces of the 
* Need HDFS installed and ready on the server
* Using MapReduce to comb through the WARC files
* REACT and Django are created, but they are not talking yet
* Next Sprint: Developing first version of code 
* Design: a structure to persist all of the information included in the analysis of a WARC file, to suit the requirements
* System needs to be able to Cache pre-processed WARC files, so that re-processing is not done
* Script to go through all uploaded WARCs upon initialization?
* 

# Professor Meeting 1
## October 6th, 2016 | CS

***Attendance: Mate, Adriano, Cheng, Eleni***
***

* Purpose of meeting to catch up
* She wants real dataset from client
* Wants us to be ambitious if we can 
* IBM Watson integration
* Really wants us to tell a story with our data

# TA Meeting 3
## October 11, 2016 | CSC 3-26

***Attendance: Mate, Adriano, Cheng, Kevin, Meysam***
***

* Diagrams are being worked on
* Last week was learning and starting the diagrams
* Server is set up (Django and React)

To Do:  
- [x] Need to put the DB model into Django
- [x] setup MySQL to work with Django
- [x] Need to implement communication between Django and React ends: using REST api
- [ ] make sure frontend talks to backend correctly: REST api not fully implemented 
- [ ] finish UML diagrams
- [ ] do no put logic in controller

# Architecture Meeting
## October 14, 2016 | ATH 4-26

***Attendance: Mate, Adriano, Cheng, Kevin, Meysam, Diego, Eleni***
***
### Agenda
* Hadoop - confirm that we need more nodes
* Cybera process for getting more nodes
* Hadoop - Class based / object oriented? How to do a class diagram.
* Watson - API calls and resource usage
* Requirements - Focus on core functionality.
* Schedule meeting with Diego for a detailed discussion of Hadoop and implementation.

# TA Meeting 4
## October 18, 2016 | CSC 3-26

***Attendance: Adriano, Cheng, Kevin, Meysam***
***
* Good understanding of the component design
* Good ER Diagram and good understanding of the Logical Domain
* Trouble with class diagram
* Design is updated and complete 
* React front end is up and running at warc.tech
* Django is running, but logic is not ready
* WARCBASE is installed, tested, and running
* OPENWAYBACK is running, but not tested
* Image Processor is not decided yet
* Plan is good!
* 

# TA Meeting 5
## October 25, 2016 | CSC 3-26

***Attendance: Adriano, Cheng, Kevin, Mate, Meysam***
***
- Currently working on the infrastructure of three user stories: warc files processing
- Met the client last week to define the MVP
- To Do: finish 50% of the MVP in this sprint
- Do major tests along with the development


# TA Meeting 6
## Nov 1st, 2016 | CSC 3-26

***Attendance: Adriano, Cheng, Kevin, Mate, Meysam***

- 2 of 3 user stories done
- need to deploy openwayback  
- need to finish all user stories  
- need to test, not mandatory to test the logic, just use selenium to do automation test  
- have to have language specific documentation for major component, like javadoc (in our case: python)  
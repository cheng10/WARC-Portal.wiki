## Project Overview

## Project Glossary
ARC is a file format for storing web crawls as sequences of content blocks. It was developed in 1996 by Internet Archive  
WARC = Web ARChive

## Storyboarding

## User/ Use Cases

Requirement 1: the user can open a WARC file to extract images out of it

Requirement 2: the user can open a WARC file and the program will determine if the same content appears on multiple instances of the same website, and only show one copy of duplicated content. Style is not a matter of importance in this case.

Requirement 3: The user will be able to enter a keyword or phrase into a search box to traverse the WARC file, and information matching the term will be displayed to the user.

Requirement 4: Using SparkX graph library, the user will be able to show a network graph of the sources in the WARC File

Requirement 5: The user will be able to call up a ranking of the most commonly used words in the WARC file

Requirement 6: The system will extract archiving dates from HTML files to show the date the file was archived. The date will be shown on search results.

Requirement 7: The system will be able to analyze how many times an exact match of a string occurs in the corpus of the article.

Requirement 8: The system will work nicely with Spark-notebook 

## Technical Resources
http://hadoop.apache.org/ - Hadoop guide  
http://hipi.cs.virginia.edu/ - Image properties  
http://www.ibm.com/developerworks/library/bd-mapreduce/ - Map Reduce Resource  
https://github.com/lintool/warcbase - WARCbase github  
http://webarchives.ca/about - Web archive (WALK)  
http://warc.readthedocs.io/en/latest/ - Python Library for warc  

## Similar Products
# The Software-Design Document

## Overview

* uploading the data (WARC files) to HDFS and unzipping them
* developing a set of map-reduce processes to analyze the files (we will have to unzip the WARC archives before hand) and collect meta-data about them like
   - image properties (dates, sizes, captions, color histograms) - http://hipi.cs.virginia.edu/ (may be an overkill)
   - HTML files (dates, sizes, headers, word histograms, n-grams) -see http://www.ibm.com/developerworks/library/bd-mapreduce/
   - Create a link graph which shows how the website branches and uses other websites sources  
   - PDF files and their corresponding meta-data  
* developing a typical web-based application to search through the extracted data (which should be stored in a database like MySQL likely)

## Outline
![Architecture](https://github.com/cheng10/WARC-Portal/blob/master/_doc/highlevelarcv1.png)
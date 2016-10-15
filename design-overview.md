# The Software-Design Document

## Overview

Our system operates on a cluster of servers where attached storage exists. Initial combing through the attached storage volume finds WARC files that are then taken into the system. Inside the system, HDFS (Hadoop) is utilized to store data in preparation for processing. A package called WARCBASE is used to crawl through the file and utilize a set of analysis tools to provide insights into the contained information. These insights, in the form of metadata, is sent through Apache SQOOP, and is stored in a MySQL database. Our suite also includes a Web App, designed with a Django back end and React JS front end, which can allow users to search through the information extracted from WARC files, including images and metadata. 

## Major Elements
 
* Hadoop (including HDFS) - http://hadoop.apache.org/
* WARCBASE - http://lintool.github.io/warcbase-docs/
* OpenWayback - https://github.com/iipc/openwayback
* SQOOP - http://sqoop.apache.org/
* MySQL
* Django
* React JS

## (Possible) Minor Elements

### Additional Analysis
* Watson API <?> -- https://new-console.ng.bluemix.net/catalog/?category=watson
* HIPI <?> -- http://hipi.cs.virginia.edu/
* Stanford NLP <?> -- http://nlp.stanford.edu/ner/


## Outline
![Architecture](https://github.com/cheng10/WARC-Portal/blob/master/_doc/highlevelarcv1.png)
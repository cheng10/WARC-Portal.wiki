## User Stories

### Access
##### User Story 1: As a User I want to access the WARC portal through my browser so that I can use it in any environment.
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | Create a web application that allows for interaction with our analytical tools. |
| **Related Artifacts** | |
##### Test Cases
* Host web server at a certain URL and ensure that it responds with a 200 OK and our application.

##### User Story 2: As a User I will to access the interface in a Spark notebook so that I can explore and analyse the portal. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | Make sure features are usable with Spark Notebook. |
| **Related Artifacts** | |
##### Test Cases
* Query the web server with a request to search through the WARC collections. Repeat in the Spark notebook and check that both responses are the same.

### Search and Browsing
##### User Story 3: As a User I want to be able to browse through a list of archived web pages of a WARC collection. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | User should be browse through web pages that will be presented on the main page. |
| **Related Artifacts** | |
##### Test Cases
* Create a WARC collection and upload it to the web server. Browse the list of web pages and ensure that only the sample collection is there.
*Delete all collections and ensure there are no archives available to browse.

##### User Story 4: As a User I want to be able to search through a list of archived web pages by entering a search query. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | The user should be able to search for specific web pages by entering a keyword which matches a word in the web page's content or by URL or date. |
| **Related Artifacts** | |
##### Test Cases
* Create a sample WARC collection containing a unique phrase. Query the archives with the phrase and ensure that the matching webpage is returned.
* Create a sample WARC collection that does not contain a certain URL or phrase. Query the archives with this phrase and ensure that no matches are returned.

##### User Story 5: As a User I will not see duplicate archived pages when searching through the web archives. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | When browsing, should not see pages that are the same. This means that the body of the HTML page matches the HTML page of another. Different style sheets with the same body content do not constitute as different pages. |
| **Related Artifacts** | |
##### Test Cases
* Create a sample WARC collection containing multiple links to the same archived page. Search for this page with multiple archives and ensure only one page is returned.

##### User Story 6: As a User I should be able to see the date when a webpage was crawled. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | We should extract the date the page was crawled form the WARC file and display the date the page was extracted in the search results. |
| **Related Artifacts** | |
##### Test Cases
* Create a sample WARC collection with known dates of when they were crawled through and ensure these dates match with all the pages displayed in the list of archives.

### Analysis
##### User Story 7: As a User I can look through the extracted images from a webpage and look at the metadata. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | 	The user should be able to see the metadata of all images displayed on the page. This includes location, dates, captions. |
| **Related Artifacts** | |
##### Test Cases
* Create a sample WARC collection with an image and ensure that the image is extracted and viewable.
* Create a sample WARC collection with an image with known metadata and ensure that the extracted image's metadata matches with the expected metadata.
* Create a sample WARC collection with no images and ensure that no images are extracted.

##### User Story 8: As a User I should be able to see a visualization of the link graph of the network in a collection. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | We will create a graph where the nodes are the web pages and the edges are whenever a web page links to another web page. Look into using GraphX to create this visualization in conjunction with the existing Warcbase link graph extraction functionality. |
| **Related Artifacts** | |
##### Test Cases
* Create a sample WARC collection and ensure that a visualization can be created.

##### User Story 9: As a User I will be able to see the most used unique words in a given page as a graph. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | Create a tf-idf module to display a table or histogram with most used unique words in a page. |
| **Related Artifacts** | |
##### Test Cases
* Create a WARC collection containing one page with a known number of words used. Ensure that the analyzed graph matches the expected counts of words used.

##### User Story 10: As a User I will be able to see a visualization (n-gram graph) of n number of search terms which charts the monthly occurrence of the search term or phrase over time from a given page and analyze it <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | Create a n-gram graph which will be displayed in the webpage. |
| **Related Artifacts** | |
##### Test Cases
* Create a WARC collection containing known frequencies of word usage across a page and across their times. Create a n-gram graph with known used words and ensure that the visualized graph contains the expected frequencies
* Create a WARC collection containing known frequencies of word usage across a page and across their times. Create a n-gram graph with known unused words and ensure that the visualized graph is empty.

##### User Story 10: As a User I will be able to drill into a n-gram graph and see number of frequencies and documents that contain the phrases. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | User should be able to deep dive into the graph and see the frequencies of which search terms are used and which pages use them.|
| **Related Artifacts** | |
##### Test Cases
* Create a n-gram graph for a WARC collection with known frequencies and page usage and ensure the graph matches the expected frequencies.
* Create a n-gram graph for a phrase that is unused and ensure that you cannot drill down further.
 
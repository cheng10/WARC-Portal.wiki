## User Stories
https://trello.com/b/CMiVyXtL/warc-portal
## Login
#### User Story 1: As a User I want to be able to login so that I can see my collection of WARC files <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | User should be browse through web pages that will be presented on the main page. |
| **Related Artifacts** | |
##### Test Cases
* Create a test user and try to log in. Ensure authentication was successful.
* Enter a wrong user/pass and ensure authentication failed.

### Search and Browsing
#### User Story 2: As a User I want to be able to see a page with a list of all archived web pages. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | User should be browse through web pages that will be presented on the main page. |
| **Related Artifacts** | |
##### Test Cases
* Create a WARC collection and upload it to the web server. Browse the list of web pages and ensure that only the sample collection is there.
*Delete all collections and ensure there are no archives available to browse.

#### User Story 3: As a User I want to be able to click on a archived webpage in the list and browse through the archived webpage. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | Also called temporal browsing. See wayback machine. |
| **Related Artifacts** | US2 |
##### Test Cases
* Click on a item on the list and it ensure it links to the archived webpage.

#### User Story 4: As a User I want to be able to search through a list of archived web pages by entering a search query. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | The user should be able to search for specific web pages by entering a keyword which matches a word in the web page's content or by URL or date. |
| **Related Artifacts** | US2 |
##### Test Cases
* Create a sample WARC collection containing a unique phrase. Query the archives with the phrase and ensure that the matching webpage is returned.
* Create a sample WARC collection that does not contain a certain URL or phrase. Query the archives with this phrase and ensure that no matches are returned.

#### User Story 5: As a User I want to be able to search through a list of images contained in the web archives. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | The user should be able to search for specific images using a keyword or phrase. This keyword must match a word in the image's metadata. Do not include images do not match but might be on a document that contains the keyword or phrase. |
| **Related Artifacts** | |
##### Test Cases
* Create a sample WARC collection containing images with a specific word in the metadata. Search with the specific keyword and ensure all images in the collection appear in the list.
* Search using a word that is not contained in the WARC 

#### User Story 6: As a User I want to be able to filter on the list by type of file (PDF, HTML, Image) and domains. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | There should be a filter on the side which we contains checkboxes for the filters. |
| **Related Artifacts** | US2 |
##### Test Cases
* Create a sample WARC collection containing PDFs. Filter on PDFs and ensure each item in the collection is shown on the page. Filter on HTML and ensure no HTML files are shown.
* Create a sample WARC collection containing HTML files. Filter on HTML and ensure each item in the collection is shown on the page. Filter on PDFand ensure no PDF files are shown

#### User Story 7: As a User I should be able to see the date when a webpage was published. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | Archived webpages in the list should show the publishing date. |
| **Related Artifacts** | US2 |
##### Test Cases
* Create a sample WARC collection with known dates of when they were crawled through and ensure these dates match with all the pages displayed in the list of archives.

### Analysis
#### User Story 8: As a Registered User I should be able to create a subset of all archived WARC files called a collection. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | These Collections should contain WARC files that the user selected and the user can then search, run visualizations, and filter on only these WARC files. |
| **Related Artifacts** | US1 |
##### Test Cases
* Create a set of WARC files and select them to create a collection. Ensure this collection is listed and contains the set of WARC files selected.
* Create a collection of a registered user. Ensure another registered User cannot see the first user's collection.
* Create a registered user. Ensure there are no custom collections created.

#### User Story 9: As a Registered User I should be able to select my collection and only search through the collection. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | These Collections should contain WARC files that the user selected and the user can then search, run visualizations, and filter on only these WARC files. |
| **Related Artifacts** | US1 |
##### Test Cases
* Create a set of WARC files and select them to create a collection. Ensure this collection is listed and contains the set of WARC files selected.
* Create a collection of a registered user. Ensure another registered User cannot search through the first user's collection.
* Create a collection. Search through the list of archives and ensure only the WARC files in the collection show up.
* Create a collection. Create a visualization and ensure only the WARC files in the collection are analyzed.

#### User Story 10: As a User I will be able to see the most used unique words in a given page as a graph. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | Create a tf-idf module to display a table or histogram with most used unique words in a page. |
| **Related Artifacts** | |
##### Test Cases
* Create a WARC collection containing one page with a known number of words used. Ensure that the analyzed graph matches the expected counts of words used.

#### User Story 11: As a User I want to be able to click on searched images and look at the metadata. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | User should be click on searched through images. |
| **Related Artifacts** | |
##### Test Cases
* Create image with known metadata and ensure that the metadata displayed is as expected.

### Low Priorities

#### User Story 12: As a User I should be able to see a visualization of the link graph of the network in a collection. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | We will create a graph where the nodes are the web pages and the edges are whenever a web page links to another web page. Look into using GraphX to create this visualization in conjunction with the existing Warcbase link graph extraction functionality. |
| **Related Artifacts** | |
##### Test Cases
* Create a sample WARC collection and ensure that a visualization can be created.

#### User Story 13: As a User I will be able to see a visualization (n-gram graph) of n number of search terms which charts the monthly occurrence of the search term or phrase over time from a given page and analyze it <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | Create a n-gram graph which will be displayed in the webpage. |
| **Related Artifacts** | |
##### Test Cases
* Create a WARC collection containing known frequencies of word usage across a page and across their times. Create a n-gram graph with known used words and ensure that the visualized graph contains the expected frequencies
* Create a WARC collection containing known frequencies of word usage across a page and across their times. Create a n-gram graph with known unused words and ensure that the visualized graph is empty.

#### User Story 14: As a User I will be able to drill into a n-gram graph and see number of frequencies and documents that contain the phrases. <a name=uc1 />
|  Category | Description |   
|---|---|  
| **Assigned To** | No one |
| **Description** | User should be able to deep dive into the graph and see the frequencies of which search terms are used and which pages use them.|
| **Related Artifacts** | US11 |
##### Test Cases
* Create a n-gram graph for a WARC collection with known frequencies and page usage and ensure the graph matches the expected frequencies.
* Create a n-gram graph for a phrase that is unused and ensure that you cannot drill down further.
 
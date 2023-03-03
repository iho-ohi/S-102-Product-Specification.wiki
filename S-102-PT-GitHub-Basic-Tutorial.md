# Creating a GitHub account
To fully participate in the S-102 PT repository, you will need a GitHub account. Navigate to [https://github.com/join](https://github.com/join) to go through the process.

# Branch structure

![S-102 PT Repository Branch Structure](https://user-images.githubusercontent.com/31776042/222794493-ab598219-ae86-40cc-a058-6fc66e1c4b13.png)
_Figure 1 - Diagram of the branch structure of our repository_

* Our repo has **main** and **Developing** branches. Work currently in progress goes in the **Developing** branch.
* Figure 1 above shows the structure within the **Developing** branch. Items in gray are beyond the scope of this basic tutorial.
* The **sources** folder is divided into different versions. Work currently in progress goes in the newest version (now **2.2.0**).
* The version folder holds:
    - **images** -- Figures are uploaded here. The relevant document part will link to this location.
    - **sections** -- This folder contains 1 .adoc file for each section of the specification.
    - **document.adoc** -- This document is a simple .adoc preview to stitch together the entire specification. If a file is added, deleted, or renamed in the **sections** folder, the links in this document must change accordingly.

# Viewing and editing content

* In the **sections** folder, click on a filename to show the partially rendered document.
    - See [04-data_content_struct.adoc](https://github.com/iho-ohi/S-102-Product-Specification/blob/Developing/sources/2.2.0/sections/04-data_content_struct.adoc) as an example.
    - Figures will display, but clause numbers, etc., will not compute correctly until the whole specification is assembled.
* Clicking on **Raw** shows the raw text used to encode the document.
* Clicking on ![Edit icon](https://user-images.githubusercontent.com/31776042/222794661-ab975b3b-4761-4d87-b809-a0e86fa0e5e2.png) opens a text editor for the document.

# Pull requests
* When a set of edits (to one or more files) has been finished, a collaborator will open a _Pull request_. The _Pull request_ page for our repo is [here](https://github.com/iho-ohi/S-102-Product-Specification/pulls).
* A _Pull request_ is a request for the changes in the **Developing** branch to be merged into the **main** branch. It contains:
    - _Comments_ -- commentary from reviews and other involved people
    - _Commits_ -- changes to the text files (where each change is a _commit_)
    - _Checks_ -- results of the automatic process that will build the specification from all the constituent text files

# Issues
* Issues are used to track and comment on items of interest. They can be found [here](https://github.com/iho-ohi/S-102-Product-Specification/issues).

# Generating documents
1. Step 1 ([video demo](https://drive.google.com/file/d/15r9J5_AgT0nK-5IzWE6YdE0GiRvwl60y/view?usp=share_link))
* Go to the _Pull request_ from which you want to generate documents.
* Click **Checks**.
* If the artifact **github-pages.zip** is available for download, download it and proceed to Step 3.
    - Keep in mind that artifacts have a limited lifetime. Consequently, they may need to be regenerated in order to download them.
* If **github-pages.zip** is not available, proceed to Step 2.

2. Step 2 ([video demo](https://drive.google.com/file/d/1NQ0UWV7aTrKycREOEMH8aBSr09M51WEH/view?usp=share_link))
* If the _Build_ process has not already begun, start it by clicking **Re-run All Jobs**.
* The process will take around 6 minutes to complete. See Figure 2 below as an example of the results of the completed process.
* Click on **Artifacts**, and download **github-pages.zip**. Proceed to Step 3.

![Example of the results of the completed Build process](https://user-images.githubusercontent.com/31776042/222794848-e04f3262-2e6a-46ec-b95c-80b3b80288ac.png)
_Figure 2 -- Example of the results of the completed_ Build _process_

3. Step 3 ([video demo](https://drive.google.com/file/d/1TsS_eKwsbKxKTqE0vDp0mjnenACY5sSK/view?usp=share_link))
* Using [7-zip](https://www.7-zip.org/download.html) or your favorite archive program, unzip **github-pages.zip**.
* Again using _7-zip_, extract **archive.tar**.
* Generated documents will be found in **Documents/2.2.0**.

# Generating documents -- alternate method
* Another method for generating documents uses a locally installed instance of _Metanorma_.

* Advantages:
    - Greater control over generation process
    - Neither _commit_ nor _Pull request_ necessary to generate documents
* Disadvantages:
    - Non-trivial install process
    - Requires greater expertise
* See [Setting up Metanorma](https://www.metanorma.org/install/) and [S-102-Product-Specification Readme](https://github.com/iho-ohi/S-102-Product-Specification#readme ) for further info.
## How To Add a Concept
New concepts can be added within the "Concepts" tab of the Concept Library.,

To add a new concept, click the "Add new concept" button:
![image2021-10-26_11-48-52](https://user-images.githubusercontent.com/25940388/157698968-801396eb-54cc-44fa-ac88-831e792b7d7e.png)

The User will be presented with a blank Concept form that will capture all of the details about the proposed concept. 

All mandatory fields are highlighted with a  *
![image2021-10-26_11-53-40](https://user-images.githubusercontent.com/25940388/157699166-194bf89e-9098-4243-8e5d-55bec6f029d7.png)
![image2021-10-26_11-55-0](https://user-images.githubusercontent.com/25940388/157699330-8d3691f2-148a-4864-b618-0d07f23fda94.png)
![image2021-10-26_11-55-49](https://user-images.githubusercontent.com/25940388/157699339-2fa0bff5-7313-42ec-8947-aeb869fbf53b.png)

The first section of the form covers the Concept name.

The second section of the form covers documentation items describing the meaning, authorship, validation, etc. of the concept. This section must be completed and saved, with at least the mandatory fields ( * ) filled in, before any codes can be added to the concept.

Tags can also be added in order to group or associate multiple concepts. A tag must be valid and must already exist in the system for it to be visible. Typing in the tag field will provide an auto populated list which will display all valid tags relevant to that being entered.  A tag can then be selected from the dropdown list.
![image2021-10-26_11-58-26](https://user-images.githubusercontent.com/25940388/157699480-0a999f37-ed8e-409c-adbb-01a366c14191.png)

The third section covers permissions. This section will show who created the concept and, therefore, who owns it. Only the owner can modify permissions on a concept. There can be only one owner of a concept, but the owner has the ability to assign ownership to someone else. This may be useful if they are no longer actively involved in working on it.

A concept can also be associated with a group. Groups can be set up for a project that wants to work together and share concepts within their team, but does not want to share the work more widely yet. Groups are currently set up manually by the Concept Library administrators. Please contact us via the SAIL Helpdesk if you would like a concept library group set up.

The owner always has full access to the concept and the owner can also choose to assign view or edit permissions to the group (if applicable), as well as everyone. Note that "everyone" means everyone with a log in to the Concept Library tool. This does not make the concept publicly available on the web. In the future, we plan to create a way to publish concepts on the web, but it won't be via this "everyone" permission setting. It will be a new feature, and all users will have the chance to make a decision on what material to publish.

Changes to permissions apply to all versions of a concept. If you previously shared your concept, but then remove this access, all previous versions are no longer visible within the library. (Of course, someone may have already downloaded and used the concept, something that the tool cannot prevent).

The Concept needs to be saved before adding any components. - click the Save Concept button 
![image2020-5-21_13-33-18](https://user-images.githubusercontent.com/25940388/157699816-ac3aa27d-f26a-45d2-9131-bcfecbe28d27.png)
The following message is then displayed: 
![image2020-5-21_13-35-4](https://user-images.githubusercontent.com/25940388/157699944-53ca69cc-acde-48c9-9ad5-431ae35bb07a.png)
## Components: Adding Codes
Once the basic documentation is saved components can then be added via the Add button which is now displayed.

Each component will have the attribute "Add Code / Remove Code" which means add/remove the component's code from the final concept code list. If a code is under "Remove Code" once and under "Add Code" many times, it will be excluded from the final code list.
![image2020-5-21_13-36-43](https://user-images.githubusercontent.com/25940388/157872751-7d21b982-86e9-4f23-af41-7221fb722c5e.png)

**1)  Select codes individually + import codes** - This type allows the user to manually select which codes will be added. This is done either by a search for codes, and then selecting which codes from the search results to include; or by uploading a CSV.

* Search existing codes tab - this allows searching either the code or the description. Two types of search are allowed. 
* Simple search implements a syntax like SQL like. % matches any characters, while _ matches any one character. To search for a string containing a particular word, use an expression such as %diabetes%. Simply searching for "diabetes" will only match a field whose exact contents is just the word diabetes. More information on SQL Like can be found [here](https://www.postgresql.org/docs/8.3/functions-matching.html) (the section on "Like" only).
* POSIX regex implements a full (POSIX extended) regular expression syntax, allowing matching by powerful, flexible rules. There are many documentation and tutorial resources online for regexes. [Wikipedia's summary](https://en.wikipedia.org/wiki/Regular_expression#POSIX_basic_and_extended) is a useful starting point.  

Once information entered click the ![image2020-5-21_13-52-20](https://user-images.githubusercontent.com/25940388/157873514-95e55ea2-5ec2-4ea7-8f76-debad4c5b899.png) button and the results will be displayed
Once the search returns the codes you are interested in, select which codes you want to include by ticking the boxes, and save the component to include them using the 
![image2020-5-21_13-56-24](https://user-images.githubusercontent.com/25940388/157873556-f17de9f5-74cc-4d06-8007-e53bd91b2c74.png) button.

![image2020-5-21_13-51-26](https://user-images.githubusercontent.com/25940388/157873949-d549543b-9aa5-4595-91cf-b7fd4f0c7ec9.png)
![image2020-5-21_13-51-26 (1)](https://user-images.githubusercontent.com/25940388/157873973-dfcfa772-0a62-440b-a84d-fdf08f6affa8.png)

* Upload codes from CSV tab - Click on the upload CSV tab, and you can select and load a CSV file with two columns (code and description). You can also select whether the file has column headings (which will exclude the first row).
![image2020-5-21_13-58-23](https://user-images.githubusercontent.com/25940388/157874101-45dd95a4-757f-44ae-8368-528047bbc796.png)

Once saved the user is returned to the Concept page and the component has been added to the concept.
The user can update the component and rerun search to add new codes, upload another csv and remove some older codes
![image2020-5-21_13-57-9](https://user-images.githubusercontent.com/25940388/157875633-52a2ff26-982f-4215-aa1c-3389b4e9abf5.png)

**2)  Expression match - **This type also allows finding codes by a search, as described in the previous section, but all codes that match the search will be included. If you do want to include all codes that match, using this type is preferable, as it will result in a simpler rule defining your concept

**3)  Query builder -** With this type, multiple rules that define a concept can be entered. The rules can be logically combined with AND and OR, as well as negated with NOT. The drop down box allows you to select any column in the lookup table to apply rules to. Future development will provide more information on what the lookup table contains, in order to make this more useful. "Add group" adds another level in the logic (similar to adding parentheses in a logical statement). "Get SQL" shows you the equivalent SQL where clause to the rules that have been defined, while "get codes" applies the search and actually looks for codes.
![image2020-5-21_14-8-2](https://user-images.githubusercontent.com/25940388/157876726-f59c074a-7af6-4306-b454-a3b48c0c52c8.png)

**4) Concept -** A concept can include codes from one or more other concepts, allowing hierarchical relationships to be defined (for example, an "Any Diabetes" concept could be defined which includes concepts for type 1 diabetes, type 2 diabetes, etc.). This type provides a search field to find existing concepts to add, with autocomplete (only showing concepts you have access to). However, it may be useful to first browse the concepts to find the one you want (noting the ID if there are several similar concepts), before adding it here.
![image2020-5-21_14-47-51](https://user-images.githubusercontent.com/25940388/157876805-7e76d253-79d4-4902-9088-8e1e0e9d66f8.png)
![image2020-5-21_14-50-5](https://user-images.githubusercontent.com/25940388/157876820-8191f646-22be-4d4b-a112-1e32d9cb0418.png)
The below example shows multiple components having been added to a Concept
![image2020-5-21_14-53-0](https://user-images.githubusercontent.com/25940388/157876876-451fef8e-8731-4635-9f68-1c6ab0e70bba.png)
A version of the concept is saved automatically each time a component is added; it's not necessary to click the save concept button again after creating components.
## Change History
Every time you make a change and save a component or the overall concept, a new version is generated in the change history. You can view versions by clicking on the magnifying glass in the history. It is also possible to view previous versions of a concept and to download and use the codes.

It is also possible to return to an older version of the concept by using the "revert" button in the historical view. This creates a new, latest version that is identical to the older version. this does not wipe out any of the history of what you have done.

It is not possible to edit an older version: first you must revert to make it the latest, and then it can be worked on again as normal..
![image2020-5-21_14-52-5](https://user-images.githubusercontent.com/25940388/157877063-87ad15ed-8ecc-4a25-824b-e131cfa96534.png)
Reverting back to the concept History ID 19370 without PHE00082 added.  Open version 19370 using the magnifying glass against the version
![image2020-5-21_14-55-19](https://user-images.githubusercontent.com/25940388/157877138-eb3db64b-ff49-4246-b168-f70ebdb977e5.png)

Click on the ![image2020-5-21_14-59-24](https://user-images.githubusercontent.com/25940388/157877211-5a066b14-c9ed-46a2-9162-c1fe5f422822.png) button and the following screen is displayed:
![image2020-5-21_14-57-1](https://user-images.githubusercontent.com/25940388/157877269-5ab27383-ed1a-4e01-8be6-96fde0c53238.png)

Click on ![image2020-5-21_14-59-39](https://user-images.githubusercontent.com/25940388/157877359-fa8ec32a-fe85-4a79-ab04-2f8b8aa4a374.png) button again and message indicating that the revert has been successful.

![image2020-5-21_14-57-33](https://user-images.githubusercontent.com/25940388/157877442-64a8258f-9406-44ae-89a3-726da23528c0.png)
![image2020-5-21_14-58-7](https://user-images.githubusercontent.com/25940388/157877469-9bbde419-16ee-4bc5-b8d6-4898149531b1.png)
## Fork
Any user who has permission to view a concept can copy it to a new, identical concept using the ![image2020-5-21_15-2-4](https://user-images.githubusercontent.com/25940388/157877679-b28fa35d-1ae5-4661-89c6-5c440bf91805.png) button (this can be done either to the latest version or an older version of a concept).  When fork is selected the user is presented with the below screen

![image2020-5-21_15-2-37](https://user-images.githubusercontent.com/25940388/157878041-29061cc7-2661-4287-8d8f-e50c41b918ff.png)

Clicking Fork again will create a copy and the message below will be displayed following successful copy completion.  
![image2020-5-21_15-3-11](https://user-images.githubusercontent.com/25940388/157878112-62e63bb6-5ade-460c-9714-aec735b0e59d.png)

The Concept ID in the message is a hyperlink so clicking on the new Concept ID will open the new version in Edit mode allowing for Concept Name etc to be updated

![image2020-5-21_15-35-45](https://user-images.githubusercontent.com/25940388/157878363-d5265249-23e4-4a11-95f2-c3187e755635.png)

![image2020-5-21_15-36-9](https://user-images.githubusercontent.com/25940388/157879520-68bb9564-0aae-4748-a24c-f5faef61d5a5.png)
## How To Edit a Concept
An existing concept (which you have permission to edit) may be edited by clicking the pencil button in its row, or clicking the edit button after viewing the concept.
![image2020-5-21_15-50-5](https://user-images.githubusercontent.com/25940388/157879728-76e2a109-2ed7-498b-87f9-ebe97a0c925a.png)

Once in edit mode, user is able to update any aspect of the Concept including the components.  Clicking on the pencil next to the component will allow the user to edit the components allowing additional codes to be added or for some to be removed.

![image2020-5-21_15-55-26](https://user-images.githubusercontent.com/25940388/157879828-02bab8bb-3c5d-409e-bce6-bc56d6f7b6f6.png)

Once Updated and saved, a new version of the Concept is created

![image2020-5-21_15-56-25](https://user-images.githubusercontent.com/25940388/157879909-9165e5a7-4dcf-4c7b-be0e-72417e99466e.png)


**US 01.01.01**

As a patient I want to record my problems, each denoted with a title, date started, and a brief description.

**US 01.01.02 (added 2018-02-14)**

As a patient, I want the maximum length of the task title to be at least 30 characters.

**US 01.01.03 (added 2018-02-14)**

As a patient, I want the maximum length of the task description to be at least 300 characters.

**Use Case 1:**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Record problems to task     |
| Trigger | Patient would like to record their health problems     |
| Precondition| Patient knows the title for the task with maximum character length of 30, brief description of the task with maximum character length of 300, and date started of the task. |
| Postcondition | Task is recorded and added to patient      |
| Flow | 1. Patient wants to record problem<br/>2. App prompts patient for title, date when problem started, brief description  of the problem <br/>3. Patient enters the information <br/>4. App saves the information regarding the problem|
| Exception | 3.1. Patient doesn't input information into mandatory text fields and/or inputs invalid character and/or goes over character limit for title and/or description <br/> 3.2. App prompts user to input missing or invalid information <br/>  3.3. Patient enters valid information into text and date fields <br/> 3.4. App saves the information entered by the patient <br/> 4.1. App is unable to save the information entered by the patient <br/> 4.2. Problem is not recorded and not stored in database and error message will inform the patient.     |
| Includes | Unable to Sync to database      |
| Extends | blank      |
| Related Artifacts | ElasticSearch      |


**US 04.01.01**

As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that contains all the keywords

**US 04.02.01**
 

As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular Geo-location.

**US 04.02.01**
 

As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location.




| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient/Care Provider |
| Goal      | To provide proper search results for the patient or care provider  |
| Trigger | Patient or care provider presses the specified search button  |
| Precondition| Patient and care provider know what key words they would like to search. They are within the search activity already.  |
| Postcondition | The app returns the desired search results to the user.    |
| Flow | 1. System displays a text bar to put in keywords and 3 buttons, each to deal with each one of the specific searches.<br/>2. User puts in keywords and presses desired search. <br/>3. System searches databases for desired information and displays the information and a back button.<br/>4.User presses the back button which returns them to the search page.  |
| Exception | 2.1 User presses the problems and records search button<br/>2.1.1 System continues to 3<br/>2.2 User presses the Geo-location search<br/>2.2.1 System continues to 3<br/>2.3 User presses body-location search<br/>2.3.1 System continues to 3<br/>3.1 User clicks on a specific problem or record<br/>3.1.1 System shows the information that comes with that record or problem    |
| Includes | blank      |
| Extends | blank      |
| Related Artifacts | Elastic Search    |


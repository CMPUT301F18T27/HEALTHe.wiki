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





**US 06.01.01**

As a care provider, I want to view a list of patients I am assigned to.

**US 07.01.01**

As a care provider, I want to add patients that I am assigned to.

**US 07.01.02**

As a care provider, I want to want to browse my patients problems.

**US 07.01.03**

As a care provider, I want to add comment records to my patients' problems




| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Care Provider |
| Goal      | To allow the care provider to see a list of all the patients they are assigned to, as well as add, browse patient problems and add comments to the record of said patients problems.  |
| Trigger | The care provider presses a button called “Active Patients” |
| Precondition| The care provider is already logged into the app  |
| Postcondition | The app displays a list of the care providers active patients   |
| Flow | 1. System displays a button called “Active patients”<br/>2. User presses the “Active patients” button. <br/>3. System searches database for the care providers patient list and displays the correct patients for the care provider as well as a back button and an “add patient” button.<br/>4.User presses the back button which returns them to the home page.  |
| Exception | 3.1 Care provider clicks on a patient in the list<br/>3.1.2 System grabs that patients data from the database and provides the data to the care provider. I.E all of the patients problems.<br/>3.1.3  User clicks on one of the patients problems<br/>3.1.4 System displays relevant information to the care provider and an “add comment” button<br/>3.1.5 Care provider presses the “add comment” button.<br/>3.1.6 Systems displays an alert box that allows the user to add a comment and a submit button.<br/>3.1.7 Care provider writes a comment and presses submit<br/>3.1.8 System saves the updated information to the database<br/>3.1.9 Care provider presses back buttons until home page is reached.<br/>3.2 Care provider presses “add patient” button<br/>3.2.1 System asks user for the patient information and displays a submit button<br/>3.2.2 System saves the new information to the database and sends the user back to the active patients page.     |
| Includes | blank      |
| Extends | blank      |
| Related Artifacts | GSON    |



**US 08.01.01**

As a patient, I want to add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity.




| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Care Provider/Patient |
| Goal      | To allow the care provider and patient to update problems and records even when they are not connected to the network |
| Trigger | The care provider presses the update records or problems button |
| Precondition| The care provider and patient are already on the specified page in which the update buttons are located  |
| Postcondition | The app save the information to internal storage to be updated once connectivity is achieved |
| Flow | 1. System displays a button called “Update records” or “Update problem” depending on whether you are the patient or care provider.<br/>2. User presses the button to which they are being shown. <br/>3. System shows a screen to which the patient or care provider are able to update records or problems.<br/>4.The patient and care provider update all the necessary information needed.<br/>5. System saves the updated information to internal storage.<br/>6. User reaches a place where their device has reached connectivity.<br/>7. System connects and updates the necessary information corresponding to which problem or records were updated while disconnected.   |
| Exception |4.1 The user updates a record that does not match any current records or problems.<br/>7.1 System tells user that the corresponding update does not match any active problems and states it has saved as a new problem or record and to delete it if that was unwanted.    |
| Includes | blank      |
| Extends | blank      |
| Related Artifacts | GSON, Elastic search   |
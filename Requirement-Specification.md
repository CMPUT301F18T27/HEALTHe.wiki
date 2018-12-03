**US 01.01.01**

As a patient I want to record my problems, each denoted with a title, date started, and a brief description.

**US 01.01.02**

As a patient, I want the maximum length of the task title to be at least 30 characters.

**US 01.01.03**

As a patient, I want the maximum length of the task description to be at least 300 characters.


**Use Case 1: Patient Adds a Problem**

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

**US 01.02.01**

As a patient, I want to view a list of my problems, with their titles, dates, and number of records.

**Use Case 2: Patient Views Their Problem**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Patient views their list of problems with titles, dates, and number of records. |
| Trigger | Patient would like to view their list of health problems |
| Precondition| Patient must have recorded at least one problem to be viewed |
| Postcondition | Patient is able to view all their recorded problems |
| Flow | 1. Patient request view of all their recorded problem from the app<br/>2. App request the patient information from the App's database <br/>3. App shows the patient a list of all their problems with titles, dates, and number of records.
| Exception | 1.1 If the patient has not recorded any problem then there is nothing displayed  |
| Includes | blank      |
| Extends | blank      |
| Related Artifacts | ElasticSearch      |

**US 01.03.01**

As a patient, I want to edit the details for any one of my problems.

**Use Case 3: Patient Edits Detail**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Patient changes detail for one or more of their problems |
| Trigger | Patient would like to edit the detail for one or more of their problems  |
| Precondition| Patient must have at least one item (or more) to edit |
| Postcondition | Patient's detail about one (or more) of their problem is edited and updated to App Database |
| Flow | 1. Patient selects a problem they would like to edit<br/>2. App prompts patient for the detail they would like to edit from existing task <br/>3. Patient enters new detail about their problem <br/>4. App updates the detail and saves the information to App's database and display updated details on the screen.
| Exception | 2.1.1 Patient decides to not update any detail <br/> 2.1.2 App's closes dialog box and no information is changed <br/> 3.1.1 Patient enters invalid information <br/> 3.1.2  App notifies patient and prompts them to enter valid information <br/> 4.1.1 App fails to save changes and displays error message  |
| Includes | blank      |
| Extends | Use Case 2: Patient views their problems      |
| Related Artifacts | ElasticSearch      |

**US 01.04.01**

As a patient, I want to delete a problem of mine.

**Use Case 4: Patient Deletes problem**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Patient deletes one or more of their problems |
| Trigger | Patient would like to delete one or more of their problems  |
| Precondition| Patient must have at least one item (or more) to delete |
| Postcondition | Patient's deletes one (or more) of their problem and changes are made to App Database |
| Flow | 1. Patient selects a problem they would like to delete<br/>2. App prompts patient for confirmation to delete <br/>3. Patient gives confirmation to delete <br/>4. App deletes the problem from Patient's problem record and displays list of current problems
| Exception | 2.1 Patient cancels the task<br/> 2.1 App's closes dialog box and no information is changed <br/> 4.1 App is unable to delete task, display error message to screen <br/> 4.2  App displays unchanged Patient's problem list onto screen  |
| Includes | blank      |
| Extends | Use Case 2: Patient views their problems      |
| Related Artifacts | ElasticSearch      |

**US 01.05.01**

As a patient I want to add records (photos, locations, comments) to problems.



## **Record Details**

**US 02.01.01**

As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.

**Use Case 6: Patient or Care Provider views records**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient or Care Provider|
| Goal      | Participating Actors views all record for a given problem, including its title, description, photo, etc. |
| Trigger | Participating Actors would like to view all record for a problem  |
| Precondition| Patient must have at least one record for the problem |
| Postcondition | Application displays all the records for a given problem, including its title, description, photo, etc.|
| Flow | 1. Patient selects a problem they would like to view <br/>2. App displays records for the problem 
| Exception | 1.1 There are no records to be displayed|
| Includes | blank|
| Extends | blank|
| Related Artifacts | ElasticSearch|

**US 02.02.01**

As a patient, I want to add records to problems.

**US 02.03.01**

As a patient, records can have a geo-location.

**US 02.04.01**

As a patient, records can have a body location.

**US 02.05.01**

As a patient, records can have a title and comment.

**US 02.06.01**

As a patient, records can have a photo.

**Use Case 5: Patient Adds Records to Problems**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Patient adds records to one (or more) of their problems |
| Trigger | Patient would like to add records (photos, locations, comments) to problems |
| Precondition| Patient must have at least one (or more) problem to add records to  |
| Postcondition | Patient's adds record to one (or more) of their problem and changes are made to App Database |
| Flow | 1. Patient selects a problem they would like to add record to<br/>2. App displays current detail of problem  <br/>3. Patient decides to add record (photos, locations, comments) <br/>4. App prompts patient to enter information regarding record. <br/>5. Patient enters information for the record <br/>6. App prompts patient to confirm the addition of records <br/>7. Patient confirms addition of records <br/>8. Application saves changes to database and displays added records to screen with timestamp.
| Exception | 1.1 Patient cancels the task <br/> 1.2 App's returns to view list <br/> 5.1 Patient enters invalid information <br/> 5.2 App displays error and prompts patient to enter valid information <br/> 8.1 App cannot save record to database and displays error message <br/> 8.2 App shows detail of problem and records|
| Includes | blank      |
| Extends | Use Case 2: Patient views their problems      |
| Related Artifacts | ElasticSearch      |

**US 02.07.01**

As care provider, I want to add new comment records to a problem for my patients.

**Use Case 7: Care Provider Adds Comments to Records**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Care Provider |
| Goal | Care Provider's comment records is added to Patient's problem|
| Trigger | Care Provider would like to add new comment records to a problem for a patient |
| Precondition| Patient must have at least one (or more) problems to add records to|
| Postcondition | Care Provider's comment records are added to App Database |
| Flow | 1. Care Provider selects a problem they would like to add comment record to <br/> 2. Care Provider enters comments <br/> 3. Care Provider is prompted for confirmation to add comments records to problems <br/> 4. Care Provider confirms <br/> 5. App saves comment record to database and displays current records of Patient's problem
| Exception | 3.1  Care Provider cancels the task <br/> 3.2 App returns to the previous screen.
| Includes | blank      |
| Extends | Use Case :  Patient or Care Provider views records      |
| Related Artifacts | ElasticSearch      |

**US 02.08.01**

As a patient, records have a timestamp.

**US 02.09.01**

As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.

**Use Case 8: Patient assisted with photo**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal | Patient is assisted with taking consistent photos|
| Trigger | Patient opens the camera portion of the app to take a progression photo |
| Precondition| Patient must have at least one (or more) problem to add records to|
| Postcondition | Patient receives help for taking photos|
| Flow | 1. Patient opens the camera portion of the app to take a progression photo <br/> 2. Application displays instructions on how to take consistent photos overlayed on the camera<br/> 3. Patient takes the photo <br/> 4. Application prompts patient to confirm photo <br/> 5. Patient confirms <br/> 6. Application saves photo in database with a corresponding timestamp to track progression.
| Exception | 4.1  Patient cancels and photo is not added <br/> 6.1 Application does not save photo in database <br/> 
| Includes | blank      |
| Extends | Use Case :  Patient or Care Provider views records      |
| Related Artifacts | ElasticSearch      |

**US 02.10.01**

As a patient, I need to have a slideshow mode whereby photo records of a problem can be browsed by clicking. So I could "animate” changes to a doctor.

**Use Case 9: Slideshow of Photos**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal | Patient shows slideshow mode of all photos records regarding a problem |
| Trigger | Patient wants to show slideshow mode of photo records regarding a problem |
| Precondition| Patient must have at least one photo record for the problem|
| Postcondition | Slideshow mode with all photo records for problem is displayed on screen|
| Flow | 1. Patient selects slideshow mode to display all photo records <br/>2. Application displays photo in slideshow mode on screen
| Exception | 1.1  Patient has no photo to be displayed
| Includes | blank      |
| Extends | Use Case :  Patient or Care Provider views records      |
| Related Artifacts | ElasticSearch      |

## **User Profile**

**US 03.01.01** As a patient, I want a profile with a unique userid and my contact information.

**US 03.01.02** As a patient, I want the minimum userid to be at least 8 characters.

**US 03.01.03** As a patient, I want the contact information to include an email address and a phone number.

**Use Case 10: Patient creates profile**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal | Patient has a profile which contains a unique userid, and contact information (email address and phone number) |
| Trigger | User signs up for the app, creating their profile |
| Precondition| userid and contact information must not be in use|
| Postcondition | Patient creates a profile that contains a unique userid, and contact information (email address and phone number)|
| Flow | 1. Patient is prompted to enter information <br/>2. App creates profile & saves to database and displays message of successful profile creation
| Exception | 1.1.1  userid under 8 characters <br/>1.1.2 App ask user to re-enter userid <br/>1.2.1 userid is already taken <br/>1.2.2 App prompts user to enter another userid <br/>1.3.1 Contact information in use <br/>1.3.2 App prompts patient to enter another email address and/or phone nuumber
| Includes |  |
| Extends |  |
| Related Artifacts | |


**US 03.02.01** As a patient, I want to edit the contact information in my profile.


**Use Case 11: Patient edits profile**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal | Patient successfully edits contact information for their profile |
| Trigger | Patient wants to edit their contact information |
| Precondition| Patient must have profile with contact information in order to edit|
| Postcondition | Patient's contact information is updated|
| Flow | 1. Patient request to edit contact information <br/>2. App prompts Patient to edit/enter new contact information and displays current contact information <br/>3. User enters contact information and confirms <br/>4. App prompts Patient to confirm changes <br/> 5. Patient confirms <br/> 6. App saves and display new contact information on Patient's profile |
 Exception | 3.1 Patient enters incorrect or invalid information <br/>3.1 App prompts Patient to enter valid information <br/>4.1 Patient cancels <br/>4.2 App returns to profile screen with original contact information <br/>6.1 App is unable to save new contact information <br/>6.2 App displays error message and returns to profile screen with original contact information
| Includes |  |
| Extends |  |
| Related Artifacts | ElasticSearch User Index|

**US 03.03.01** As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

**Use Case 12: Get Contact Information**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patients or Care provider |
| Goal | Participating Actors are able to view contact information corresponding to username|
| Trigger | Participating Actors would like to view contact information given a username  |
| Precondition| Username must exist |
| Postcondition | Contact information for a given username is displayed on screen|
| Flow | 1. Participating Actors input username into the search bar <br/> 2. Application retrieves information about user from database <br/> 4. Contact information for the username is displayed on screen
|Exception | 2.1 Username does not exist <br/> 2.2 App does not display any contact information on screen
| Includes |  |
| Extends |  |
| Related Artifacts | ElasticSearch User Index|

**US 03.04.01**

As a patient or care provider, I do not want to have to ever use a password, remember a password, or have to care about a password. If I need security tokens or anything like that it must be hidden from me.


**Use Case 13: User Accesses App (previously logged in)**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient/Care Provider |
| Goal      | To allow consistent/easy access to the system  |
| Trigger | Patient or care provider accesses application |
| Precondition| Patient or Care provider has registered an account and logged in |
| Postcondition | The care provider or patient may access everything allowed to them.|
| Flow | 1. Application is opened <br/>2. care provider or patient is logged in <br/>3. System updates the user's device with their related details from server|
| Exception | 2.1 User account has been deleted<br/>2.1.1 System warns user account does not exist<br/>3.1 System returns to login screen.   |
| Includes |      |
| Extends |       |
| Related Artifacts |    |

**US 03.05.01**

As a patient or care provider, when I use a new device I want to be able to use the same profile.

**Use Case 14: User Accesses App (new device)**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient/Care Provider |
| Goal      | To allow consistent access from new devices |
| Trigger | Patient or care provider accesses application from new device|
| Precondition| Patient or Care provider has registered an account previously |
| Postcondition | The care provider or patient may access everything allowed to them, regardless of the device they are accessing from. |
| Flow | 1. Application is opened <br/>2. care provider or patient logs in <br/>3. System updates the user's device with their related details from server|
| Exception | 2.1 User account has been deleted<br/>2.1.1 System warns user account does not exist<br/>3.1 System returns to login screen.   |
| Includes |      |
| Extends |       |
| Related Artifacts |    |

**US 03.06.01**

As a patient, I want to be able to share a very short code, or something visually scannable by a photo camera, with a care provider so they can add my profile.

**US 03.07.01**
As a patient, I want to be able to share a very short code, or something visually scannable by a photo camera, with myself so I can enable a new device to browse as me.

**Use Case 15: User adds an account**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient/Care Provider |
| Goal      | Allow easily adding new accounts |
| Trigger | Patient selects add account from QR code or Care Provider selects add patient|
| Precondition| Targeted account has been created previously |
| Postcondition | Patients are logged in if they are the requester, Patients are added if Care Provider's are the requester |
| Flow | 1. Add profile selected <br/>2. QR code scanner prompted <br/>3. System searches for corresponding user and returns the requested user to the requesting user |
| Exception | 2.1 User account has been deleted<br/>2.1.1 System warns user account does not exist.  |
| Includes |      |
| Extends |       |
| Related Artifacts |    |

**US 04.01.01**

As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that contains all the keywords

**US 04.02.01**
 

As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular Geo-location.

**US 04.02.01**
 

As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location.


**Use Case 16: Get Search Results**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient/Care Provider |
| Goal      | To provide proper search results for the patient or care provider  |
| Trigger | Patient or care provider presses the specified search button  |
| Precondition| Patient and care provider know what key words they would like to search. They are within the search activity already.  |
| Postcondition | The app returns the desired search results to the user.    |
| Flow | 1. System displays a text bar to put in keywords <br/>2. User puts in keywords and confirms search. <br/>3. System uses elastic search for the desired information and displays the information to the user.<br/>4.User presses the back button which returns them to the previous page.  |
| Exception | 2.1 User enters no keywords<br/>2.1.1 System does not perform a search<br/>3.1 The search returns no results<br/>3.2 System informs the user no matches were found    |
| Includes | blank      |
| Extends | blank      |
| Related Artifacts | Elastic Search    |

**Use Case 17: Add Patients For Care Provider**


| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Care Provider |
| Goal      | To allow the care provider to see a list of all the patients they are assigned to, and add new Patients |
| Trigger | The care provider presses a button called “Active Patients” |
| Precondition| The care provider is already logged into the app  |
| Postcondition | The app displays a list of the care providers active patients and an "Add Patient" button |
| Flow | 1. System displays a button called “Active patients”<br/>2. User presses the “Active patients” button. <br/>3. System searches database for the care providers patient list and displays the correct patients for the care provider as well as a back button and an “add patient” button.<br/>4.User presses the back button which returns them to the home page.  |
| Exception | 3.1 Care provider clicks on a patient in the list<br/>3.1.2 System grabs that patients data from the database and provides the data to the care provider. I.E all of the patients problems.<br/>3.2 Care provider presses “add patient” button<br/>3.2.1 System asks user for the patient information and displays a submit button<br/>3.2.2 System saves the new information to the database and sends the user back to the active patients page.     |
| Includes | blank      |
| Extends | blank      |
| Related Artifacts | GSON    |


**US 06.01.01**

As a care provider, I want to view a list of patients I am assigned to.

**US 07.01.01**

As a care provider, I want to add patients that I am assigned to.

**US 07.01.02**

As a care provider, I want to want to browse my patients problems.

**US 07.01.03**

As a care provider, I want to add comment records to my patients' problems

**Use Case 18: Get Patients For Care Provider**


| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Care Provider |
| Goal      | To allow the care provider to see a list of all the patients they are assigned to, browse patient problems and add comments to the record of said patients problems.  |
| Trigger | The care provider presses a button called “Active Patients” |
| Precondition| The care provider is already logged into the app  |
| Postcondition | The app displays a list of the care providers active patients   |
| Flow | 1. System displays a button called “Active patients”<br/>2. User presses the “Active patients” button. <br/>3. System searches database for the care providers patient list and displays the correct patients for the care provider as well as a back button and an “add patient” button.<br/>4.User presses the back button which returns them to the home page.  |
| Exception | 3.1 Care provider clicks on a patient in the list<br/>3.1.2 System grabs that patients data from the database and provides the data to the care provider. I.E all of the patients problems.<br/>3.1.3  User clicks on one of the patients problems<br/>3.1.4 System displays relevant information to the care provider and an “add comment” button<br/>3.1.5 Care provider presses the “add comment” button.<br/>3.1.6 Systems displays an alert box that allows the user to add a comment and a submit button.<br/>3.1.7 Care provider writes a comment and presses submit<br/>3.1.8 System saves the updated information to the database<br/>3.1.9 Care provider presses back buttons until home page is reached.    |
| Includes | blank      |
| Extends | blank      |
| Related Artifacts | GSON    |



**US 08.01.01**

As a patient, I want to add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity.


**Use Case 19: Add/Edit Record While Offline**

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


## **Photographs**

**US 09.01.01**

As a patient, I want to optionally attach one or more photographs as further viewable details to a record of mine.

**US 09.01.02**

As a patient, I want the maximum number of photographs that can be attached to a record to be at least 10.

**US 09.03.01**

As a sys admin, I want each photograph to be under 65536 bytes in size.


**Use Case 20: Patient Adds Photos to Record**


| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Allow patient to attach one or more photos (up to maximum of 10) to one of their records and compress photos to under 65536 bytes in size |
| Trigger | Patient selects to add photos to a record while creating a new record|
| Precondition| The patient has photos to attach |
| Postcondition | Patient adds one or more photos to their chosen record and the app database is updated  |
| Flow | 1. Patient selects to add photos to record <br/>2. System shows a screen in which the patient is able to select photos to add to record <br/>3. The patient finalizes their choice of photos <br/>4. The system returns to the previous screen, compresses the photos to under 65536 bytes in size , associates the photos to the record and updates the app database |
| Exception |2.1 The patient cancels the task <br/>2.2 System returns to the previous view. <br/>4.1 Patient selected no photos or more the maximum allowed <br/>4.2 The system adds no photos and if too many photos were selected, informs user they have selected more the maximum allowed number of photos   |
| Includes | blank      |
| Extends | Patient Adds Records to Problems     |
| Related Artifacts | GSON   |


**US 09.02.01**

As a patient or care provider, I want to view any attached photograph for a record.


**Use Case 21: View Photo Attached to Record**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient, Care Provider |
| Goal      | Allow patient and Care Provider to view a photo associated with a record |
| Trigger | Patient/Care Provider selects to see photos associated with current record |
| Precondition| The record has photos associated with it |
| Postcondition | The selected photo is displayed on screen in full size  |
| Flow | 1. Patient/Care Provider selects to view photos in a record <br/>2. System shows a screen which lists all the photos associated with the record <br/>3. Patient/Care provider selects one photo for viewing <br/>4. The system shows the selected photo in full size  |
| Exception |2.1 There are no photos associated with the record <br/>2.2 The system displays no photos in the list  |
| Includes | blank      |
| Extends | Patient or Care Provider views records    |
| Related Artifacts | blank  |


## **Geolocation and Maps**

**US 10.01.01**

As a patient, I want to specify a geo location on a map of a record.


**Use Case 22: Add Geo Location to Record**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Allow patient to specify the geo location of a record |
| Trigger | Patient selects to specify the geo location of a record while adding a new record|
| Precondition| The patient knows the geo location to add and a new record is being created |
| Postcondition | The geo location is added to the record  |
| Flow | 1. Patient selects to add a geo location <br/>2. System shows a map screen that allows the user to specify the geo desired location of the record <br/>3. Patient selects and confirms the geo location on the map <br/>4. The system returns to the previous view, associates the geo-location to the record and updates the app database |
| Exception |3.1 User does not select a geo-location <br/>3.2 The system does not add a geolocation to the record  |
| Includes | blank      |
| Extends | Patient Adds Records to Problems    |
| Related Artifacts | GSON  |


**US US 10.02.01**

As a patient or provider, I want to view any geo location for a record, on a map.

**US 10.03.01**

As a patient or care provider, I want to see a map of all records for a patient (that have locations).


**Use Case 23: View Record Geo Location**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient/Care Provider |
| Goal      | Allow Patient/Care Provider to view the geo location of a record with the option to view all record geo-locations associated with a patient |
| Trigger | Patient/Care Provider selects to view the geo location of a record while viewing a record|
| Precondition| The record has an attached geo location |
| Postcondition | The geo location is shown on a map  |
| Flow | 1. Patient/Care Provider selects to view a geo location <br/>2. System shows a map screen centered around the indicated geo location with an option to view all geo locations for the patient <br/>3. Patient/Care Provider select to view all geo locations <br/>4. The system updates the map screen to show all geo locations |
| Exception |1.1 There is no geo location <br/>1.2 The system warns there is no geolocation and does not display the map <br/>2.1 There is only one geo location recored in total for the patient <br/>2.2 The option to display all geo locations is removed|
| Includes | blank      |
| Extends | Patient or Care Provider views records    |
| Related Artifacts | blank  |


## **Body-locations**

**US 11.01.01**

As a patient, I want to upload at least front and back body-location photos so I may indicate where photo records were taken on my body.

**US 11.02.01**

As a patient, body locations are effectively a reference to a body-location photo and a point location on the photo.

**US 11.03.01**

As a patient, I should be able to have at least 2 body location pictures.


**Use Case 24: Add Body Location**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Allow Patient to upload body location pictures indicated as either front or back with the exact location marked on the photo |
| Trigger | Patient selects to add a body location while creating a record|
| Precondition| The patient is creating a record and has pictures for body location |
| Postcondition | The record will be updated with body location pictures  |
| Flow | 1. Patient selects whether they are uploading a front or back photo <br/>2. System displays a view allowing the patient to select a picture for upload <br/>3. Patient selects a picture for upload <br/>4. The system displays the photo to the user and allows them so indicate the exact location on the body location picture <br/>5. The user indicates the exact location on the photo and confirms the upload <br/>6. The body location is added to the record, the database gets updated the system returns to the create record view|
| Exception |2.1 Patient does not select an image <br/>2.2 The system returns to the create record view and does not add a body location image <br/>5.1 The patient does not indicate an exact body location point on the image <br/>5.2 The system does not allow the patient to upload the file until they indicate a loction on the image|
| Includes | blank      |
| Extends | Patient Adds Records to Problems    |
| Related Artifacts | GSON  |


**US 11.04.01**

As a patient, when I view a body location it should be a clear indicator of a point on a body-location picture.

**US 11.05.01**

As a patient, when making a record I want to choose from available body locations to associate with a photo or a record.


**Use Case 25: View Body Location (from Record)**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Allow Patient to view body location pictures with a clear indicator point for the exact location on the picture |
| Trigger | Patient selects to view body location while viewing a record|
| Precondition| The record has body location pictures |
| Postcondition | A body location picture will be displayed in full size  |
| Flow | 1. Patient selects to view body location pictures <br/>2. System displays a view listing all body location pictures and whether they are front or back photos <br/>3. Patient selects a body location picture for viewing <br/>4. The system displays the photo to the user with the exact body location chosen by the user upon upload indicated clearly |
| Exception |2.1 There are no body location photos to be displayed <br/>2.2 The system displays an empty list |
| Includes | blank      |
| Extends | Patient or Care Provider views records    |
| Related Artifacts | blank  |

**US 11.06.01**
As a patient, I should be able to add body location photos.

**US 11.08.01**
As a patient, I should be able to label body location photos.

**US 11.09.01**
As a patient, I want body-location photos stored locally on my device (and remotely) so that access to them is fast.

**Use Case 26: Add Body Location Photos**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Allow Patient to view body location pictures and add new ones |
| Trigger | Patient selects view body location (from main menu)|
| Precondition| The patient is logged in |
| Postcondition | All previously taken body location photos by the patient are shown, added photo is shown, photo saved locally and on server |
| Flow | 1. Patient selects "+" (add photo button)<br/>2. System prompts patient to take a photo <br/>3. When photo is confirmed, patient is prompted for a title |
| Exception |2.1 Patient does not add a title <br/>2.2 Photo is not saved |
| Includes |     |
| Extends |     |
| Related Artifacts | LocalFileController, ElasticSearchController  |

**US 11.07.01**
As a patient, I should be able to remove body location photos.

**Use Case 27: Remove Body Location Photos**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Allow Patient to view body location pictures and delete unwanted ones |
| Trigger | Patient selects delete |
| Precondition| Body location photo is selected |
| Postcondition | Chosen photo is deleted  |
| Flow | 1. Patient selects body location photo<br/>2. System prompts patient to add title or delete <br/>3. Patient selects delete |
| Exception | |
| Includes |     |
| Extends |     |
| Related Artifacts | LocalFileController, ElasticSearchController |

**US 12.01.01**

As a sysadmin, I want to use a Free/Libre Open Source Software service-side tool such as Elasticsearch to host this application. No proprietary software for data-hosting.

**Use Case 28: Allocate Server Storage**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| sysadmin |
| Goal      | Ensure system complies hosting requirements |
| Trigger | sysadmin allocates server space |
| Precondition| server is operational |
| Postcondition | server space is allocated |
| Flow | 1. sysadmin creates new server <br/>2. sysadmin provides address to server for application |
| Exception | |
| Includes |     |
| Extends |     |
| Related Artifacts |  |

**Use Case 29: Add Heart-rate Measure to Record (Bonus feature)**

| Category      | Description   |
| ------------- |-------------|
| Participating Actors| Patient |
| Goal      | Allow Patient to Record Heart-rate to supplement Record information |
| Trigger | Patients selects "Add Heart-rate" |
| Precondition | Patient is viewing a Record and device allows monitoring heart-rate |
| Postcondition |  |
| Flow | 1. Patient selects "add heart-rate" <br/>2. Patient uses finger to input heart-rate on sensor. <br/>3. Record is update with heart-rate reading returned |
| Exception | 1.1 No heart-rate sensor. <br/> 1.2 Patient is informed that there is no heart-rate sensor. <br/> 1.3 Patient is returned to the Record screen. |
| Includes |  Record  |
| Extends |     |
| Related Artifacts |  |
***

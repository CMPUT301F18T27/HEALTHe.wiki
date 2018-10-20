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


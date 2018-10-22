
![](https://image.ibb.co/nsx3TA/301storyboard-s-1.png)
[Full-size Image](https://image.ibb.co/nsx3TA/301storyboard-s-1.png)

Note: 
* For further explanation of diagram flow, please see individual screen explanations 
* In general, all information is saved upon entering, navigating backward, or to another screen
* Removing a record/problem returns the user to the previous screen (based on hierarchy)
* May wish to add 'Back' buttons to each screen rather than rely on physical back buttons on device
## Login Screen
<img src="https://image.ibb.co/g6hWyA/login.png" width="406" height="676"/>

* First screen the user sees for user identification
* User has to login by inputting an existing user id on the textbox
* New user can click on "Sign Up" button to be brought to Signup Screen to create a new profile
* "Log in as patient" button brings user to Patient Starting Screen
* "Log in as Care Provider" button brings user to Physician Starting Screen
## Signup Screen
<img src="https://image.ibb.co/h9zpkq/signup.png" width="406" height="676"/>

* Screen for creating a new profile
* User must input a unique user id and provide email address and phone number in the corresponding PlainText views
* "Sign up" button checks if user id is unique.
* Covers UC 10
If so, it will create a new profile and send user back to login screen. 
Else, an error saying "user id already taken" will be displayed
## Physician Starting Screen
![](https://image.ibb.co/d3SddA/physician-Main.png)
* Physician may select 'Patient List' to view the list of patients that they are associated with (UC 14)
* Physician may select 'Profile' to view and modify their personal information.
## Patient List
![](https://image.ibb.co/hPA9kq/patient-List.png)
* Physician is displayed a list of their associated patients
* Physician may select 'Add Patient' button to view 'Add Patient Screen' (UC 14)

Note: First item of list is a search bar - allows searching for patient by id (this takes the physician to the patient's profile) (UC 12) 
## Add Patient Screen
![](https://image.ibb.co/eX64JA/add-Patient.png)
* Physician may add a patient to their list by entering the patient ID and selecting 'Add Patient'(UC 1)
## Patient Starting Screen
![](https://image.ibb.co/jxX0rV/patient-Main.png)
* Patient may select 'New Problem' to jump to a new 'Problem' screen
* Patent may select 'Problem List' to view a list of their previously defined problems
* Patient may select 'Profile to view and modify their personal information
## Profile Screen
![](https://image.ibb.co/k1f4kq/profile2.png)
* Physician may view/modify their own personal information by selecting the desired field (UC 11)
* Physician may view/modify the currently selected patient's personal information (at their request) (UC 12)
* Patient may view/modify their own personal information
* Patient or viewing physician may select view problems to view list of problems

Note: May wish to add option for physician to remove a patient (from their patient list)

Note: We may may wish to restrict physicians ability to modify/delete information or add a use case to cover this ability

Note: Depending on whether a physician can also be a patient or would use a separate account for such instances, we may wish to have multiple profiles (or hide the 'View Problems' button)

Note: We may wish to limit doctor's ability to modify patient's information

Note: All modifications will be saved on 'back'
## Problem List
![](https://image.ibb.co/nQtrgV/problem-List2.png)
* User may select a previously defined problem from the generated list (title|date|no. records) (UC 2)
* User may select 'Add Problem' to create and add a new 'Problem' to their 'Problem List'
* User may select 'Search Problems/Records' to view a search screen to find problems/records by: geo-location, body-location, or keyword (UC 13)
## Problem
![](https://image.ibb.co/dCwtBV/problem.png)
* User may add/modify problem title by selecting the field (UC 3)
* User may modify problem start date (defaults to date of creation) (UC 3)
* User may add/modify problem description (UC 3)
* User may select 'Records' to view their list of previously defined records for this problem (UC 6)
* User may select 'Remove Problem' to delete this problem (UC 4)

Note: May wish to ask user for confirmation before deleting

Note: We may may wish to restrict physicians ability to modify/delete information or add a use case to cover this ability
## Records List
![](https://image.ibb.co/jZsYBV/record-List.png)
* User may select a record from the list (tap) to view its contents (UC 6)
* User may select 'Add Record' to create a new 'Record' and add it to their 'Record List' for the associated problem (UC 5)
## Record
![](https://image.ibb.co/hmtPkq/record2.png)
* User may view/modify body location by selecting the field (text substitute for approximate location will fill the field) - on selection user will be able to view and select a location from the 'Body Location' screen (UC 21)
* User may view/modify geolocation by selecting the field (text substitute formatting unclear yet) - on selection user will be able to modify location (unclear of implementation yet) (UC 18 / UC 19)
* User may view a preview of comments that have been left for this record (patient or physician) 
* User may select comments to view full-screen comments for this record
* User may view (with scroll) photos that have been left for this record (patient or physician) (UC 17)
* User may select add photo to open camera screen (UC 16)
* User may select slideshow to view all photos for this record (one at a time) in a separate screen (UC 9)
* User may select 'Delete Record' to remove

Note: all information will be saved on local device if server cannot be reached (UC 15)

Note: May wish to have option to delete a photo

Note: We may may wish to restrict physicians ability to modify/delete information or add a use case to cover this ability

## Body Location
![](https://image.ibb.co/nEHYBV/body-Location.png)
* User may select a location on the body or view previously selected location (when a location is select it will appear as a mark on this diagram) (UC 20)

Note: We may may wish to restrict physicians ability to add/modify body location or add a use case to cover this ability
## Comments
![](https://image.ibb.co/kD925q/comments.png)
* User may view the comments associated with a record (patient and physician will be distinguished by prefixing message with "userid: ") (UC 7)
* User may add a comment by selecting the comment list (tap)
## Camera
![](https://image.ibb.co/hzUfrV/camera.png)
* User's camera is activated and displayed instructions on how to achieve consistency (to be decided how to implement) (UC 8)
* User may select the photo '[Capture Photo]' button to capture an image with the camera and add it to the list of images saved for the associated record (UC 16)

Note: We may may wish to restrict physicians ability to add photos or add a use case to cover this ability

## Slideshow
![](https://image.ibb.co/n1UarV/slideshow.png)
* User is displayed an automatically transitioning slideshow of photos for the associated record (UC 9)

## Search Problems/Records
<img src="https://image.ibb.co/e1Upkq/search.png" width="406" height="676"/>

* Lets the user specify a set of keywords, and search for all problems or records that are near a particular body-location.
* "Search" button sends the user to a search results screen
## Search Results
<img src="https://image.ibb.co/c0408A/search-result.png" width="406" height="676"/>

* displays results of query from Search Problems/Records in a recycleview
* selecting a result will bring the user to the view of that problem/record
* covers UC 13

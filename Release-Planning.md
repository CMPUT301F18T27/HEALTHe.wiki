# **Tasks for Part 4** - November 20th, 2018

## Login And Accounts
**Use Case 10 - Patient Creates Profile:**
* **US 03.01.01** As a patient, I want a profile with a unique userid and my contact information
* **US 03.01.02** As a patient, I want the minimum userid to be at least 8 characters
* **US 03.01.03** As a patient, I want the contact information to include an email address and a phone number

**Use Case 11 - Patient Edits Profile:**
* **US 03.02.01** As a patient, I want to edit the contact information in my profile

**Use Case 12: Get Contact Information:**
* **US 03.03.01** As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information


## Implement Problems
**Use Case 1: Patient Adds a Problem**
* **US 01.01.01** As a patient I want to record my problems, each denoted with a title, date started, and a brief description
* **US 01.01.02** As a patient, I want the maximum length of the task title to be at least 30 characters
* **US 01.01.03** As a patient, I want the maximum length of the task description to be at least 300 characters

**Use Case 2: Patient Views Their Problem**
* **US 01.02.01** As a patient, I want to view a list of my problems, with their titles, dates, and number of records

**Use Case 3: Patient Edits Detail**
* **US 01.03.01** As a patient, I want to edit the details for any one of my problems

**Use Case 4: Patient Deletes problem**
* **US 01.04.01** As a patient, I want to delete a problem of mine

## Functionality

**Use Case 14: Get Patients For Care Provider**
* **US 06.01.01** As a care provider, I want to view a list of patients I am assigned to
* **US 07.01.01** As a care provider, I want to add patients that I am assigned to
* **US 07.01.02** As a care provider, I want to want to browse my patients problems

**Use Case 15: Add/Edit Record While Offline**
* **US 08.01.01** As a patient, I want to add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity

Note: Only implement offline abilities of problems. Records will be handled in part 5.

# **Tasks for Part 5** - December 3rd, 2018

## Implement Records
**Use Case 5: Patient Adds Records to Problems**
* **US 02.02.01** As a patient, I want to add records to problems
* **US 02.03.01** As a patient, records can have a geo-location
* **US 02.04.01** As a patient, records can have a body location
* **US 02.05.01** As a patient, records can have a title and comment
* **US 02.06.01** As a patient, records can have a photo

**Use Case 6: Patient or Care Provider views records**
* **US 02.01.01** As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc

**Use Case 7: Care Provider Adds Comments to Records**
* **US 02.07.01** As care provider, I want to add new comment records to a problem for my patients

## Functionality of Records
**Use Case 8: Patient assisted with photo**
* **US 02.08.01** As a patient, records have a timestamp
* **US 02.09.01** As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident

**Use Case 9: Slideshow of Photos**
* **US 02.10.01** As a patient, I need to have a slideshow mode whereby photo records of a problem can be browsed by clicking. So I could "animate” changes to a doctor

**Use Case 16: Patient Adds Photos to Record**
* **US 09.01.01** As a patient, I want to optionally attach one or more photographs as further viewable details to a record of mine
* **US 09.01.02** As a patient, I want the maximum number of photographs that can be attached to a record to be at least 10
* **US 09.03.01** As a sys admin, I want each photograph to be under 65536 bytes in size

**Use Case 17: View Photo Attached to Record**
* **US 09.02.01** As a patient or care provider, I want to view any attached photograph for a record

**Use Case 18: Add Geo Location to Record**
* **US 10.01.01** As a patient, I want to specify a geo location on a map of a record

**Use Case 19: View Record Geo Location**
* **US US 10.02.01** As a patient or provider, I want to view any geo location for a record, on a map
* **US 10.03.01** As a patient or care provider, I want to see a map of all records for a patient (that have locations)

**Use Case 20: Add Body Location**
* **US 11.01.01** As a patient, I want to upload at least front and back body-location photos so I may indicate where photo records were taken on my body
* **US 11.02.01** As a patient, body locations are effectively a reference to a body-location photo and a point location on the photo
* **US 11.03.01** As a patient, I should be able to have at least 2 body location pictures

**Use Case 21: View Body Location**
* **US 11.04.01** As a patient, when I view a body location it should be a clear indicator of a point on a body-location picture

**Use Case 26: Choosing body locations to associate with a record**
* **US 11.05.01** As a patient, when making a record I want to choose from available body locations to associate with a photo or a record.

**Use Case 27: Add/Remove body location photos**
* **US 11.06.01** As a patient, I should be able to add body location photos.
* **US 11.07.01** As a patient, I should be able to remove body location photos.

**Use Case 28: Labelling body locations**
* **US 11.08.01** As a patient, I should be able to label body location photos.

**Use Case 29: Storing body locations locally**
* **US 11.09.01** As a patient, I want body-location photos stored locally on my device (and remotely) so that access to them is fast. 

## Update
**Use Case 13: Get Search Results**
* **US 04.02.01** As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular Geo-location
* **US 04.02.01** As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location

**Use Case 15: Add/Edit Record While Offline**
* **US 08.01.01** As a patient, I want to add or edit problems and records while off the network, and have these changes synchronized once I regain connectivity

## Login And Accounts
**Use Case 22: Allowing the user to remain logged in**
* **US 03.04.01** As a patient or care provider, I do not want to have to ever use a password, remember a password, or have to care about a password. If I need security tokens or anything like that it must be hidden from me.

**Use Case 23: Allow the user to same profile on another device**
* **US 03.05.01** As a patient or care provider, when I use a new device I want to be able to use the same profile.

**Use Case 24: Allow the care provider to add a user via QR code**
* **US 03.06.01** As a patient, I want to be able to share a very short code, or something visually scannable by a photo camera, with a care provider so they can add my profile.

**Use Case 25: Allow the user to log in on a different device via QR code**
* **US 03.07.01** As a patient, I want to be able to share a very short code, or something visually scannable by a photo camera, with myself so I can enable a new device to browse as me.

## SYS-ADMIN
**Use Case 30: Allow the use of Free/Libre open source software service-side tool**
* **US 12.01.01** As a sysadmin, I want to use a Free/Libre Open Source Software service-side tool such as Elasticsearch to host this application. No proprietary software for data-hosting.

## WOW FACTOR
**Use Case 31: Add a wow factor**
Added the ability to read a heart rate sensor that allows heart rate data to be obtained
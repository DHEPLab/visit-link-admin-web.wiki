**2024 Healthy Future Web v1.0**

2024-10-15

# Explanation of Functions and Role Permissions

The web end is the backend management end of this product, used for managing community worker accounts, baby information, editing content modules, sessions, curriculums, and other tasks. The super admin is responsible for project management, such as creating, active, deactivate projects. The administrator has all functional permissions except for project management. The supervisor is responsible for managing certain community workers and has account management and baby management functional permissions. The permission lists for administrators, supervisors, and super admins are as follows:

| Module                | Child-Module                               | Functions                                 | Admin | Supervisor | Super Admin |
| --------------------- | ------------------------------------------ | ----------------------------------------- | ----- | ---------- | ----------- |
| Project Management    | Create Project                             |                                           |       |            | ✔           |
|                       | Edit/Active/Inactive Project               |                                           |       |            | ✔           |
| Login&My Account      | Login                                      | login with username and password          | ✔     | ✔          | ✔           |
|                       | My Account                                 | logout                                    | ✔     | ✔          | ✔           |
|                       |                                            | edit information                          | ✔     | ✔          | ✔           |
|                       |                                            | reset password                            | ✔     | ✔          | ✔           |
| Account Management    | Create User                                | create admin                              | ✔     |            |             |
|                       |                                            | create supervisor                         | ✔     |            |             |
|                       |                                            | create CHW                                | ✔     | ✔          |             |
|                       | View User                                  | view admin list and detail                | ✔     |            |             |
|                       |                                            | view supervisor list and detail           | ✔     |            |             |
|                       |                                            | view CHW list and detail                  | ✔     | ✔          |             |
|                       | Search User                                | search CHW                                | ✔     | ✔          |             |
|                       | Edit User                                  | edit admin information                    | ✔     |            |             |
|                       |                                            | edit supervisor information               | ✔     |            |             |
|                       |                                            | edit CHW information                      | ✔     | ✔          |             |
|                       | Delete User                                | delete supervisor                         | ✔     |            |             |
|                       |                                            | delete CHW                                | ✔     | ✔          |             |
| Baby Management       | Manage Approved Baby                       | create baby                               | ✔     | ✔          |             |
|                       |                                            | view baby                                 | ✔     | ✔          |             |
|                       |                                            | edit baby                                 | ✔     | ✔          |             |
|                       |                                            | archive baby                              | ✔     | ✔          |             |
|                       | Manage Awaiting Review Baby                | review application                        | ✔     | ✔          |             |
|                       |                                            | edit baby information                     | ✔     | ✔          |             |
| Module Management     | Create Module                              | edit module basic info                    | ✔     |            |             |
|                       |                                            | edit module content                       | ✔     |            |             |
|                       | View Module                                | view module list                          | ✔     |            |             |
|                       |                                            | view module detail                        | ✔     |            |             |
|                       | Save and Publish                           | publish module                            | ✔     |            |             |
|                       |                                            | save to draft                             | ✔     |            |             |
|                       | Edit Module                                | edit published module                     | ✔     |            |             |
|                       |                                            | continue to edit draft                    | ✔     |            |             |
|                       | Delete Module                              | delete published module                   | ✔     |            |             |
|                       |                                            | delete draft                              | ✔     |            |             |
| Curriculum Management | Create Curriculum                          | edit basic information                    | ✔     |            |             |
|                       |                                            | create session                            | ✔     |            |             |
|                       |                                            | create matching rule                      | ✔     |            |             |
|                       | Save and Publish                           | publish curriculum                        | ✔     |            |             |
|                       |                                            | save to draft                             | ✔     |            |             |
|                       | Assign Baby to Curriculum                  | search baby                               | ✔     |            |             |
|                       |                                            | assign baby                               | ✔     |            |             |
|                       | View Curriculum                            | view curriculum list                      | ✔     |            |             |
|                       |                                            | view curriculum detail                    | ✔     |            |             |
|                       | Edit Curriculum                            | edit published curriculum                 | ✔     |            |             |
|                       |                                            | edit draft curriculum                     | ✔     |            |             |
|                       | Delete Curriculum                          | delete published curriculum               | ✔     |            |             |
|                       |                                            | delete draft curriculum                   | ✔     |            |             |
| Survey Management     | Create/Edit Survey                         | create and edit published or draft survey | ✔     |            |             |
| Export Data           | Export Visits History, CHW List, Baby List |                                           | ✔     |            | ##          |

# Functionality and User Operation Instructions

## 0 Project Management

### 0.1 View Project List

* As a super admin, open the website in a browser and log in successfully. You will see a project list on the project management page.
![0.1_superadmin1](superadmin1.png)

### 0.2 Create/Edit Project

* You can create a new project and set the status as Active or Inactive. After created, admin’s username and password will be generated. Admin can log in if this project is in Active status.
![0.2_superadmin2](superadmin2.png)
![0.2_superadmin3](superadmin3.png)
* You can edit a project name and set the status as Active or Inactive.

## 1 Login and My Account

### 1.1 Login

* As an administrator or supervisor or super admin, open the website https://healthy-future.dhep.org/sign\_in in a browser, enter the correct username and password to log in. In case of forgetting the password, contact the administrator to reset the password in the backend.
![1.1_wlogin](wlogin.png)

### 1.2 My Account

* After logging in, you will be automatically directed to the account management page. Administrators will see the full sidebar menu, while supervisors will only see the account management and baby management options. In the top right corner of the page, you can view your name, role, access the personal center, and the logout button. As shown in the image below, click the 'My Account' button to access the personal center page.

Supervisor：
![1.2_wmyaccount1](wmyaccount1.png)

Admin：
![1.2_wmyaccount2](wmyaccount2.png)

Super admin:
![1.2_wmyaccount3](wmyaccount3.png)

#### 1.2.1 Edit General Information

* After entering my account page, administrators/supervisors can view their personal basic information (name, phone number, permissions) and account information (username, password hidden). By clicking the 'Edit' button, a dialog box will appear to modify personal basic information.
* Basic information can be edited to change the name and contact phone number
* Click 'Submit' to save the changes.
![1.2.1_editadmininfo](editadmininfo.png)

#### 1.2.2 Reset Password

* Administrators/supervisors can click on the 'Reset Password' button in the my account page to modify their password in the pop-up dialog box.
* When changing the password, the correct old password, new password, and confirmation of the new password are required.
* Passwords must be at least 6 characters long. After a successful password change, the system will provide a success message and log the user out, returning to the login page.
![1.2.2_wresetpassword](wresetpassword.png)

#### 1.2.3 Log Out

Administrators/supervisors can click on the logout button located in the fixed area at the top of the page to log out of the system.

## 2 Account Management

After logging in, administrators/supervisors will be automatically directed to the account management page. They can also navigate to the account management page by clicking on the 'Account Management' option in the left sidebar menu from any other page.
![2_accountmanagementlist](accountmanangementlist.png)

### 2.1 Create New User

#### 2.1.1 Create CHW

* Clicking on the 'Create New User' button will bring up a dialog box to edit the new user information. Administrators/supervisors can create community workers. Administrators need to select 'CHW' in the permissions section within the dialog box. Supervisors can only create community workers, with this being the default and only option available to them.
![2.1.1_createchw](createchw.png)

* Name: Supports input of 1-50 characters.
* ID: The community worker's ID cannot be modified and must be unique.
* Area: Input no more than 3 areas which CHWs are responsible for.
* Phone: Supports input of a 5-20 digit mobile phone number.
* Username: The account for the community worker to log in on the app, must be unique.
* Password: The password for the community worker to log in on the app, must be at least 6 characters long.
* After clicking 'Submit,' the community worker will be successfully created.
* Community workers created by supervisors will be automatically linked to themselves and assigned to themselves by default. Community workers created by administrators will be in an unassigned state.

##### 2.1.1.1 Batch New CHW

* Using the "Batch New Account" button, you can create multiple CHW at once.

#### 2.1.2 Create Supervisor

* When selecting 'Supervisor' in the dialog box for creating a new user, administrators can create supervisors.
* Name: Only supports input of 1-50 characters.
* Phone: Only supports input of a 5-20 digit mobile phone number.
* Username: Unique account name for the supervisor to log in to the backend, cannot be duplicated.
* Account Password: Password for the supervisor to log in to the backend, must be at least 6 characters long.
![2.1.2_createsupervisor](createsupervisor.png)

#### 2.1.3 Create Admin

* When selecting 'Admin' in the dialog box for creating a new user, administrators can create administrators.
* Name: Only supports input of 1-50 characters.
* Phone: Only supports input of a 5-20 -digit mobile phone number.
* Username: Unique account name for the administrator to log in to the backend, cannot be duplicated.
* Account Password: Password for the administrator to log in to the backend, must be at least 6 characters long.
* Administrators cannot be deleted after creation.
![2.1.3_createadmin](createadmin.png)

### 2.2 View Users

#### 2.2.1 View User List

* Switch tabs to view the lists of different users.
* The community worker list displays the user's name, ID, area, phon, supervisor, number of babies they are responsible for, and username. Supervisors can only view community workers assigned to themselves, while administrators can view all community workers.
![2.2.1_viewuser1](viewuser1.png)
* The supervisor list displays the name, phone, number of community workers they are responsible for, and username of each supervisor.
![2.2.1_viewuser2](viewuser2.png)
* The administrator list displays the name, phone, and username of each administrator.
![2.2.1_viewuser3](viewuser3.png)

#### 2.2.2 Search CHW

* Users can search for community workers by name, ID, or area labels.
* The search is a fuzzy search, where entering keywords will dynamically update the list. Administrators can search for all community workers, while supervisors can only search within the community workers assigned to themselves.

#### 2.2.3 View User Detail

* From the user list page, clicking on the user you want to view will take you to the details page. You can click on any part of the row to navigate to the details page.
* CHW Detail Page
![2.2.3_chwdetail](chwdetail.png)
* Supervisor Detail Page
![2.2.3_supervisordetail](supervisordetail.png)
* Admin Detail Page
![2.2.3_admindetail](admindetail.png)

### 2.3 Edit User Information

#### 2.3.1 Edit CHW Information by Admin and Supervisor

* Edit Info: On the community worker's details page, clicking on 'Edit' will allow you to modify the community worker's basic information in a pop-up window: name, phone number, and area information. Click 'Submit' to save the changes.
![2.3.1_editchw1](editchw1.png)
* Reset Password: On the community worker's details page, clicking the 'Reset Password' button will allow you to modify the community worker's login password in a pop-up window. The password must be at least 6 characters long. Upon submission, the new password will directly replace the old password. After a successful change, the community worker on the app will be forcibly logged out.
![2.3.1_editchw2](editchw2.png)
* Assign Babies: After creating a community worker, it is necessary to assign babies to them on the details page so that the community worker can view the babies on the app.
* At the bottom of the details page, the list of babies assigned to this community worker is displayed. Clicking on the 'Assign' button will pop up a dialog for selecting babies. The dialog will show a list of babies available for assign. After selecting, clicking 'Add' completes the allocation, and multiple selections are possible. In cases where there are many babies in the list, you can use the search box to search for babies by name, ID, or building address for precise lookup.
![2.3.1_editchw3](editchw3.png)

#### 2.3.2 Edit Supervisor Information

* Edit Profile: On the supervisor's details page, clicking on 'Edit' allows you to modify the basic information of the supervisor in a pop-up window.
![2.3.2_editsupervisor1](editsupervisor1.png)
* Reset Password: On the supervisor's details page, clicking the 'Reset Password' button allows you to modify the supervisor's login password in a pop-up window. The password must be at least 6 characters long. Upon submission, the new password will directly replace the old password. After a successful change, any supervisor who is already logged in on other web platforms will be forcibly logged out during their next interaction.
* Assign New Community Workers: On the supervisor's details page, clicking on the 'Assign New CHW' button pops up a dialog for selecting community workers. The dialog will display a list of community workers available for assignment. After selecting, click 'Add' to complete the assignment, and multiple selections are possible. In cases where there are many community workers in the list, you can use the search box to search by name, ID, or area for precise lookup.
![2.3.2_editsupervisor2](editsupervisor2.png)

#### 2.3.3 Edit Admin Information

* Edit Information: On the administrator's details page, clicking on 'Edit' allows you to modify the basic information of the administrator in a pop-up window.
![2.3.3_editadmin](editadmin.png)
* Reset Password: On the administrator's details page, clicking the 'Reset Password' button allows you to modify the administrator's login password in a pop-up window. The password must be at least 6 characters long. Upon submission, the new password will directly replace the old password. After a successful change, any administrator who is already logged in on other web platforms will be forcibly logged out during their next interaction.

### 2.4 Delete User

#### 2.4.1 Delete CHW by Supervisor and Admin

* When a community worker resigns, they need to be deregistered.
* On the community worker's details page, clicking the "Delete" button in the top right corner can deregister the community worker. Clicking the button will bring up a dialog box.
* If the community worker is responsible for any babies, you will need to select the community worker to whom the responsibilities will be transferred (supervisors can only select community workers they are responsible for), or directly search by name/ID/area in the text box. Only after making this selection can you click on "Delete" to complete the handover and deregistration process.
![2.4.1_deleteuser](deleteuser.png)
* When the community worker does not have any babies assigned, the selection text box should not be displayed. The system should dynamically show or hide the selection text box based on whether the community worker has any babies assigned to them.

## 3 Baby Management

* The baby management is primarily used for managing baby information, including creating babies, assigning babies to community workers, and reviewing requests from community workers regarding baby operations.
* Click on the left menu to access the baby management page, with tabs for switching between the approved and awaiting review lists.
* On the approved page, you can sort by registration date and baby name.
* Using the "Batch Babies" button, you can import multiple baby information at once.
![3_wbabylist1](wbabylist1.png)
* On the awaiting review page, you can sort by modification date and baby name.
![3_wbabylist2](wbabylist2.png)

### 3.1 Approved Baby Management

#### 3.1.1 Create Baby

* Clicking on the "Create New Baby" button in the top right corner of the page will open a dialog for filling in baby information. Here are the input requirements:
* Name: Supports only 1-50 characters.
* ID: The baby's ID, once created, cannot be modified and must be unique (including IDs of babies awaiting review or already archived).
* Gender: Select from Male, Female, or Unknown (choose Unknown if the pregnancy stage makes the gender uncertain).
* Growth Stage: Choose between Unborn or Born.
* If Unborn is selected, you need to choose an estimated due date. The due date cannot be set before today or more than 280 days in the future.
* When selecting "Born," you need to enter the accurate date of birth, which cannot be set to a date after today.
* When selecting "Born," you also need to choose whether to add complementary food and select the feeding Method.
![3.1.1_wcreatebaby](wcreatebaby.png)
* You need to input or select the building address where the baby's family resides, provide a detailed address, and include optional comments. The comments can be viewed and modified by community workers on the app.
* The baby's age will be automatically calculated by the system based on the current date and the specified stage or estimated due date (birth date). This calculation will show the age in months. Users can view this information on the baby's details page.
* After clicking submit, the baby creation is successful.
* At this point, the baby's status defaults to "Approved" and has not been assigned a caregiver or a community worker. Further actions like adding a caregiver and assigning a community worker need to be performed on the baby's details page.

#### 3.1.2 View Baby

##### 3.1.2.1 View Approved Baby List

* In the approved baby list, the following details are displayed: baby status, name, ID, gender, building address, assigned community worker, session attended, and current progress.
* Clicking anywhere on a row in the baby list will take you to the baby's details page.
* The baby list is initially sorted in descending order based on creation time (newest entries first), but you can manually sort it by registration date and baby name as well.

##### 3.1.2.2 View Approved Baby Detail

* On the baby details page, you can view the following information: Baby ID, assigned community worker, baby's details, caregiver information, home visit records, baby information changed records.
![3.1.2.2_wviewbaby1](wviewbaby1.png)
![3.1.2.2_wviewbaby2](wviewbaby2.png)
![3.1.2.2_wviewbaby3](wviewbaby3.png)

##### 3.1.2.3 View Awaiting Review Baby List

* Babies in the awaiting review list cannot have home visits scheduled or started via the app. Therefore, for the smooth scheduling of home visits by community workers, these applications need to be processed promptly on the backend.
* In the list, you can view the submission date (modification date), review type (create, edit, archive), baby name, ID, name, building address, assigned community worker, and current progress.
* The list is sorted in ascending order based on the modification date (earliest modifications appear first), but you can manually sort by modification date and baby name as well.
* Clicking anywhere on a row corresponding to a baby in the list will take you to the details page.

##### 3.1.2.4 View Awaiting Review Baby’s Detail

* The details page for a baby application created by a community worker in the app is displayed as shown in the image.
* When community workers create baby applications, they do not enter a baby ID. Instead, the baby ID field displays "None" and needs to be filled in when approving the application.
![3.1.2.4_viewbabyapplication](viewbabyapplication.png)
* The details page for a modified application created by a community worker in the app should display the updated baby information. At this stage, backend staff need to contact the community worker to verify the accuracy of the information. If there are issues or errors, backend staff can reject the application.
* The details page for an archive application created by a community worker in the app should display the archive baby information and show the reason for archive.

#### 3.1.3 Search Baby

* On the baby list page, you can use the search box to enter keywords such as baby name, ID, or building address to search for specific babies.
* The search scope is limited to the current list page. Therefore, to search for reviewed babies, you need to search within the reviewed page, and to search for pending review babies, you must switch to the pending review list for searching.

#### 3.1.4 Edit Baby

You can edit the baby's information on the baby details page.

##### 3.1.4.1 Edit Assigned CHW of Baby

* Clicking on the "Change CHW" button will bring up a dialog box displaying a list of community workers (supervisors will only see their assigned community workers). The list will exclude the community worker currently associated with the baby.
* You can search for a community worker by name, ID, or building address using the search box at the top. Click on the left dot to select a CHW (single selection), then click "Add" to submit.
* Upon successful submission, the baby will be assigned to the new community worker. If the previous community worker had set up visitation plans, any pending visitation plans will be cleared. The new community worker can view all previous visits in the app, and incomplete visits can be continued.
![3.1.4.1_changechw](changechw.png)

##### 3.1.4.2 Edit Baby Information

* Clicking on the "Edit" button will prompt a dialog box for modifying baby information as shown in the image.
* You can edit details such as the name, gender, building address, detailed address, comments, and other information.
* When the baby is in the expected delivery period, staff can adjust the expected delivery date.
* During the expected delivery period, staff can update the baby's growth stage from unborn to born and input relevant information such as birth day, complementary food, and feeding method.
* Once the baby is confirmed as born, it cannot be changed back to the unborn stage. Therefore, staff need to ensure the baby's birth status before making modifications.
* For babies confirmed as born, you can modify their birthdate, feeding status, and feeding conditions.
![3.1.4.2_weditbaby](weditbaby.png)

##### 3.1.4.3 Add/Edit Caregiver

* On the baby details page, you can perform operations such as adding, viewing, modifying, and deleting caregivers for the baby.
* Clicking on "Add Caregiver" will pop up a dialog box for adding and modifying caregiver information, as shown in the image below.
* You can choose whether the caregiver is the primary one. The caregiver information will be displayed on certain baby cards in the app.
* The first caregiver added will be set as a caregiver by default, regardless of whether they are marked as the primary caregiver.
* When modifying information for other non-primary caregivers, if the "Primary Caregiver" option is changed to "Yes," this caregiver will be set as the primary caregiver, and the original primary caregiver will automatically change to a non-primary caregiver. Therefore, staff cannot and do not need to set the current primary caregiver as a non-primary caregiver; if you try to modify the primary caregiver to a non-primary caregiver, the system will prompt an error: "Please set at least one primary caregiver."
* To edit the caregiver's name: 1-50 characters.
* Select the relation: Relation cannot be selected more than once.
* Edit the phone number: 5-20 digit mobile number.
* Fill in the Other Contact (optional).
* Click "Submit" to complete the addition or modification.
![3.1.4.3_wcaregiver1](wcaregiver1.png)
* A maximum of four caregivers can be added for each baby. When the number of caregivers reaches four, the "Add Caregiver" button will become disabled.
* Click the delete button in the caregiver list to remove a caregiver. The primary caregiver cannot be deleted. If the primary caregiver is selected for deletion, an error message will appear:
![3.1.4.3_wcaregiver2](wcaregiver2.png)
* Click the edit button to modify the details of the caregivers that have already been added.
![3.1.4.3_wcaregiver3](wcaregiver3.png)

#### 3.1.5 Archive Baby

* When a baby is no longer participating in the project or is unable to participate due to certain conditions, the administrator/supervisor can archive the baby.
* To archive, click the "Archive" button on the details page (as shown in the image), and it is mandatory to provide a reason for archive.
* After archive, the baby will no longer appear in the community worker's app, but past records will be saved in the backend. Archived babies will be listed at the end of the reviewed baby list page.
![3.1.5_warchivebaby1](warchivebaby1.png)

##### 3.1.5.1 View Archived Baby Detail

* In the approved baby list, all archived babies are displayed at the end. By clicking on an archived baby, you can view all their information, including the responsible community worker, baby information, caregiver information, and home visit records.
![3.1.5.1_warchivebaby2](warchivebaby2.png)

#### 3.1.6 Reactive Baby

* On the details page of an archived baby, you can click the "Active Baby" button in the upper right corner to reactivate the baby.

### 3.2 Awaiting Baby Management

#### 3.2.1 Review Application

* To approve an awaiting review baby application, enter the details page of the baby. Click the "Approve" button to open a dialog box. Fill in the baby ID, and once completed, click the "Submit" button to finish the process. You can also reject an application.
![3.2.1_approveapplication](approveapplication.png)
* To approve the modification application, enter the modification application details page. Click the "Approve" button to open a dialog box, and then click the "Submit" button again to complete the process. You can also reject an application.
* To approve the archive application, enter the archive application details page. Click the "Approve" button to open a dialog box, and then click the "Submit" button again to complete the process. You can also reject an application.

#### 3.2.2 Edit Awaiting Review Baby’s Information

* You can modify certain baby information on the awaiting review details page.
* The changes will sync directly to the app, and modifying the information will not change the baby's status.

## 4 Module Management

* Administrators can perform module management, while supervisors cannot.
* Click the "Module Management" button in the left menu to enter the module management page. Modules can be understood as the chapters that make up each session, and you can use the module management function to add, delete, and edit the content of these chapters.
![4_modulemanagement](modulemanagement.png)

### 4.1 Create Module

* Click the "Create New Module" button in the upper right corner to directly enter the module editing page.

#### 4.1.1 Edit Module’s Basic Information

* Once you enter the module editing page, start by filling in the basic information for the module:
* Module Name: Up to 40 characters.
* Number: This is used to associate the module when creating a session or for navigation settings after selecting components. Limited to 20 characters, the number must be unique and cannot be duplicated.
* Module Description: Limited to 200 characters.
* Module Theme: Select the module theme category from the dropdown menu.
![4_createmodule](createmodule.png)

#### 4.1.2 Edit Module Content

* Below the module basic information is the module content editing area. You can add components by clicking on the desired component in the right floating menu. Click on the component name to select it, and then click on the component in the menu to add it after the currently selected component.
* If no component is selected, clicking on a menu component will automatically add it to the end. You will need to click the up and down buttons in the upper left corner to adjust the order of the components.
* Components are divided into: Text Components, Media Components, Choice Components, Pagination Divider Components
* You can click the remove button in the upper right corner of a component to delete it.
![4.1.2_editmodule1](editmodule1.png)

##### 4.1.2.1 Edit Text Component

* After clicking "Add Text Component," a text component editing box will appear in the content editing area.
* The text component can be selected from three types: Script Text, Instruction Text, Reference Text
* Different text types will be displayed in varying styles on the app.
* The rich text editor allows you to edit the text by making it bold, italic, and creating ordered or unordered lists. You can also paste text, and the pasted text will automatically clear any original colors and fonts.
![4.1.2.1_editmodule2](editmodule2.png)

##### 4.1.2.2 Edit Media Component

* The media component is used to insert image or video content.
* After clicking "Add Media Component," a media component editing box will appear in the content editing area (as shown in the image).
* In the red-bordered area, you can add descriptive text for the images and videos. Click the "Upload Image" or "Upload Video" button to select and upload images or videos from your computer.
![4.1.2.2_editmodule3](editmodule3.png)

##### 4.1.2.3 Edit Choice Component

* The choice component is used to set up a branching path based on actual question-and-answer scenarios. For example, you can set the question: "Do you breastfeed?" with options "Yes" and "No," each leading to different display content and module navigation logic.
* After clicking "Add Choice Component" on the right, an editing box for the selection component will appear in the content editing area.
* Area ①: Used to edit the text of the choice question.
* Area ②: Used to set the navigation logic that executes after the content of the selected option's sub-level ends.
* Area ③: Used to edit the option text, such as "Yes/No."
* Area ④: Contains the sub-level content under the current option, which is the content displayed in the app after selecting "Yes." This content can be a text component, media component, or another choice component. You can add content by clicking the buttons below, adjust the order with the up and down buttons in the upper left corner, and delete with the remove button in the upper right corner.
* Area ⑤: Used to add another option for this selection component. This option will have its own areas ②, ③, and ④.
* For community workers, the app will first display the question set in area ①, followed by the options and option texts set in areas ③ and ⑤. After selecting an option, the app will navigate to a new page displaying the content edited in area ④. Once the content in area ④ has finished displaying, the system will execute the navigation logic set in area ②.
![4.1.2.3_editmodule4](editmodule4.png)
* In the image above, the selectable navigation logic in area ② has three options, as shown in the following image：
![4.1.2.3_editmodule5](editmodule5.png)

##### 4.1.2.4 Add Pagination Divider Line

* Clicking the "Add Pagination Divider Component" on the right will insert a page break component into the content editing area (as shown in the image).
* The page break component is used to create a page-flipping effect. This means that when community workers view the module on the app, they will need to click "Next" to see the components that come after the page break.
![4.1.2.4_editmodule6](editmodule6.png)

### 4.2 Save and Publish Module

After completing the module editing, you can click the button in the upper left corner to choose either "Save to Draft" or "Save and Publish."

#### 4.2.1 Save and Publish Module

* Clicking "Save and Publish" will directly publish the module. Once published, it will be available for selection and association when creating or editing sessions.

#### 4.2.2 Save Module to Draft

* When you edit a module but do not want to publish it immediately, you can save it as a draft.
* If it’s your first time creating the module, saving it as a draft will put the module in draft status, making it unavailable for selection and association when editing classes.
* If you make modifications to an already published module, saving it as a draft will not affect the published version; it will create a copy instead. The changes will only replace the published version once you click "Save and Publish."

### 4.3 View Module

#### 4.3.1 View Module List

* Click on the "Module Management" in the left menu to enter the module management list page.
* The list displays information such as module status, number, name, and theme.
* Each module is uniquely identified by its number, and there can be at most one published version and one draft copy of a module at the same time.
* Only modules that have never been published will display a status of "Draft" in the list. For published modules, there will always be a published version, so their status will consistently show as "Published." Any draft copies saved afterwards can be edited and viewed through the entry in the details page.
* The sorting method is as follows: modules are first sorted by theme, and within the same theme, they are sorted by number.
![4.3.1_moedulelist](moedulelist.png)

#### 4.3.2 Search Module

You can enter the module name in the search box to search for it.

#### 4.3.3 View Module Detail

* Click on any part of the row for a module in the list to enter the details page.
* If there is an unpublished draft for a published module, a draft notification will appear upon entering the details page.
* The content displayed on the details page will be that of the currently published version. To view the last saved draft content, you will need to click the "Edit Draft" button in the orange area to access the draft (copy) editing page.
* You can scan code on app to preview this module.
![4.3.3_viewmodule](viewmodule.png)

### 4.4 Edit Module

#### 4.4.1 Edit Published Module

* When you enter the details page of a published module, if there is a draft available, you will not be able to directly edit the currently published content. Instead, you can either continue editing the draft or delete the unpublished draft before you can edit the published content.
* If there is no draft for the published module, you can click the "Edit Module" button to directly make edits to the published content.

#### 4.4.2 Edit Draft

* When you enter the details page of an unpublished module draft, you can click the "Edit Module" button to directly edit it.
* To edit a previously saved draft of a published module, you need to go to the details page of the published module and click the "Edit Draft" button in the orange area to resume editing.

### 4.5 Delete Module

#### 4.5.1 Delete Published Module

* A published module can be deleted by clicking the "Delete Module" button on the details page.
* If there is a draft copy of the module, deleting the module will also remove the draft.
* Additionally, if the module is associated with any sessions, deleting the module will result in the loss of that module's content in those sessions.

#### 4.5.2 Delete Draft

* You can click the "Delete Draft" button in the orange area on the details page to delete the module's draft copy. Deleting the draft will not affect the published content.

#### 4.5.3 Copy Module

* You can click the "Copy Module" button to make a copy.

## 5 Curriculum Management

* The curriculum consists of sessions and is designed to automatically match appropriate session content combinations for community workers' app based on set rules for different babies' home visits.

### 5.1 Create Curriculum

* Click on "Curriculum Management" in the left menu to enter the curriculum management list page. Then, click the "Create New Curriculum" button in the upper right corner to access the editing page.
![5.1_createcurr1](createcurr1.png)
![5.1_createcurr2](createcurr2.png)

#### 5.1.1 Edit Curriculum Basic Information

* Enter curriculum name and description.

#### 5.1.2 Create Session

* Clicking the "Add New Session" button will open a dialog box for editing session information, as shown in the image below:
* Fill in Session Number
* Fill in Session Name
* Fill in Session Description: The description will be displayed in the app each time the class starts.
* Select Applicable Baby Stage: Either "Unborn" or "Born."
* Fill in Days Pregnant or Days Since Birth: The applicable day range for the session is based on the session content and will determine whether this session can be added when setting matching rules.
* The number entered for the day range must have the latter greater than the former, and it cannot overlap with the applicable ranges of other sessions. For example, if you have already created a session with a range of 71-100 days unborn, you can only create sessions within the ranges of 1-70 or 101-280 unborn. Ranges like 60-80, 80-120, or 60-120 are not allowed.
* Pregnancy Days to Month Conversion Table / Days Since Birth to Month Conversion Table

| Days to Due Date | Pregnancy ( Unborn Days) |     | Days Since Born                      | Born (Month) |
| ---------------- | ------------------------ | --- | ------------------------------------ | ------------ |
| 0-30             | 280-251                  |     | 0-30                                 | 1            |
| 31-50            | 250-221                  |     | 31-60                                | 2            |
| 61-90            | 220-191                  |     | 61-90                                | 3            |
| 91-120           | 190-161                  |     | 91-120                               | 4            |
| 121-150          | 160-131                  |     | 121-150                              | 5            |
| 151-180          | 130-101                  |     | 151-180                              | 6            |
| 181-210          | 100-71                   |     | 181-210                              | 7            |
|                  |                          |     | 211-240                              | 8            |
|                  |                          |     | 241-270                              | 9            |
|                  |                          |     | 271-300                              | 10           |
|                  |                          |     | This continues up to the 18th month. |              |

* Add Module: You can add a module by entering the module number. This can be done by selecting from a dropdown list or by directly typing in the text box.
* Add Survey: Insert the survey, so that CHW will see it in session on app.
* Add SMS/Text Survey Link: (This feature is not yet available.)
![5.1.2_createcurr3](createcurr3.png)
* Hovering over the exclamation mark on the right side of the session list will display important notes regarding session editing.
![5.1.2_createcurr4](createcurr4.png)
* Hovering over the exclamation mark on the right side of the session list operations will display important notes regarding the deletion of the session.
![5.1.2_createcurr5](createcurr5.png)

#### 5.1.3 Create Matching Rule

* Fill in the rule name, such as "Pregnancy Courses for 4-6 Months."
* Select the applicable baby stage and fill in the date range: the end date must be greater than or equal to the start date.
* When adding included sessions, you can only select sessions that fall within this range. For example, if the range is set to 71-160 days unborn, only session that are suitable for the range of 71-160 days unborn will be displayed and available for addition.
![5.1.3_createcurr6](createcurr6.png)

### 5.2 Save and Publish Curriculum

#### 5.2.1 Publish Curriculum

* After creating or editing the curriculum, clicking "Save and Publish" will publish it. Once published, you can assign babies for community workers to conduct home visits.
* Similar to module publishing, after editing a draft copy of the curriculum, you can also publish it to update the previously published version of the curriculum.

#### 5.2.2 Save Curriculum to Draft

* When you edit a curriculum but do not want to publish it immediately, you can save it as a draft. If it’s your first time creating this curriculum, saving it as a draft will put it in draft status, and you will not be able to assign babies or match sessions.
* If you make modifications to an already published curriculum, saving it as a draft will not affect the published version; it will create a copy instead. The changes will only replace the published version once you click "Save and Publish."

### 5.3 Assign Baby to Curriculum

* After publishing the curriculum, you need to assign babies to the curriculum in order for community workers to match these with sessions when scheduling home visits.
* Click the "Assign Baby" button to open the dialog box displaying the list of assigned babies.
![5.3_assignbabytocurr1](assignbabytocurr1.png)
* In the dialog box, click "Add New Baby" to open the baby selection dialog.
![5.3_assignbabytocurr1](assignbabytocurr2.png)

#### 5.3.1 Search Baby to Assign to Curriculum

* In the pop-up baby selection dialog, you can enter the baby's name, ID, or building address in the search box at the top to search.
* This search function is a fuzzy search, and the system will automatically display relevant results that contain the keywords. This means that even if you enter only part of the information, the system will show all matching babies in the list, making it easier for you to quickly find the desired baby.

#### 5.3.2 Assign Baby to Curriculum

* In the list, select the appropriate babies; multiple selections are allowed. Click "Add" to complete the assignment.
* Once the curriculum is assigned to the babies, community workers will be able to match the sessions within this curriculum when setting up home visit arrangements.
* The assignment operation will automatically replace the previously assigned curriculum for the babies.

### 5.4 View Curriculum

#### 5.4.1 View Curriculum List

* Click on "Curriculum Management" in the left menu to display the curriculum management list page.
* On this list page, you can view the curriculum status, name, and the "Assign Baby" button.

#### 5.4.2 View Curriculum Detail

* Click on any part of the curriculum in the list to enter the details page.
* The image below shows the details page of a curriculum that is published and has a draft copy available.
![5.4.2_viewcurr](viewcurr.png)

### 5.5 Edit Curriculum

#### 5.5.1 Edit Published Curriculum

* Upon entering the details page of a published curriculum, if a draft exists, you will not be able to directly edit the currently published content. Instead, you can either continue editing the draft or delete the unpublished draft before you can edit the published content.
* If there is no draft for the published curriculum, you can click the "Edit" button to directly make edits.

#### 5.5.2 Continue to Edit Curriculum Draft

* When you enter the details page of an unpublished curriculum draft, you can click the "Edit" button to directly make edits.
* To edit a previously saved draft of a published outline, you need to go to the details page of the published curriculum and click the "Edit Draft" button in the orange area to resume editing.

### 5.6 Delete Curriculum

#### 5.6.1 Delete Published Curriculum

* A published curriculum can be deleted by clicking the "Delete" button on the details page.
* If there is a draft copy of the curriculum, deleting the curriculum will also remove the draft.
* Additionally, if the curriculum is associated with any babies, deleting the curriculum will result in the loss of the content for home visits that match this curriculum, and any pending home visit plans associated with this curriculum will be cleared.

#### 5.6.2 Edit Curriculum Draft

* On the details page, you can click the "Delete Draft" button in the orange area to remove the draft copy of the curriculum. Deleting the draft will not affect the published content.
* Unpublished curriculum draft can be deleted directly.

## 6 Survey Management

* After logging in as an administrator, click on "Survey Management" in the left menu to navigate to the survey management page.

### 6.1 Create Survey

* Click on "Survey Management" in the left menu to enter the survey management list page.
![6.1_createsurvey1](createsurvey1.png)
* Click the "Create Survey" button in the upper right corner to enter the creation page. The survey content supports text questions, single-choice questions, and multiple-choice questions.
![6.1_createsurvey2](createsurvey2.png)
* Click the "Save to Draft" button to save the survey in "Draft Status." Click the "Save and Publish" button to save the survey in "Published Status."

### 6.2 View Survey List

* Click on "Survey Management" in the left menu to enter the survey management list. The list displays the survey status, survey name, and total number of questions. By default, the list is sorted in descending order by creation time (with the most recently created questionnaires appearing first).
![6.2_surveylist](surveylist.png)

### 6.3 View Survey Detail

* You can view Survey Name and Content in Detail Page.
![6.3_surveydetail1](surveydetail1.png)

### 6.4 Edit Survey

* On the survey viewing page, click the "Edit" button to enter the survey editing page.
* You can modify the survey name and the description.
* When editing a survey with "Published" status, after making the necessary modifications, click the "Save and Publish" button. The survey will be saved and successfully published, and the page will redirect to the viewing page of that survey, displaying the updated survey information.
* When editing a survey with "Published" status, after making the necessary modifications, click the "Save to Draft" button. This will save an unpublished draft, while the survey viewing page will continue to display the previously published content.
* You can choose to delete the draft or continue editing it.
![6.4_editsurvey](editsurvey.png)
* When editing a survey with "Draft" status, after completing your modifications, clicking either the "Save to Draft" or "Save and Publish" button will successfully save the survey. The page will then redirect to the viewing page of that survey, displaying the updated survey information.

### 6.5 Delete Survey

* On the survey viewing page, click the "Delete" button to remove the survey.
* Once deleted, the survey content cannot be recovered.
![6.5_deletesurvey](deletesurvey.png)
* If the survey has already been used in a session, it cannot be deleted.

### 6.6 Use Survey

In the curriculum editing page, when editing a specific session in the session list, the survey automatically associates with all surveys available. You can select the questionnaire that corresponds to the session.
![6.6_usesurvey](usesurvey.png)

## 7 Export Data

After logging in as an administrator, click the "Data Export" button in the header to export home visit data, CHW (Community Health Worker) data, and baby data.
![7_exportdata](exportdata.png)

### 7.1 Export Completed and Expired Visits Data

In the data export popup, select the data category "Completed Home Visits (Completed, Expired)" and choose the time range. Click the "Submit" button to export all completed and expired home visit data in XLSX format. The file will be named "visit.xlsx".

### 7.2 Export Scheduled, Incomplete and Canceled Visits

In the data export popup, select the data category "Incomplete Home Visits (Scheduled, Incomlete, Canceled)" and click the "Submit" button. This will export all incomplete home visit data in XLSX format. The file will be named "incomplete visit.xlsx".

### 7.3 Export CHW Data

In the data export popup, select the data category "CHW" and click the "Submit" button. This will export all community worker data in XLSX format, with the file named "chw.xlsx."

### 7.4 Export Baby Data

In the data export popup, select the data category "Baby" and click the "Submit" button. This will export all baby data in XLSX format, with the file named "baby.xlsx."

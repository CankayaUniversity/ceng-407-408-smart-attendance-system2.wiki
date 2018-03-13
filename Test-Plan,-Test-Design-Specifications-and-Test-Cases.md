Table of Contents

1.	INTRODUCTION	1
1.1	Version Control	1
1.2	Overview	1
1.3	Scope	1
1.4	Terminology	1
2.	FEATURES TO BE TESTED	1
2.2 Web Application	1
3.	ITEM PASS/FAIL CRITERIA	2
3.1	Exit Criteria	2
4.	REFERENCES	2
5.TEST DESIGN SPECIFICATIONS	3
5.1 Mobile Application (MA)	3
5.1.1  Subfeatures to be tested	3
5.1.1.1 Register (MA.RG)	3
The participant can indicate his/her personal information to login the system.	3
5.1.1.2 Login (MA.LG)	3
5.1.1.3 Display Menu (MA.DSP)	3
The participant can display menu and can select operation.	3
5.1.1.4 Check-in (MA.CHK)	3
The participant can check-in through iBeacon devices.	3
5.1.1.5 List Attendance (MA.LST)	3
5.1.1.6 Logout (MA.LGT)	3
5.2  Web Application (WA)	7
5.2.1  Subfeatures to be tested	7
5.2.1.1 Login (WA.LG)	7
5.2.1.2 Display Menu (WA.DSP)	7
The participant can display menu and can select operation.	7
5.2.1.3 Add Course (WA.ADD)	7
The participant can add new course in the web application.	7
5.2.1.4 Report Attendance(WA.RPR)	7
5.2.1.5 Logout (WA.LGT)	7
5.	Detailed Test Cases	10
5.1	MA.RG.01	10
5.2	MA.RG.02	10














	
	 
1.	INTRODUCTION
1.1	Version Control

Version No	Description of Changes	Date
1.0	First Version	March13, 2018

1.2	Overview
The use case of Smart Attendance System : Smart Attendance Tracking and Monitoring System using BLE Beacon users namely participant and admin which had been determined in SRS document will be tested.

1.3	Scope
This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.

1.4	Terminology


Acronym	Definition
MA	Mobile Application 
WA	Web Application
iBeacon	Bluetooth low energy devices






2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.

2.1 Mobile Application 
Mobile application design includes signal control system and information sending system. This allows the mobile application to run smoothly with subsystems. Mobile application includes register system, login system, display menu option, check-in system, list attendance option, logout system. All component will be tested.

2.2 Web Application
Web application design include taking information system. Through this subsystem, the web application communicates with the mobile application. Web application includes login system, display menu option, add course option, report attendance option and logout system. All component will be 
	
3.	ITEM PASS/FAIL CRITERIA
3.1	Exit Criteria

•	100% of the test cases are executed
•	99.9% of the test cases passed
•	All High and Medium Priority test cases passed

4.	REFERENCES
[1] Group17_ SRS_V1.1, 13 March,2018 
[1] Group17_ SDD_V1.1, 13 March,2018 

     

 5.TEST DESIGN SPECIFICATIONS
 5.1 Mobile Application (MA)
 5.1.1  Subfeatures to be tested
 5.1.1.1 Register (MA.RG)
The participant can indicate his/her personal information to login the system.
 5.1.1.2 Login (MA.LG)
The participant has to login the mobile application system by entering email and password.
5.1.1.3 Display Menu (MA.DSP)
The participant can display menu and can select operation.
5.1.1.4 Check-in (MA.CHK)
The participant can check-in through iBeacon devices.
5.1.1.5 List Attendance (MA.LST)
The participant can display list of attendance table through list attendance button.
5.1.1.6 Logout (MA.LGT)
The participant can logout the mobile application through logout button.



















5.1.2 Test Cases


TC ID	Requirements	Priority	Scenario Description
MA.RG.01	
3.2.1	
H	Enter a valid user email and password.

MA.RG.02	
3.2.1	
H	Enter a invalid user email and password.


TC ID	Requirements	Priority	Scenario Description

MA.LG.01	
3.2.1	
H	
Enter a valid user email and password.

MA.LG.02	
3.2.1	
H	
Enter a valid user email and invalid password.

TC ID	Requirements	Priority	Scenario Description

MA.DSP.01	
3.2.1	
H	
Select “Display Menu” button. After selecting, the application will be display menu.
 

TC ID	Requirements	Priority	Scenario Description

MA.CHK.01	
3.2.2	
H	
Select “Check-in” button. After selecting, the application will be saved check-in.

TC ID	Requirements	Priority	Scenario Description

MA.LST.01	
3.2.2	
L	
Select “List Attendance” button. After selecting, the simulation will display list of attendance.

TC ID	Requirements	Priority	Scenario Description

MA.LGT.01	
3.2.2	
L	Select “Logout” button. After selecting, the application will direct the home page.

 


5.2  Web Application (WA)
5.2.1  Subfeatures to be tested
 5.2.1.1 Login (WA.LG)
The participant has to login the mobile application system by entering email and password.
 5.2.1.2 Display Menu (WA.DSP)
The participant can display menu and can select operation.
5.2.1.3 Add Course (WA.ADD)
The participant can add new course in the web application.
5.2.1.4 Report Attendance(WA.RPR)
The participant can display list of attendance table through report attendance button.
5.2.1.5 Logout (WA.LGT)
The participant can display list of attendance table through list attendance button.

 
5.2.2 Test Cases

TC ID	Requirements	Priority	Scenario Description

WA.LG.01	
3.2.1	
H	
Enter a valid user email and password.

WA.LG.02	
3.2.1	
H	
Enter a valid user email and invalid password.

TC ID	Requirements	Priority	Scenario Description

WA.DSP.01	
3.2.3	
H	
Select “Display Menu” button. After selecting, the application will be display menu.


 
TC ID	Requirements	Priority	Scenario Description

WA.ADD.01	
3.2.3	
H	
Select “Add Course” button. After selecting, the application will be saved new course.


TC ID	Requirements	Priority	Scenario Description

WA.RPR.01	
3.2.3	
H	
Select “Report Attendance” button. After selecting, the application will be display list of attendance.




TC ID	Requirements	Priority	Scenario Description

WA.LGT.01	
3.2.3	
L	
Select “Logout” button. After selecting, the application will direct the home page.






 


5.	Detailed Test Cases
5.1	MA.RG.01


TC_ID	MA.RG.01
Purpose	Create new user through valid personal information.
Requirements	3.2.1
Priority	High
Estimated Time Needed	1 Minutes
Dependency	Register page should be open.
Setup	The application should install on the mobile phone.
Procedure	[A01] Go to register page.
	[A02] Enter valid user email.
	            [A03] Enter valid user password.
	            [A04] Click on the "Save" button.
	              [V01] Observe that the Register is successfully and the display menu page appears. 
Cleanup	Exit

5.2	MA.RG.02

TC_ID	MA.RG.02
Purpose	Create new user through valid personal information.
Requirements	3.2.1
Priority	High
Estimated Time Needed	1 Minutes
Dependency	Register page should be open.
Setup	The application should install on the mobile phone.
Procedure	            [A01] Go to register page.
	            [A02] Enter invalid user email.
	            [A03] Enter valid user password.
	            [A04] Click on the "Save" button.
	            [V01] Observe that the Register is unsuccessfully and the display error message.
Cleanup	Exit
 
6.3 MA.LG.01

TC_ID	MA.LG.01
Purpose	Enter a valid email and password.
Requirements	3.2.1
Priority	High
Estimated Time Needed	1 Minutes
Dependency	Login page should be opened.
Setup	An user should be created.
Procedure	 [A01] Go to Login page
	 [A02] Enter a valid  user email.
	 [A03] Enter a valid  user password.
	 [A04] Click on the "Login" button.
	 [V01] Observe that the Login is successfully and the display menu page appears. 
Cleanup	 Exit

6.4 MA.LG.02

TC_ID	MA.LG.02
Purpose	Enter a invalid email and password.
Requirements	3.2.1
Priority	High
Estimated Time Needed	1 Minutes
Dependency	Login page should be opened.
Setup	An user should be created.
Procedure	 [A01] Go to Login page
	 [A02] Enter a valid  user email.
	 [A03] Enter a invalid  user password.
	 [A04] Click on the "Login" button.
	 [V01] Observe that the Login is unsuccessfully and the display error message. 
Cleanup	 Exit

 

6.5 MA.DSP.01


TC_ID	MA.DSP.01
Purpose	Display menu and select option.
Requirements	3.2.1
Priority	High.
Estimated Time Needed	2 Minutes
Dependency	User should be loginned.
Setup	The application should install on the mobile phone.
Procedure	[A01] Go to login page.
	[A02] User login successfully.
	[A03] Click on the “Display Menu” button.
	[V01] Observe that the display menu page appears. 
Cleanup	Exit

6.6 MA.CHK.01

TC_ID	MA.CHK.01

Purpose	Check-in operation.
Requirements	3.2.1
Priority	High.
Estimated Time Needed	1 Minutes
Dependency	User should be loginned
Setup	User's bluetooth must be opened their mobile phone.
Procedure	[A01] Go to display menu page.
	[A02] Select “Check-in" button.
	[V01] Observe that check-in saved be successfully.
Cleanup	-
 

6.7 MA.LST.01


TC_ID	MA.LST.01
Purpose	Display list of attendance list.
Requirements	3.2.2
Priority	Low
Estimated Time Needed	1 Minutes
Dependency	User should be loginned
Setup	The application should install on the mobile phone.
Procedure	[A01] Go to display menu page.
	[A02] Select “List Attendance” button.
	[V01] Observe that mobile application display list of attendance.
Cleanup	Exit

6.8 MA.LGT.01

TC_ID	MA.LGT.01
Purpose	Logout the mobile application.
Requirements	3.2.2
Priority	Low
Estimated Time Needed	1 Minutes
Dependency	User should be loginned
Setup	The application should install on the mobile phone.
Procedure	  [A01] Select “Logout” button.
	[V01] Observe that the mobile application will direct the home page.

Cleanup	 -
 
6.9 WA.LG.01

TC_ID	WA.LG.01
Purpose	Enter a valid email and password.
Requirements	3.2.1
Priority	High
Estimated Time Needed	1 Minutes
Dependency	Login page should be opened.
Setup	An user should be created.
Procedure	 [A01] Go to Login page
	 [A02] Enter a valid  user email.
	 [A03] Enter a valid  user password.
	 [A04] Click on the "Login" button.
	 [V01] Observe that the Login is successfully and the display menu page appears. 
Cleanup	 Exit

6.10 WA.LG.02

TC_ID	WA.LG.02
Purpose	Enter a invalid email and password.
Requirements	3.2.1
Priority	High
Estimated Time Needed	1 Minutes
Dependency	Login page should be opened.
Setup	An user should be created.
Procedure	 [A01] Go to Login page
	 [A02] Enter a valid  user email.
	 [A03] Enter a invalid  user password.
	 [A04] Click on the "Login" button.
	 [V01] Observe that the Login is unsuccessfully and the display error message. 
Cleanup	 Exit

 

6.11 WA.DSP.01
TC_ID	WA.DSP.01
Purpose	Display menu and select option.
Requirements	3.2.1
Priority	High
Estimated Time Needed	1 Minutes
Dependency	User should be loginned.
Setup	The application should be opened.
Procedure	[A01] Go to login page.
	[A02] User login successfully.
	[A03] Click on the “Display Menu” button.
	[V01] Observe that the display menu page appears. 
Cleanup	Exit



6.12 WA.ADD.01
TC_ID	WA.ADD.01
Purpose	Create and add new course in the web application.
Requirements	3.2.2
Priority	High
Estimated Time Needed	2 Minutes
Dependency	User should be loginned
Setup	The application should be opened.
Procedure	[A01] Go to display menu page.
	[A02] Select “Add course” button.
	[A03] Fill in the text box rightly.
	[V01] Observe that the web application saved new course.
Cleanup	Exit


 
6.13 WA.RPR.01

TC_ID	WA.RPR.01
Purpose	Display list of attendance list.
Requirements	3.2.2
Priority	High
Estimated Time Needed	1 Minutes
Dependency	User should be loginned
Setup	The application should be opened.
Procedure	[A01] Go to display menu page.
	[A02] Select “List Attendance” button.
	[V01] Observe that web application display list of attendance.
Cleanup	Exit



6.14 WA.LGT.01


TC_ID	WA.LGT.01
Purpose	Logout the web application.
Requirements	3.2.2
Priority	Low
Estimated Time Needed	1 Minutes
Dependency	User should be loginned.
Setup	The application should be opened.
Procedure	  [A01] Select “Logout” button.
	   [V01] Observe that the web application will direct the home page.

Cleanup	 -
 


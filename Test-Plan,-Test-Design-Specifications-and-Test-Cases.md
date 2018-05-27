Table of Contents <br>
1.	INTRODUCTION	<br>
1.1	Version Control	<br>
1.2	Overview	<br>
1.3	Scope	<br>
1.4	Terminology	<br>
2.	FEATURES TO BE TESTED	<br>
2.2 Web Application	<br>
3.	ITEM PASS/FAIL CRITERIA	<br>
3.1	Exit Criteria	<br>
4.	REFERENCES	<br>
5.TEST DESIGN SPECIFICATIONS	<br>
5.1 Mobile Application (MA)	<br>
5.1.1  Subfeatures to be tested	<br>
5.1.1.1 Register (MA.RG)	<br>
5.1.1.2 Login (MA.LG)	<br>
5.1.1.3 Display Menu (MA.DSP)	<br>
5.1.1.4 Check-in (MA.CHK)	<br>
5.1.1.5 List Attendance (MA.LST)	<br>
5.1.1.6 Logout (MA.LGT)	<br>
5.2  Web Application (WA)	<br>
5.2.1  Subfeatures to be tested	<br>
5.2.1.1 Login (WA.LG)	<br>
5.2.1.2 Display Menu (WA.DSP)	<br>
5.2.1.3 Add Course (WA.ADD)	<br>
5.2.1.4 Report Attendance(WA.RPR)	<br>
5.2.1.5 Logout (WA.LGT)	<br>
6.Detailed Test Cases	<br>
6.1MA.RG.01	<br>
6.2MA.RG.02	<br>
6.3 MA.LG.01<br>
6.4 MA.LG.02<br>
6.5 MA.DSP.01<br>
6.6 MA.CHK.01<br>
6.7 MA.LST.01<br>
6.8 MA.LGT.01<br>
6.9 WA.LG.01<br>
6.10 WA.LG.02<br>
6.11 WA.DSP.01<br>
6.12 WA.ADD.01<br>
6.13 WA.RPR.01<br>
6.14 WA.LGT.01<br>






















	
	 
1.	INTRODUCTION<br>

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.21.00.png)

1.1	Version Control<br>

Version No	Description of Changes	Date<br>
1.0	First Version	March13, 2018<br>

1.2	Overview<br>
The use case of Smart Attendance System : Smart Attendance Tracking and Monitoring System using BLE Beacon users namely participant and admin which had been determined in SRS document will be tested.<br>

1.3	Scope<br>
This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.<br>

1.4	Terminology<br>

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.21.13.png)

<br>






2.	FEATURES TO BE TESTED<br>
This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.<br>

2.1 Mobile Application <br>
Mobile application design includes signal control system and information sending system. This allows the mobile application to run smoothly with subsystems. Mobile application includes register system, login system, display menu option, check-in system, list attendance option, logout system. All component will be tested.<br>

2.2 Web Application<br>
Web application design include taking information system. Through this subsystem, the web application communicates with the mobile application. Web application includes login system, display menu option, add course option, report attendance option and logout system. All component will be tested.<br>
	
3.	ITEM PASS/FAIL CRITERIA<br>
3.1	Exit Criteria<br>

•	100% of the test cases are executed<br>
•	99.9% of the test cases passed<br>
•	All High and Medium Priority test cases passed<br>

4.	REFERENCES<br>
[1] Group17_ SRS_V1.1, 13 March,2018 <br>
[1] Group17_ SDD_V1.1, 13 March,2018 <br>

     

 5.TEST DESIGN SPECIFICATIONS<br>
 5.1 Mobile Application (MA)<br>
 5.1.1  Subfeatures to be tested<br>
 5.1.1.1 Register (MA.RG)<br>
The participant can indicate his/her personal information to login the system.<br>
 5.1.1.2 Login (MA.LG)<br>
The participant has to login the mobile application system by entering email and password.<br>
5.1.1.3 Display Menu (MA.DSP)<br>
The participant can display menu and can select operation.<br>
5.1.1.4 Check-in (MA.CHK)<br>
The participant can check-in through iBeacon devices.<br>
5.1.1.5 List Attendance (MA.LST)<br>
The participant can display list of attendance table through list attendance button.<br>
5.1.1.6 Logout (MA.LGT)<br>
The participant can logout the mobile application through logout button.<br>


























5.1.2 Test Cases<br>

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.21.57.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.22.09.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.22.21.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.22.30.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.22.40.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.22.48.png)




 


5.2  Web Application (WA)<br>
5.2.1  Subfeatures to be tested<br>
 5.2.1.1 Login (WA.LG)<br>
The participant has to login the mobile application system by entering email and password.<br>
 5.2.1.2 Display Menu (WA.DSP)<br>
The participant can display menu and can select operation.<br>
5.2.1.3 Add Course (WA.ADD)<br>
The participant can add new course in the web application.<br>
5.2.1.4 Report Attendance(WA.RPR)<br>
The participant can display list of attendance table through report attendance button.<br>
5.2.1.5 Logout (WA.LGT)<br>
The participant can display list of attendance table through list attendance button.<br>

 
5.2.2 Test Cases<br>
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.23.09.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.23.21.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.23.30.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.23.39.png)
![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.23.46.png)

6.Detailed Test Cases <br/>
6.2.1 MA.LG.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.27.27.png)

6.2.2 MA.LG.02


![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.27.38.png)

6.2.3 MA.DSP.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.28.12.png)

6.2.4 MA.CHK.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.28.21.png)

6.7 MA.LST.016.8 MA.LGT.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.28.31.png)

6.8 MA.LGT.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.28.38.png)

6.9 WA.LG.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.28.47.png)

6.10 WA.LG.02

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.28.58.png)

6.11 WA.DSP.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.29.07.png)

6.12 WA.ADD.016.13 WA.RPR.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.29.16.png)

6.13 WA.RPR.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.29.30.png)

6.14 WA.LGT.01

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Ekran%20Resmi%202018-05-27%2021.29.36.png)






 



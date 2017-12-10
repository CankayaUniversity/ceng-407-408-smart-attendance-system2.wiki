# **Software Requirements Specification** <br>
# **Table Of Content**<br>
**1.INTRODUCTION**<br>
**1.1 Purpose**<br>
**1.2 Product Scope**<br>
**1.3 References**<br>
**2. OVERAL DESCRIPTION**<br>
**2.1 Product Perspective**<br>
 **2.1.1 Development Methodology**<br>
**2.2 User Characteristic**<br>
 **2.2.1 Students**<br>
 **2.2.2 Teachers**<br>
 **2.2.3 Administrator**<br>
**2.3 Product Function**<br>
**3. REQUIREMENTS SPECIFICATION**<br>
**3.1 External Interface Requirements**<br>
 **3.1.1 User Interfaces**<br>
 **3.1.2 Hardware Interfaces**<br>
 **3.1.3 Software Interfaces**<br>
 **3.1.4 Communications Interfaces**<br>
**3.2 Functional Requirements**<br>
 **3.2.1 Mobile Application Use Case**<br>
 **3.2.2 Web Application Use Case**<br>
**3.3 Non Functionla Requirements**<br>
 **3.3.1 Performance Requirements**<br>
 **3.3.2 Safety Requirements**<br>
 **3.3.3 Adaptability Requirements**<br>
 **3.3.4 Scalability Requirements**<br>
 **3.3.5 Usability Requirements**<br>
 **3.3.6 Security Requirements**<br>
**4.REFERENCES**<br>
# **1.Introduction**<br>
**1.1 Purpose**<br>
The Smart Attendance System aims to be a system of documenting student participation through mobile phone.The smart attendance system consist of three basic forms. These are the Ibeacon device, the mobile application and the web application. The three structures will interact with each other. Ibeacon device will send the signal to the mobile application. The signal recognized by the mobile application will be interpreted and the web application will send relevant information and the process will be completed in this way. <br>
 
**1.2 Product Scope**<br>
Today, although technology is advancing day by day, traditional techniques are being continued in some areas. This often leads to material and moral negative consequences. Nowadays, most of universities students are required to attend classes. However, in order to document this participation, students usually sign every course they attend. In a further method, the number of participants and the number of participants is determined by the instructor who teaches. This situation causes both loss of time and leads to some human errors. Therefore we developed a smart attendance system on the grounds that a technology should be developed so that students and instructors would not suffer from such situations. The basic building block of this system is almost all of the smartphones available to students. Secondly, the bluetooth low energy devices will be installed in the classrooms. There are many types of these devices. However, for security reasons, we chose the Ibeacon device, which we found to be successful in terms of price and performance. This device will be placed in the classroom. Students will check in to certify that they are there when they enter the classrooms. It is enough for smart devices to have Bluetooth turned on. Students will be able to certify their personal information through their application in the course of their registration. In addition, the teaching staff will be able to see the number of attendance at the lectures and the information of the participating students whenever they want. The lecturers will be able to add semester courses and view attendance in classes by logging in to the web application through personal information. We believe that the material and spiritual return of these technologies to schools will be positive. <br>
 
**1.3 References**<br>
Term 
Definition 
Participant 
The user who interacts with the mobile application or web application. Generally students and teachers 
Stakeholder 
Any person who has contribution in the project 
 
 
 
# **2.Overal Description**<br>
**2.1 Product Perspective**<br>
The Smart attendance system can be thought of as a program that basically detects the location. However, it is now known that many systems utilize location determination. This and similar systems are used in many areas. such as parking system or product location detection system. This idea has been tried to be used in schools. Similar systems have been made with diverse devices, but has not been achieved common use. <br>
**2.1.1. Development Methodology**<br>
We used an iterative development model to build our system. Iterative development model starts with full system, then changes functionalities of each subsystem with each new release. Software life cycle consists of 6 steps: planning, requirements, analysis 
design, implementation, test, evaluation. Four step planning, requirements, analysis 
design, implementation creates a loop. This loop continues until the software has reached the required threshold. If these steps are completed, the test and evaluation steps can be taken. If a problem is encountered while continuing the steps, it is returned to the requirements step again. However, after the software reaches a certain degree, this cycle is exited. This model is more advantageous than the waterfall model with the return feature. In addition, we created a hybrid model by taking advantage of some features in the scrum model during the development process. In Scrum model, daily meetings are held. We have created our product development model by combining this feature of the Scrum model with the iterative model. 
<br> 
**2.2 User Characteristic<br>**
2.2.1 **Students**  <br>
2.2.1.1 Student must be a student at Cankaya University. <br>
2.2.1.2 Student must take the related courses in the semester. <br>
2.2.1.3 Student must know how to use the mobile application. <br>
 

2.2.2 **Teachers**  <br>
2.2.2.1Teacher must be a lecturer at Cankaya University.<br> 
2.2.2.2 Teacher must give the related courses in the semester. <br>
2.2.2.3 Teacher must know how to use the web application. <br>
2.2.3 **Administrator** <br>
2.2.3.1 Administrator must be employee at Cankaya University. <br>
2.2.3.2 Administrator must have knowledge of software life cycle. <br>
2.2.3.3 Administrator must have knowledge of IOS. <br>
2.3 Product Functions<br>
The system is composed of three main components. The first component mobile application is designed for the use of students. The students will register for application and then login. Students will be able to access the attendance list through the web application. The second component is web application. Teachers can login to the system and then add the lessons they have opened during the semester and make the necessary arrangements. In the meantime, students and teachers can access the attendance list via web applicationThe third component, the Ibeacon device, will send a signal to the mobile application used by the students to determine the location. When the student receives a signal from the mobile application Ibeacon the document will be kept on the web application and will be available to both the students and the teacher. <br>
 
 
_Figure 1 Components of System _<br>
 
 
# **3. REQUIREMENTS SPECIFICATION**<br>
**3.1 External Interface Requirements**<br>
 
**3.1.1 User Interfaces**<br>
The first user interface will be worked on any web browser for web application and second user interface which is mobile application will be worked on IOS 11. <br>
  
**3.1.2 Hardware Interfaces**<br>
The smart attendance system requires Ibeacon , Iphone and any computer.<br> 
**3.1.3 Software Interfaces**
There are no external software interface requirements.<br> 
 
**3.1.4Communications Interfaces**<br>
There are no external communications interface requirements.<br> 
 
 
**3.2 Functional Requirements**<br>
 
**3.2.1 Mobile Application Use Case**<br>
 
**Use Case :** <br>
 
* Login <br>
* Register <br>
* List Attendance <br>
* Regular Check-in <br>
* Secure Check-in <br>
* Update Application<br> 
 
 
 
**Diagram :**<br>
![](https://i.hizliresim.com/kX5r9A.jpg)
 
 
_Figure 2 Mobile Application Use Case_ <br>
**Brief Description:** <br>
The operations that the student can perform are shown by the mobile application use case.Student and administrator are able to use the following function: students can use Register , Login , Check-in , List Attendance and adminstrator can use Update Mobile Application. <br>
 
**Initial Step by Step Description:** <br>
 
1.Students should open mobile application.<br> 
2.Students should register to the mobile application. <br>
3.Students should login to the mobile application. <br>
3.1 If the password is invalid for the student name, student should re-login. <br>
4. Students can two type of check-in. <br>
4.1 Students can select regular or secure mode.<br> 
4.2 If students select regular mode , students can check-in through notification. <br>
4.3 If students select secure mode , students must sending photo for secure check-in.<br> 
4.4 The students phones bluetooth’s should be open for check-in. <br>
5.Students could  list their attendance. <br>
6.Adminstrator could update mobile application. <br>
6.1 If there is something wrong or the mobile application need update administrator could update mobile application.<br> 
 
**3.2.2 Web Application Use Case**<br>
 
**Use Case :**<br>
 
* Login <br>
* Add Course <br>
* Report Attendence <br>
* Add Teacher <br>
* Update Teacher Status <br>
 
**Diagram :**<br>
 
 
_Figure 3 Web Application Use Case _<br>
**Brief Description:** <br>
The operations that the teacher can perform are shown by the web application use case.Teacher and adminstrator are able to use the following function: teachers can use Login , Add Course , Report Attendance and administrator can use Update Teacher Status , Add Teacher. <br>
 
**Initial Step by Step Description:**<br>
  
1. Teachers should login with ID and password which is given by Adminstrator.<br> 
1.1 If the password is invalid for the teacher name, teacher should re-login. <br>
2. Teacher could add course through the web application.<br> 
3. Teacher could report attendance through the web application. <br>
4.Adminstrator could update teacher status. <br>
4.1 If teacher give a lecture in that semester , adminstrator must change teacher status. <br>
5.Administrator could add teacher on the system. <br>
5.1 If a new teacher want to use the system , administrator must add teacher on the system. <br>
 
 
**3.3 Non Functional Requirements**<br>
 
 
 
 
**3.3.1 Performance Requirements**<br>
 
For the smart attendance system to function properly, the student phone must be within range of the Ibeacon device. Outside the coverage area, Ibeacon signals can not be detected by the mobile application. For this reason the mobile application does not work properly.<br> 
The web application is designed as a desktop version. For this reason, web application users need to open applications on desktop-supported devices. In the worst case, user can not get full performance from application. <br>
 
**For runing mobile application:**<br>
1.Operating System: Support IOS version 11.0 or later <br>
2.Bluetooth: Support Bluetooth version 4.0 or later <br>
**For runing web application:**<br>
1.Operating System: Any operating systems <br>
 
 
**3.3.2 Safety Requirements**<br>
The Ibeacon device emits up to 100 meters of signal. However, the mobile application will accept signals up to a certain value. This value may change according to the size of the classroom. This limitation will prevent students from check-in in as long as they are not in the classroom. Students are required to be within the signal limit for check-in. 
Students are also required to receive a signal for a certain number of days or for a certain period of time during the course so that they can check in. Thus, students will be provided with classes during the course. <br>
 
 
**3.3.3 Adaptability Requirements**<br> 
Since no data is collected and stored by the runtime, there is no adaptability request. <br>
**3.3.4. Scalability Requirements** <br>
Since no data is collected and stored by the runtime, there is no adaptability request. <br>
 
 
**3.3.5. Usability Requirements** <br>
The mobile application will be easily detectable by any user. The user will be able to access the mobile application in a maximum of 3 steps.<br> 
The web application will be easily detectable by any user. The user will be able to reach the purpose in maximum 3 steps on the web application. <br>
**3.3.6 Security Requirements**<br>
Mobile application users will be registered on the system with personal information. This information will be closed to end users. The hashing method will also be used when user passwords are stored. In addition, the Ibeacon device will interact with phones in one direction. This means that the beacon device does not have access to the users' phones. Only the signal is obliged to send.Thus, there will be no problem with the security and sharing of the information of the users who are using mobile application. <br>
 
# **4. REFERENCES**<br>
[1] International Journal of Multimedia and Ubiquitous Engineering Vol.10, No.10 (2015), pp.177-186 
 



# Software Design Document


# Project Smart Attendance Tracking and Monitoring System using BLE Beacon











Berkay Çınar 201211014 - Merve Çınar 201211015 - Muhammed Taşkın 201211049

 
31/12/2016

# Table of Contents

 <br>

**1.	INTRODUCTION<br>**
**1.1	Purpose<br>**
**1.2	Scope<br>**
**1.3	Glossary<br>**
**1.4	Overview of Document<br>**
**1.5	Motivation<br>**
**2.	ARCHITECTURE DESIGN<br>**
**2.1	Smart Attendance System Design Approach<br>**
**2.1.1	Class Diagram<br>**
**2.2	Architecture Design of Smart Attendance System<br>**
**2.2.1	Profile Management<br>**
**2.2.2	Options Menu<br>**
	**2.2.2.1  Mobile Application Options Menu<br>**
	**2.2.2.2  Web Application Options Menu<br>**
**2.3	Activity Diagram<br>**
**3.	USE CASE REALIZATIONS<br>**
**3.1	Brief Description of Figure 4<br>**
**3.1.1	GUI Design**              
**3.1.2	Mobile Application Design**                
**3.1.3	Web Application Design  <br>**
**3.1.4   Administrator Design**               
**4.REFERENCES<br>**
# 1.	 Introduction 
**1.1 Purpose <br>**
This software design document contains details of the smart attendance system project.

The target audience is teachers and students. Smart attendance system allows students to record their knowledge via phone. This project will provide teachers and students with time-saving opportunities in the lessons. The recorded data is more secure than the traditional methods because the external intervention will be closed.

The main purpose of the project is to introduce technological practice and safe new methods instead of traditional attendance methods.
This project is designed with bluetooth low energy technology and iBeacon device is used. This device will enable to communicate with students' phones. For this reason, students must have a device that can communicate with the phone. they can download the mobile application, which is a part of it, and make use of the system. It is enough for the teachers who want to use the system to login to the web application which is a part of the project. When these requirements are met, users will be able to follow their attendance through applications. In addition, the system has 2 special modes. These modes are extra security required and do not require extra security. They are aimed to be used in examinations and lessons in schools when the project is concluded.

this report is written to provide a better understanding of the project. this SDD contains the UML diagram, the activity diagram, and similar diagrams of the project.

 	

**1.2 Scope<br>**

This document will describe the design of the smart attendance system project.
 The project consists of three basic parts. The first part will be used to certify that users are in classrooms via mobile application. The mobile app is designed for use by students only. Through this application, students will be able to record which classroom they are in at what time. The mobile application will be developed using swift language. The mobile app will work on iOS 11 and above.

The second part of the smart attendance system is web application. The web application is designed to allow teachers to have lessons in the system to control students' absenteeism. However, teachers can perform different operations on the web application when necessary. Through this application, teachers can add and remove courses in the system. The web application will be developed with ASP.NET technology.


The third part of the smart attendance system is the iBeacon device. The iBeacon device is a low-energy bluetooth device. This device signals to the mobile application. The signal includes signals defined in the mobile application.

The student who wishes to document the absentee status must be within the coverage area of the iBeacon device. So the signal from the iBeacon device will interact with the mobile application. The phone will be notified after certain conditions have occurred. The student will complete the transaction by approving the notification. The recording of the learner is sent to the web application through the json file. In the web application, the teacher can view this recording. The life cycle of the system is progressing in this way.

**1.3 Glossary<br>**
![ ](https://s14.postimg.org/sc8gp0b1t/image.png)


**1.4 Overview of Document<br>**

The contents of the remaining sections are as listed. Chapter 2 describes the project development part of the architectural design of the system. It also includes the class diagram actors, exceptions, basic arrays, priorities and prerequisites. Also in this section is the activity diagram of the system.
In the final chapter, section 3, there is a block diagram of the system which has been documented according to the usage conditions in the software requirement specifications document. In addition, this diagram is briefly explained.

**1.5 Motivation<br>**

As computer students, we are interested in web and mobile application development areas. As a group, we took web application development lessons and swift language lessons. We received information about iBeacon within the scope of our project. Thus, we have acquired the necessary information to improve the system.
# 2.	Architecture Design

**2.1 Smart Attendance System Design Approach<br>**
 We used the iterative development model to develop the Smart Attendance System project. The iterative development model begins with the completion of the overall design of the system. Each subsystem is then designed. The process cycle of the software life cycle comes in six steps. These steps are planning, requirements, analysis design, implementation, testing, maintenance. Planning, requirements, analysis design and implementation steps are repeated until the project reaches the desired level. Once these steps are completed, the test and maintenance steps can be taken. If any problems are encountered during the software development process, you can go back to the previous steps. This model is more advantageous than the waterfall model due to its ability to return. We also integrated the daily meeting feature applied in the scrum model into our own model. By combining the iterative model with the scrum model, we have created a hybrid product development model.

![](https://i.hizliresim.com/lOQ4JJ.jpg)

**2.1.1 Class Diagram<br>**

 ![ ](https://s14.postimg.org/kxnqacjox/image.png)
Figure 1 Class Diagram of Smart Attendance System

Figure 1 shows the classes of the smart attendance system and the connections between these classes. The actor represents all users who use the class system. The student represents the people who can use the system through the class mobile application. The teacher represents the people who can use the system through the class web application. The Admin class represents people who have authority over both the mobile application and the web application. Web application class represents the mobile application class user interface. Room class represents classrooms registered in the system. Course class represents lessons that are registered in the system or added to the system by the teacher. Section class represents the time information of the courses registered in the system. The iBeacon class represents the signals to go to mobile application. The attendance class represents attendance information on the system.

**2.2 Architecture Design of Smart Attendance System<br>**

**2.2.1 Profile Management<br>**

Summary: This system is used by teachers, student and admin. Users who are students can login, register and exit from the system. Users who are teachers can login and logout from the system. In addition to this, admin can add teacher and update teacher status to the login system.

Actor: Teachers, student, admin.

Precondition: Users must run the mobile application or web application.<br>

Basic Sequence:<br>
⦁	User who are student must register if s/he doesn’t have an account.<br>
⦁	User shall login to the mobile application or web application by entering his/her e-mail and password.<br>
⦁	Admin can add a teacher account from admin menu.<br>
⦁	Admin can update a teacher account which is registered recently by changing teacher status from admin menu.<br>
⦁	User can logout from the mobile application or web application by selecting logout button.<br>
Exception: Database connection can be failed.

Post Conditions: None

Priority: High

**2.2.2 Options Menu<br>**

**2.2.2.1 Mobile Application Options Menu<br>**

Summary: Student can select regular check-in or secure check-in. In addition, student can list attendance.
Actor: Student

Precondition: Student must be logged in mobile application and have selected options button<br>

Basic Sequence:<br>
⦁	Student can regular check-in by selecting check-in button.<br>
⦁	Student can secure check-in by selecting check-in button.<br>
⦁	Student can list your attendance by selecting list attendance button.<br>
⦁	Participant can logout from the mobile application by selecting logout button.<br>

Exception: iBeacon failed to send signal.

Post Conditions: Must be signaled by iBeacon for check-in.

Priority: High

**2.2.2.2 Web Application Options Menu<br>**

Summary: Teacher can add courses and can report attendance.

Actor: Teacher

Precondition: Teacher must be logged in web application and have selected options button.<br>
 
Basic Sequence:<br>
⦁	Teacher can add courses by selecting add courses button.<br>
⦁	Teacher can report attendance by selecting report attendance button.<br>
⦁	Teacher can logout from the web application by selecting logout button.<br>

Exception: Database connection can be failed.

Post Conditions: None.

Priority: Medium




**2.3 Activity Diagram<br>**

![ ](https://s14.postimg.org/hs34kkw29/image.png)
 
Figure 2 Activity Diagram of Mobile Application

![ ](https://s14.postimg.org/e8h6uotbl/image.png)
           

Figure 2 shows activity diagram of mobile applications. Firstly, user who are he or she must register mobile applications and user can login and display menu. User can select options check-in or list attendance. If user select check-in, user has two options for check-in, regular check-in or secure check-in. However, user can check-in through iBeacon. Finally, user can logout. <br>

 
Figure 3 shows activity diagram of web application. Firstly, user who are he or she can login the web application and display menu. User can select options add course or report attendance. Finally, user can logout.


# 3.	Use Case Realizations 

# Smart Attendance System Project
![ ](https://s14.postimg.org/8lktwu0z5/image.png)
 
Figure 4 Project Components of Attendance System


**3.1 Brief Description of Figure 4<br>**

The components of the Smart attendance system are shown in Figure 4. All subsystems designed for the system are included in the block diagram. The system has 4 main components.

**3.1.1	GUI Design<br>**

GUI design is responsible for communication between system and actors. For actors who use mobile app, MainPage is a start page. In addition, these actors can access the operations they can do with the option of operations. For actors using a web application, homepage is a start page. Similarly, these actors can access operations that they can do with the option of operations.



**3.1.2	Mobile Application Design<br>**

Mobile application design includes signal control system and information sending system. This allows the mobile application to run smoothly with subsystems.

**3.1.3	Web Application Design<br>**

Web application design include taking information system. Through this subsystem, the web application communicates with the mobile application.

**3.1.4	Administrator Design<br>**

Administrator Design include the system control module and the system update module. The system control module allows administrators to view errors via the error control module. In addition, the administrator gives the authority to add teachers to the system and update the teacher status through the teacher control module. The second subsystem of the system is the update module. The administrator can update the mobile application and web application via this module.

# 4.	REFERENCES

⦁	‘Getting Started with iBeacon’, developer.apple.com,2014. [Online]. Available: https://developer.apple.com/ibeacon/Getting-Started-with-iBeacon.pdf. [Accessed: 31-October-2017].
⦁	International Journal of Multimedia and Ubiquitous Engineering Vol.10, No.10 (2015), pp.177-186

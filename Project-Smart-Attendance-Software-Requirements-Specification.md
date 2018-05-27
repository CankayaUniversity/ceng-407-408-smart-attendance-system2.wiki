# **Software Requirements Specification** <br>
# **Table Of Content**<br>
**1.INTRODUCTION**<br>
**1.1 Purpose**<br>
**1.2 Product Scope**<br>
**1.3 Glossary**<br>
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
</h2>
<div>
    <p>
            The Smart Attendance System aims to be a system of documenting
            student participation through mobile phone. The smart attendance
            system consist of three basic forms. These are the Ibeacon device,
            the mobile application and the web application.
       
</div>
<h2>
    <a name="_Toc503373526">1.2 </a>
    Product Scope
</h2>
<p>
    Today, although technology is advancing day by day, traditional techniques are being continued in some areas. This often leads to material and moral negative consequences. Nowadays, most of universities students are required to attend classes. However, in order to document this participation, students usually sign every course they attend. In a further method, the number of participants and the number of participants is determined by the instructor who teaches. This situation causes both loss of time and leads to some human errors. Therefore, we developed a smart attendance system on the grounds that a technology should be developed so that students and instructors would not suffer from such situations. The basic building block of this system is almost all of the smartphones available to students. Secondly, the Bluetooth low energy devices will be installed in the classrooms. There are many types of these devices. However, for security reasons, we chose the Ibeacon device, which we found to be successful in terms of price and performance. This device will be placed in the classroom. Students will check in to certify that they are there when they enter the classrooms. It is enough for smart devices to have Bluetooth turned on. Students will be able to certify their personal information through their application in the course of their registration. In addition, the teaching staff will be able to see the number of attendance at the lectures and the information of the participating students whenever they want. The lecturers will be able to add semester courses and view attendance in classes by logging in to the web application through personal information. We believe that the material and spiritual return of these technologies to schools will be positive.
</p>
<h2>
    <a name="_Toc503373527">1.3 </a>
    Glossary
</h2>

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Resim6.png)
<div>
    <p>
        <a name="_Toc503373528"><strong>2. Overall Description</strong></a>
        <strong></strong>
    </p>
</div>
<h2>
    <a name="_Toc503373529">3.</a>
    2.1 Product Perspective
</h2>
<p>
    The Smart attendance system can be thought of as a program that basically detects the location. However, it is now known that many systems utilize location determination. This and similar systems are used in many areas. such as parking system or product location detection system. This idea has been tried to be used in schools. Similar systems have been made with diverse devices, but has not been achieved common use. 
 <strong></strong>
</p>
<h2>
    <a name="_Toc503373530">3.</a>
    2.1.1 Development Methodology
</h2>
<p>
    <br/>
    We used an iterative development model to build our system. Iterative
    development model starts with full system, then changes functionalities of
    each subsystem with each new release. Software life cycle consists of 6
    steps: planning, requirements, analysis design, implementation, test,
    evaluation. Four step planning, requirements, analysis design,
    implementation creates a loop. This loop continues until the software has
    reached the required threshold. If these steps are completed, the test and
    evaluation steps can be taken. If a problem is encountered while continuing
    the steps, it is returned to the requirements step again. However, after
    the software reaches a certain degree, this cycle is exited. This model is
    more advantageous than the waterfall model with the return feature. In
    addition, we created a hybrid model by taking advantage of some features in
    the scrum model during the development process. In Scrum model, daily
    meetings are held. We have created our product development model by
    combining this feature of the Scrum model with the iterative model.
</p>
<h2>
    <a name="_Toc503373531">3.</a>
   2.2 User Characteristic

</h2>
<h2>
    <a name="_Toc503373532">3.</a>
    2.2.1 Students

</h2>
<p>
    2.1.1.1 Student must be a student at Cankaya University.  
    <br/>
    2.1.1.2 Student must take the related courses in the semester.  
    <br/>
    2.1.1.3 Student must know how to use the mobile application.
</p>
<h2>
    <a name="_Toc503373533">3.</a>
    2.2.2 Teachers
</h2>
<p>
    2.2.2.1 Teacher must be a lecturer at Cankaya University.
    <br/>
    2.2.2.2 Teacher must give the related courses in the semester.
    <br/>
    2.2.2.3 Teacher must know how to use the web application. 
</p>
<h2>
    <a name="_Toc503373534">3.</a>
    3.2.2.3 Administrator

</h2>
<p>
    2.2.3.1 Administrator must be employee at Cankaya University. 
    <br/>
   2.2.3.2 Administrator must have knowledge of software life cycle. 
    <br/>
    2.2.3.3 Administrator must have knowledge of IOS. 
</p>
<h2>
    <a name="_Toc503373535">3.</a>
   2.3 Product Functions
</h2>
<p>
    <br/>
   The system is composed of three main components. The first component mobile application is designed for the use of students. The students will login for application. Students will be able to access the attendance list through the mobile application. The second component is web application. Teachers can login to the system and then add the lessons they have opened during the semester and make the necessary arrangements. In the meantime, students and teachers can access the attendance list via web application. The third component, the iBeacon device, will send a signal to the mobile application used by the students to determine the location. When the student receives a signal from the mobile application iBeacon the document will be kept on the web application and will be available to both the students and the teacher. 

</p>

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Resim7.png)
<p>
    <em>Figure 1 Components of System</em>
</p>
<div>
    <p>
        <a name="_Toc503373536">
            <strong>3.Requirement Specification</strong>
        </a>
        <strong></strong>
    </p>
</div>
<h2>
    <a name="_Toc503373537">3.</a>
    3.1 External Interface Requirements
</h2>
<h2>
    <a name="_Toc503373538">3.</a>
    3.1.1 User Interfaces
</h2>
<p>
    The first user interface will be worked on any web browser for web
    application and second user interface which is mobile application will be
    worked on IOS 11.
</p>
<h2>
    <a name="_Toc503373539">3.</a>
    3.1.2 Hardware Interfaces
</h2>
<p>
    The smart attendance system requires iBeacon, Iphone and any computer.
</p>
<h2>
    <a name="_Toc503373540">3.</a>
    3.1.3 Software Interfaces
</h2>
<p>
    There are no external software interface requirements.
</p>
<h2>
    <a name="_Toc503373541">3.</a>
    3.1.4 Software Interfaces
</h2>
<p>
There are no external communications interface requirements.    <a name="_Toc503373542"></a>
</p>
<h2>
    3.2 Functional Requirements
</h2>
<h2>
    <a name="_Toc503373543">3.</a>
    3.2.1 Mobile Application Use Case
</h2>
<p>
    <strong>Use Case :</strong>
</p>
<ul type="disc">
    <li>
        Login
    </li>
    <li>
        Report Attendance
    </li>
    <li>
        Check-in
    </li>
    <li>
        Update Application
    </li>
</ul>
<p>
    <strong>Diagram :</strong>
    <br/>

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Resim8.png)
    <em>Figure 2 Mobile Application Use Case</em>
    <br/>
    <br/>
    <strong>Brief Description:</strong>
    <br/>
    TThe operations that the student can perform are shown by the mobile application use case. Student and administrator are able to use the following function: students can Login , Check-in , Report Attendance and Administrator can use Update Mobile Application. 

<p>
    <strong>Initial Step by Step Description:</strong>
</p>
<p>
    1.Students should open mobile application.
    <br/>
    2.Students should login to the mobile application. 
    <br/>
    2.1 If the password is invalid for the student name, student should re-login. 
    <br/>
    3. Students can do check-in. 
    <br/>
    4.Students could list their attendance.
    <br/>
    5.Adminstrator could update mobile application.
    <br/>
    5.1 If there is something wrong or the mobile application need update
    administrator could update mobile application.
</p>
<h2>
    <a name="_Toc503373544">3.</a>
    3.2.2 Web Application Use Case
</h2>
<p>
    <strong>Use Case :</strong>
</p>
<ul type="disc">
    <li>
        Login
    </li>
    <li>
        Add Course
    </li>
    <li>
        Report Attendances
    </li>
    <li>
        Add Teacher
    </li>
    <li>
        Update Teacher Status
    </li>
</ul>
<p>
    <strong>Diagram :</strong>
</p>
<p>
    <em></em>
</p>

![](https://github.com/CankayaUniversity/ceng-407-408-smart-attendance-system2/blob/master/images/Resim9.png)
<p>
    <em>Figure 3 Web Application Use Case</em>
    <br/>
    <br/>
    <strong>Brief Description:</strong>
    <br/>
    The operations that the teacher can perform are shown by the web
    application use case. Teacher and administrator are able to use the
    following function: teachers can use Login , Add Course , Report Attendance
    and administrator can use Update Teacher Status , Add Teacher. <em></em>
</p>
<p>
    <strong>Initial Step by Step Description:</strong>
</p>
<ol type="1" start="1">
    <li>
        Teachers should login with ID and password which is given by
        administrator.
        <br/>
        1.1 If the password is invalid for the teacher name, teacher should
        re-login.
    </li>
    <li>
        Teacher could add course through the web application.
    </li>
    <li>
        Teacher could report attendance through the web application.
        <br/>
        4.Adminstrator could update teacher status.
        <br/>
        4.1 If teacher give a lecture in that semester , adminstrator must
        change teacher status.
        <br/>
        5.Administrator could add teacher on the system.
        <br/>
        5.1 If a new teacher want to use the system , administrator must add
        teacher on the system.
    </li>
</ol>
<h2>
    <a name="_Toc503373545">3.</a>
    3.3 Non-Functional Requirements
</h2>
<h2>
    <a name="_Toc503373546">3.</a>
    3.3.1 Performance Requirements
</h2>
<p>
    For the smart attendance system to function properly, the student phone
    must be within range of the Ibeacon device. Outside the coverage area,
    Ibeacon signals can not be detected by the mobile application. For this
    reason the mobile application does not work properly.
    <br/>
    The web application is designed as a desktop version. For this reason, web
    application users need to open applications on desktop-supported devices.
    In the worst case, user can not get full performance from application.
</p>
<p>
    <strong>For running mobile application:</strong>
    <br/>
    1.Operating System: Support IOS version 11.0 or later
    <br/>
    2.Bluetooth: Support Bluetooth version 4.0 or later
    <br/>
    <strong>For running web application:</strong>
    <br/>
    1.Operating System: Any operating systems
</p>
<h2>
    <a name="_Toc503373547">3.</a>
    3.3.2 Safety Requirements
</h2>
<p>
    The Ibeacon device emits up to 100 meters of signal. However, the mobile
    application will accept signals up to a certain value. This value may
    change according to the size of the classroom. This limitation will prevent
    students from check-in in as long as they are not in the classroom.
    Students are required to be within the signal limit for check-in. Students
    are also required to receive a signal for a certain number of days or for a
    certain period of time during the course so that they can check in. Thus,
    students will be provided with classes during the course.
</p>
<h2>
    <a name="_Toc503373548">3.</a>
    3.3.3 Adaptability Requirements
</h2>
<p>
    Since no data is collected and stored by the runtime, there is no
    adaptability request
</p>
<h2>
    <a name="_Toc503373549">3.</a>
    3.3.4 Scalability Requirements
</h2>
<p>
    <br/>
    Since no data is collected and stored by the runtime, there is no
    adaptability request.
</p>
<h2>
    <a name="_Toc503373550">3.</a>
    3.3.5 Usability Requirements
</h2>
<p>
    The mobile application will be easily detectable by any user. The user will
    be able to access the mobile application in a maximum of 3 steps.
    <br/>
    The web application will be easily detectable by any user. The user will be
    able to reach the purpose in maximum 3 steps on the web application.
</p>
<h2>
    <a name="_Toc503373551">3.</a>
    3.3.6 Security Requirements
</h2>
<p>
    Mobile application users will be login on the system with personal
    information. This information will be closed to end users. The hashing
    method will also be used when user passwords are stored. In addition, the
    Ibeacon device will interact with phones in one direction. This means that
    the beacon device does not have access to the users' phones. Only the
    signal is obliged to send. Thus, there will be no problem with the security
    and sharing of the information of the users who are using mobile
    application.
</p>
 
# **4. REFERENCES**<br>
[1] International Journal of Multimedia and Ubiquitous Engineering Vol.10, No.10 (2015), pp.177-186 
 
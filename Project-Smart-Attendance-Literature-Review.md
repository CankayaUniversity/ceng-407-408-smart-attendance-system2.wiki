**Literature Review**<br>
**Table Of Content**<br>
1.RELATED TECHNOLOGIES <br>
1.1 Introduction<br>
1.2 BLE Network Devices<br>
1.2.1 ZigBee<br>
1.2.2 What are the usage areas of ZigBee?<br>
1.2.3 ZigBee Why Low Power Consumption?<br>
1.3 What are BLE Beacons?<br>
1.4 Why are BLE Beacons Important ?<br>
1.5 What is Ibeacon? <br>
1.6 Mobile Application Platforms<br>
1.6.1 IOS Application (swift)<br>
1.6.2 Android Application<br>
1.7 Web Services <br>
1.7.1 .NET WCF Technology<br>
1.7.2 PHP <br>
1.8 Database Management Systems <br>
1.8.1 MsSQL<br>
1.8.2 MySQL<br>
2.RELATED STUDIES<br>
2.1 An Automated Attendance Management System<br>
2.1.1 Proposed Model and Working <br>
2.1.2 Result<br>
2.2 SITA Common-Use Beacon Registry<br>
2.2.1 Beacon common use registry<br>
2.3 Patient Tracking System<br>
2.4 RFID Based Automated Attendance and Absence System is a System<br>
2.5 An Analysis of the Accuracy of Bluetooth Low Energy for Indoor Positioning
Applications<br>
2.5.1 Result<br>
3.REFERENCES<br>

**1. RELATED TECHNOLOGIES<br>**
**1.1 Introduction<br>**
The terms smart devices, smart phones, smart cars, smart homes, smart cities - a smart world -
have been supported for many years. The achievement of these objectives has so far been
examined by many different and often disjoint research communities. Five of these prominent
research communities are: Internet of Things (IoT), Mobile Computing (MC), Pervasive
Computing (PC), wireless sensor networks (WSN) and recently Cyber-Physical Systems
(CPS). However, with the increasing development of technology and solutions in each of
these areas, there is an increasing overlap and consolidation of principles and research
questions. Narrow definitions for each of these fields are no longer appropriate. In addition,
IoT, PC, MC, WSN and CPS research are often based on underlying technologies such as
real-time computing, machine learning, security, data protection, signal processing, big data
and others. The intelligent vision of the world therefore includes a large part of computer
science, computer technology and electrical engineering. Larger interactions between these
communities will accelerate progress [1].
**<br>1.2 BLE Network Devices<br>**
Bluetooth Low Energy (BLE) is an emerging wireless technology developed by the
Bluetooth Special Interest Group (SIG) for short-range communication[2]. In contrast with
previous Bluetooth flavors, BLE has been designed as a low-power solution for control and
monitoring applications. BLE is the distinctive feature of the Bluetooth 4.0 specification.
The advent of BLE has occurred while other low-power wireless solutions, such as ZigBee,
6LoWPAN or Z-Wave, have been steadily gaining momentum in application domains that
require multi-hop networking [3, 4]. However, BLE constitutes a single-hop solution
applicable to a different space of use cases in areas such as healthcare, consumer
electronics, smart energy and security.
The widespread use of Bluetooth technology (e.g., in mobile phones, laptops, automobiles,
etc.) may fuel adoption of BLE, since implementation of the latter can leverage similarities
with classic Bluetooth. According to published forecasts [5], BLE is expected to be used in
billions of devices in the near future. In fact, the IETF 6LoWPAN Working Group (WG)
has already recognized the importance of BLE for the Internet of Things. As of the writing
of this article, the 6LoWPAN WG is developing a specification for the transmission of
IPv6 packets over BLE.
**<br>1.2.1 ZigBee<br>**
ZigBee has taken its name from the zig-zag complex movements of bears between flowers.
This zig-zag structure symbolizes inter-node communication in the mesh (complex) network.
Network components represent queen bees, male bees and worker bees. Wireless
communication technologies such as Wi-Fi and Bluetooth have been starting to work on
ZigBee-style networks since 1998 due to some applications being unfavorable. The goal was
to create products that are highly reliable, low cost, energy-saving, and suitable for
networking for imaging and management purposes. The standard IEEE 802.15.4 standard
required by ZigBee technology was completed in May 2003. On December 14, 2004, ZigBee
specifications were certified.
Important features of ZigBee:
<br>·Reliability 
·Support for a large number of nodes<br>
· Quick and easy installation<br>
· Long battery life<br>
· Security<br>
· Lower costs<br>
· Manufacturer / provider independence<br>
**<br>1.2.2 What are the usage areas of ZigBee?<br>**
1.Commercial Building and Home Automation:<br>
HVAC (Heating, Ventilation and Air Conditioning Systems)
Lighting control,
Door - window - shutter - lock controls,
Control of music and cinema systems in home automation,
It is used for in-house entrance-exit controls.
<br>2.Security:<br>
Security Alarm,
Fire-gas-water detector systems,
It is used in input-output controls.
<br>3.Health Sector:<br>
It is used to monitor and control the body functions of patients and athletes.
<br>4.in vehicles:<br>
The control of the mechanisms in the vehicle is used, for example, in the places where the
cables cannot reach, for example the pressure of the tires.
<br>5.Agriculture:<br>
Humidity, water, temperature, fertilizer status, etc. ensuring that the product is monitored and
optimized.
<br>6.Industry:<br>
It is used for production control, energy management, control of industrial devices.
It is also used in online payments, online control systems of portable services and devices.
**<br>1.2.3 ZigBee Why Low Power Consumption?<br>**
<br>• No large data transfers,<br>
• The use of smaller devices in this technology compared to other technologies,
• In the absence of data exchange, routers and devices outside the coordinator must remain in
sleep mode,<br>
• The BPSK and O-QPSK modulation types used do not consume too much power,<br>
• Short duty cycle (low duty cycle): the duration of receiving and broadcasting is very short
and the time interval between these two processes is kept long, so the active working time of
the device is shortened so less power is consumed in ZigBee.
**<br>1.3 What are BLE Beacons?<br>**
BLE beacons are usually no more than small computers with Bluetooth radios that cost under
$ 20. However, more complex devices such as smartphones and tablets can also become BLE
beacons. BLE beacons send out a signal that can be received by a BLE enabled device in a
narrow range. Apps can be designed to trigger events within an instant of a device within the
detectable range of the beacon.
In addition, the device can calculate how close or far away it is from the beacon, which means
that different events can be triggered depending on whether a device is within, for example, 5,
25, or 100 meters of a BLE beacon [6]. A device can simultaneously identify multiple
beacons, and by calculating the relative distance from each of the beacons, the device can gain
an element of location awareness .
**<br>1.4 Why are BLE Beacons Important?<br>**
BLE beacons are important because they address a number of challenges that marketers have
been trying to solve for years:
Secure and approach-based communication - Two devices can safely communicate when they
are in close proximity [6] . This is the business challenge that the NFC technology tries to
solve. BLE beacons can also solve this challenge, but with the additional advantage that the
device does not have to be physically held against a sensor since it can remain in the pocket or
wallet all the time.
Indoor Geo-Location - GPS technology is ideal for outdoor use, but satellite signals are much
less effective in a building. BLE-Beacons offer a cost-effective solution for location services
with the additional advantage that they can be used at low cost and discharge the battery of a
smartphone much less than the GPS technology.
Broad Distribution - The vast majority of smartphones produced over the last two years
support BLE technology, which means that the critical mass of users required for the success
of a new technology is already.
For marketers, it is always important to stick to the latest technology. BLE beacons have the
potential to improve the way smartphones are used by consumers and businesses. The firstmover
advantage is given for the use, and with an almost everywhere available device
support, which is already on the market, is the only challenge, which must be overcome the
data protection debate with the consumer.
Marketers should think about how they can complement and expand a physical space to make
it more comfortable or stress-free rather than assume that the distribution of site-based content
will be successful. This is a whole new dimension of customer experience.
**<br>1.5 What is Ibeacon?<br>**
Apple launches its version
iBeacon is a term used by Apple to describe its own implementation of the BLE beacon
technology in iOS7. The term iBeacon quickly becomes a synonym for the generic term BLE
Beacon (which is good for Apple), but the technology is also supported by Android and
BlackBerry devices, with Windows Phone support likely coming soon. (This article uses the
generic term BLE beacons instead of IBeacon) [6].
**<br>1.6 Mobile Application Platforms<br>**
**<br>1.6.1 IOS Application (swift)<br>**
At Apple's annual World-Wide Developer Conference (WWDC) in June 2014, Apple
announced a new programming language called Swift, which the company had developed
since 2010. This was a great announcement; Objective-C has been the primary language for
many Mac and iOS apps for many years [7] . The excitement surrounding this language was
palpable. Twitter appeared with tweets about Swift, domain names with Swift in the title were
purchased left and right and within 24 hours of the announcement, more than 300,000 copies
of Apple's Swift iBook were downloaded. The people were ready to change.
Objective-to finally replace Objective-C as Apple's language of choice, Swift has to convince
developers to switch to the new language. Apple has promised that Swift will be faster than
Objective-C, as well as provide more modern voice features, be very safe, and easy to learn
and use. In this work, I test these claims by compiling an iOS application entirely in Swift and
comparing two different algorithms. I think that Swift is faster than Objective-C, but the
acceleration projected by Apple does not see. I also conclude that Swift offers many
advantages over Objective-C and is easy for learners to learn and use. However, there are
some weak areas of Swift that involve interactions with Objective-C and the severity of the
compiler, which can make the language difficult. Despite these difficulties, Swift is a
successful project for Apple and should attract new developers for their platform [8].
A new language brings not only syntactic differences, but also idiomatic differences and new
conventions. Swift is not only an object-oriented language, but also introduces features
derived from other languages such as C #, Haskell, Ruby, and so on. Swift has developed so
much in the past year that it is sometimes difficult to recognize similarities. Swift builds upon
familiar concepts of Objective-C, but incorporates a more modern, safer syntax and multiple
paradigms such as object-oriented, functional, imperative, and block-structured, as well as
reintroducing it as a protocol-oriented programming language at WWDC 2015.
**<br>1.6.2 Android Application<br>**
In the advancing world of technology, mobile applications are a fast-growing segment of the
global mobile market. Mobile apps are evolving rapidly to provide users with a complete and
fast user experience [9]. This article discusses the mobile Android platform for mobile
application development, the tiered approach, and the details of Android security information.
Google releases Android, an open source operating system for mobile phones with Linuxbased
platform. It consists of the operating system, the middleware as well as the user
interface and the application software. Certainly, Android will be the most widely used
operating system for mobile phones, but with Android comes a vulnerability that only a few
users consider. In Android Market, where you can download thousands of applications for
Android, anyone can upload their programs without a thorough security check. This makes
Android a prime target for computer criminals. In this article, we discuss a multi-layered
approach to developing Android applications, where we can develop an application that
downloads data from the server. An Android Application Sandbox (AAS) that can run both
static and dynamic analysis on Android programs to automatically detect suspicious
applications is also discussed.
Android is a new next-generation mobile operating system running on the Linux kernel.
Android Mobile Application Development is based on Java language code because it allows
developers to write code in the Java language. These codes can control mobile devices
through Google-enabled Java libraries. It is an important platform for developing mobile
applications using the software stack provided in the Google Android SDK. Android Mobile
OS provides a flexible environment for Android Mobile Application Development, as
developers can not only use Android Java Libraries, but can also use standard Java IDEs.
Mobile Development India software developers have expertise in developing applications
based on Android Java Libraries and other key tools. Android Mobile Application
Development can be used to create innovative and dynamic third-party applications. Mobile
Development India has been working hard on projects ranging from gaming software, event
organizers, media players, image editing programs to go-karting and more .
![](https://i.hizliresim.com/g9D3vR.jpg)
<br>____Fig.1. Four core features of the android platform____<br>

**1.7 Web Services** <br>
**1.7.1 .NET WCF Technology**<br>
Windows Communication Foundation (WCF) is a new Microsoft technology with which the
software can communicate. COM / DCOM, .NET Remoting, ASP.NET Web Service and
replacing all previous technologies like Web Services Enhancements for .NET WCF,
Interchanging data between software assets is always designed to be the best way to get a
single solution [10] . WS- * serialization system for the new generation with a new
specification also provides improved performance network infrastructure support and
development of web service. WCF for IT professionals, businesses and software providers
can use to reduce the operating costs of their solutions without writing a single line of code is
an impressive set of management tools available. Most importantly, WCF provides the
ultimate solution for modeling their executable language, the class library's low-level design
repeated a new model-driven software factory approach with long latent promises to produce
software development. Windows Communication Foundation Unleashed is designed to be
your competent partner for software developers and architects to work with WCF. Book
reader, WCF leads to a conceptual understanding of all possibilities and technology provides
for step-by-step guidelines to apply to practical problems. We are introduced to Windows
Workflow Foundation and the new .NET higher when you are WCF 'y with Windows and to
begin deepening with WCF 'y in you technology you offer over 100 best practices for
programming with WCF elsewhere detailed information about it, as to use the version of the
service is not the exact scope of the optimizer data series to run the order, you will be safe,
reliable operation messaging and guide you through how to understand the available options.
It will surely recognize you based on federation-based claims and show you how to assemble
them. WS Trust and SAML security token service step by step guide to how to integrate every
aspect of the WCF into their architecture. It shows how to add your own behaviors,
communication channels, message encoders, and transport tools. Publish / Solutions Draw
WCF How to Communicate Your Colleagues with the WCF Evangelist at Microsoft, Craig
They show the way in which you communicate McMurtry, Marc Mercuri, Nigel Watling, and
Matt Winkler, in a unique position to write this book can. The product had access to the
construction phase and the development team itself. Companies and foreign software vendors
with their studies, they see how other software, enable them to learn how they are
implemented and the difficulties they face. Preface Introduction Section II Windows
Communication Foundation has 2 Basic Concepts 3 Data Representation 4 Sessions, Reliable
Sessions Queues and Operation Section II Windows Workflow Foundation Introduction to
Windows Workflow Foundation Basic 6 Windows Communication Foundation and Windows
Section III Security 7 Security Basics 8 Windows CardSpace Information Cards and
Identification Metasystem my 9 Data Provisioning Application of Security with Cards 10
Advanced Security Part IV Integration and Interoperability 11 Old Integration 12
Interoperability Section V Windows Communication Foundation Extension 13 Special
Behavior 14 Individual Channels 15 Special Vehicles Section VI Exceptions 16 Publish /
Subscribe-Peer Communication Systems 17 18 Representation State Transfer and XML
Services Chapter VII of the Windows Communication Foundation Application Lifecycle
Index Being.
**<br>1.7.2 PHP <br>**
Have you ever wondered why there are so many programming languages? A part
of such "mainstream" languages as C, C ++, Pascal, and the like, there are others
like Logo, Cobol, Fortran, Simula and many more exotic languages [11] . Most software
Developers do not really think about alternative programming languages when outlining
a project; they have their preferred language (maybe a company-dictated language),
know its advantages and disadvantages and adapt the project to the specific strengths and
weaknesses of the language. But this could be unnecessary extra Workload to compensate for
errors in the chosen language. Know how to use a language but lack the knowledge of their
specific concepts is like a truck driver who wants to take part in a chariot race. Of course, he
knows in general how to drive the car - he could even place well in the finish - but he will
never an outstanding driver until he is familiar with the specifics of his new vehicle.
Similarly, when the OOP programmer is asked to write an application, it into objects, and the
procedural programmer will treat the same task differently. Which approach is better? Every
programmer will say that his method best, but only someone who is familiar with both
concepts - OOP and procedural Programming-will be able to judge. Each language mentioned
above represents another approach in a special way - mostly only problems of a certain kind,
with special requirements. Since these languages focus on a very limited area of application,
their success also limited to these fields. Languages such as C and Pascal have become so
popular because of their broad focus that they omit special features for specific problems, but
are satisfactory. the need for a tool that solves common problems. How does PHP fit into this
schema? Although it's called a language, PHP is not Actually a separate language, but a
mixture of different languages. It mainly uses the syntax that most C programmers know, but
it's still very different; his interpreted. PHP also knows different types of variables, but no
strict type checking. PHP knows classes, but not structured types. There are many examples
like these, but you probably already understood the point: PHP melts many different
conceptual approaches in a completely new, unique approach. To successfully create web
applications with PHP, we recommend that you. First answer the following question: Is PHP
the ideal language for my project? Good Question. But we would be stupid to say no. (Who
would write a book about something they think is bad?) Let's rewrite the question: is there a
better language? as PHP for my project? That's for sure to answer. When you run a web
application Development is PHP the language for you .
<br>**1.8 Database Management Systems**<br>
<br>**1.8.1 MsSQL**<br>
Today's databases require database administrators (DBAs) who are responsible for optimizing
performance. But, as the use of databases becomes ubiquitous, it is important that the
databases be automatic focus on application needs and hardware capabilities instead of
requiring external intervention by DBAs or applications [12]. Thus, self-optimizing databases
would lead to a significant reduction in operating costs. Databases and would promote wider
use in many non-traditional applications. However, do it Self-optimization of database
management systems requires a thorough understanding of DBMS components and
relationships among many of the "adjustment knobs" exposed to the application / user.
Microsoft SQL Server is required to the vision of self-tuning databases. In this short review,
some of the recent progress in the Microsoft SQL Server Self-Tuning Section 2 describes a
physical database design tool that is available with SQL Server 7.0, which automatically
selects indexes that are appropriate for a SQL Server database. Section 3 and Section describe
self-tuning proceeds in the query engine or Microsoft SQL Server 7.0 storage engine.
<br>**1.8.2 MySQL**<br>
MySQL is a very fast, robust relational database management system (RDBMS). With a
database, you can efficiently store, search, sort, and retrieve data. The MySQL server controls
access to your data to ensure that multiple users can work with it, provide quick access to it,
and ensure that only authorized users gain access [13]. Therefore, MySQL is a multithreaded
server with multiple users. It uses Structured Query Language (SQL), the database's default
query language worldwide. MySQL has been publicly available since 1996, but has a history
dating back to 1979. It has been awarded the Linux Journal Readers' Choice Award three
years in a row. MySQL is now available under an open source license, but commercial
licenses are also available if required. Some of MySQL's main competitors are PostgreSQL,
Microsoft SQL Server and Oracle. MySQL has many strengths, including high performance,
low cost, easy configuration and learning, portable and source code is available. A more
detailed discussion of these strengths follows. MySQL is undeniably fast. You can see the
developers' benchmark page at http://web.mysql.com/benchmark.html. Many of these
benchmarks show that MySQL is orders of magnitude faster than the competition. MySQL is
available for free under an open source license or at a low cost under a commercial license, if
required by your application. Most modern databases use SQL. If you have used another
RDBMS, you should have no difficulty adapting to it. MySQL is also easier to set up than
many similar products. MySQL can be used on many different UNIX systems as well as
Microsoft Windows. As with PHP, you can get and modify the source code for MySQL .
<br>**2.RELATED STUDIES**<br>
**2.1 An Automated Attendance Management System**<br>
An automated presence management system using both a stationary RFID reader with four
circular antennas and a portable RFID reader has been implemented in a mobile or electronic
platform. A system comprising an antenna placed at the entrance of the classroom and a
student database is represented by the presence management system in the electronic
platform. When students visit their class, their names are displayed on the screen to ensure
their presence is highlighted in the professor's database. However, a major disadvantage of
this system is that since the distance between the RFID tags and the electronic device reduces
the reading speeds of the RFID tags enormously. Another type of automatic attendance
system has been proposed that uses a fingerprint verification technique. The technique of
extracting an abnormal point on the ridge of the fingerprint or minutiae of the user made the
verification of the fingerprinting process achievable. This check is used to confirm the
authenticity of an authorized user by comparing the captured fingerprint template with the
stored templates in the database. Another system is based on the actual or false value of a
prior verification of the person's authenticity. The authors also reviewed and proposed a
biometric system for the presence automation of employees in an organization that used
fingerprint identification.
In an RFID-based system, identifies and identifies tags and is used to highlight the presence
of students. A computer was used as a medium to perform this task. The RFID reader
recognizes the presence of a label and the system processes this information on the computer
according to the programmed instructions. The manageability, availability and absorption
capacity of the technology have a great influence on the ease with which RFID systems can
be integrated into the current operating sequences. The system provides an effective solution
to the presence problem by organizing the design of software and hardware as well as an
efficient data exchange between the RFID tag and the reader connected to the computer [14].
<br>**2.1.1 Proposed Model and Working**<br>
In the case of RFID-based systems, in the case of scanning the label, the label must be near or
in contact with the RFID reader in order to transmit the information to an established database
which interprets the data stored on this label. This process needs to be monitored who is
scanning the tag to avoid proxies. The scan time is approximately equal to the time taken to
manually count the students in the class.
The development of industrial wireless sensors has led to important requirements for wireless
technologies, such as low energy consumption and a resource-saving simple protocol stack
[15]. Bluetooth Smart is a fairly new radio standard that fully meets these basic requirements.
The proposed Bluetooth smart system offers many advantages, as electronic tags can be
embedded in student IDs (student ID); has low power consumption; the electronic tag can also
be read during the movement, and there is no visual link required for wireless communication
between the tag and the reader. Tags can be read, even if they are submerged or covered with
dirt, are almost indestructible and have invariable permanent serial code, which prevents
manipulations.
A Bluetooth smart chip is programmed and configured to work with the Android application
via Bluetooth. Each student will receive a special day, which can then be recognized by the
application via Bluetooth Low Energy. If he attends the lecture, a serial number (referring to
the SAP number of the respective student) of the tag is assigned to the student database entry.
Therefore, each time a student carries his / her card and attends the lecture, the entries are
entered into the database with the time stamp when the lecturer moves in the class and the
application recognizes the tags. In addition, the application is configured to recognize tags
only within a specific range to avoid the detection of tags that are outside the class .
![](https://i.hizliresim.com/zJ1Pkj.png)
_Fig.2. Flowchart showing the mode of operation of the student attendance management_
_system _<br>
![](https://i.hizliresim.com/7yp0zl.png)
<br>_Fig.3. Depiction of Bluetooth Smart system operation_<br>

<br>**2.1.2 Result**<br>
In this paper, we have discussed an automatic presence recording system that utilizes the
capabilities of Bluetooth Smart technology. The main advantages of a Bluetooth smart-based
system are: low power consumption, high data transfer rate, low chip size and low cost, easy
implementation of Bluetooth smart-based radio sensors
With the development of Bluetooth Smart technology, demanding applications in various
areas such as healthcare, inventory management and sports can use this technology to develop
simpler, more cost-effective and more efficient solutions.
<br>**2.2 SITA Common-Use Beacon Registry**<br>
American Airlines undertakes industry’s biggest deployment of IBeacons at DFW Airport
American Airlines has announced the industry's largest launch of IBeacons and launched a
six-month pilot project at Dallas / Fort Worth International Airport to enable a lasting
implementation. American Airlines is also the first airline to use the new SITA Common-Use
Beacon Registry launched this week. The installation of devices that use Bluetooth Low
Energy (BLE) and geofencing to trigger the display of location-relevant information on
passenger equipment is mainly used to improve the wayfinding in the terminal. IBeacons can
also be used to show aisles to gates, to provide access to the lounge and to inform passengers
in real time about on-board updates. Selected users of the American Airlines app will test an
updated version of the app, which syncs with the IBeacons. This will allow them to
automatically receive information and directions to their gate via their iPhone or iPad when
they are in the terminal. If passengers have not already installed the app, they will
automatically receive a request to download it when they arrive at DFW Airport Terminal D.
Phillip Easter, Director of Mobile Apps and Wearables at American Airlines, said the
iBeacons help passengers orientate themselves, which can sometimes be a confusing terminal.
"65% of our DFW passengers arrive early at the gate" because they are often "nervous" about
being at the right gate. "They get up early, so I can tell them what's going on around them
with iBeacon technology, which will make it easier, less stressful, less stressful and exploring
customers," he continued. "With Beacon technology, I can tell you that you are at the right
goal or goal and how much time you will need to get to the right goal."
<br>**2.2.1 Beacon common use registry**<br>
Easter also explained the relevance of the decision to use SITA's new Common Use Register.
"The use of SITA's registration will allow us to offer the same great user experience to our
passengers who use our app not just in North America but across our global network, and
beacons offer a fantastic opportunity to improve the passenger experience, but need it they are
used consistently at all airports. Jim Peters, Chief Technology Officer of SITA, explains the
experience of working with American Airlines in DFW and San Francisco International
Airport, as well as with Virgin Atlantic at London Heathrow and other airlines in Shanghai.
Hongqiao and Copenhagen Airport stressed the need for a common industry approach. "We
introduced the SITA Common-Use Beacon Registry to provide industry with a single point of
contact for common-use beacons used at every airport in the world," he said. "It allows
airports to control and share metadata - the exact location, including gate, terminal, and so on
- with airlines and other partners, and allow passengers to get accurate and relevant
information."
![](https://i.hizliresim.com/zJ1dvg.jpg)
<br>_Fig.4.Beacon common use registry_<br>
<br>**2.3 Patient Tracking System**<br>
The purpose of the Bluetooth Low Energy project is to ensure that people with
to be able to follow all kinds of negative developments in the computer environment and
to take precautions. In this case, if the health of the patients is adversely affected,
the doctor or the patient is informed by sending an information mail. Pick up on this number
necessary measures are taken early. In this project, Beacon
module will be connected to the Android phone via Bluetooth with a little energy
consumption. We program on the Android device that we use to measure patient tension and
the blood pressure value will be automatically sent to the phone and recorded. Through this
program, the blood pressure value via Wi-Fi can be synchronized to the patient's or doctor's
computer's C / C ++ program will be sent to the Patient Tracking System (HTS). The patient's
blood pressures the computer will be notified and if the doctor is below or above the critical
values will know.
![](https://i.hizliresim.com/zJ1dRg.png)
<br>_Fig.5. Patient Tracking System_ <br>
<br>**2.4 RFID Based Automated Attendance and Absence System is a System**<br>
Attendance and absence management in the conventional manner has used the method of
directly entering student attendance status for each classroom in handwriting with the
inconvenience of creating a separate attendance book for each corresponding class [16]. In the
case of an initial electronic presence and absence system that was introduced to implement
such inconvenience, the teacher had to enter the handwritten details for each classroom in the
attendance and absence management system to indicate the presence or absence status or to
print the attendance book. It was a quarrel that required a double job. Recently, through the
development of auto-recognition technology such as RFID, label, card, etc. and biometric
technology such as fingerprint recognition, face recognition an automated attendance
management system that automatically manages the presence and absence of students using
such technologies are widely explored and developed. RFID Based Automated Attendance
and Absence System is a system that automatically aggregates attendance and absence status
when the RFID tagged student's smart card is recognized by the in-door reader and provides
efficient attendance and absence management. previous attendance book, which was
handwritten. The system, however, is expensive to manufacture and involves problems such
as the ability to lend, steal, dishonest presence of the smart card and the disadvantage that the
presence is not recognized when the smart card is lost or unowned and performs presence
control, the classroom without actually visiting the class. An automated on-and-off fingerprint
based system is a system that combines the presence and absence status by recognizing the
fingerprint of students with the fingerprint reader. This is a trusted method to uniquely
identify the person. Borrowed or stolen, but like the RFID-based system, it has the
disadvantage of being expensive to build. In the student presence and absence management
system, which uses the self-organized type of face recognition to enhance the actual checking
of the actual cardholder in the former smart card based electronic presence and absence
system, automatically becomes a client server System used. manages the presence status of
the corresponding course by recognizing the person's face information using the neural
network of self-organization. The Clicker is a bidirectional wireless reading system consisting
of a student responder the size of a remote control and the receiver, which is connected to the
computer. It is a useful support system that enables effective questions and answers between
teachers and students. as automatic verification of presence and absence. However, the clicker
involves costly problems because the clicker is a separate terminal that must be deployed
equally with the number of students and operational issues due to the method of management
by lending the clicker after the bulk purchase by the college. Such an automated on-and-off
system shortens the time of presence and absence checking due to unmanned operation, and
has the advantage that the presence status itself can be checked over the Internet. However, to
structure the automated system, there is a costly installation cost problem to introduce the
system because it requires separate equipment such as RFID reader, fingerprint reader,
clicker, and so on. In addition, there could be problems, such. if the chip card has been lost or
is not in possession, cards or dishonest presence with stolen cards are denied and there is a
difficult situation to check the presence and absence due to a device failure such as reader
error and damaged cards. The system proposed in this document allows a quick attendance
check, provides various methods in which the presence can be recognized in any situation,
and offers convenience such as attendance bookkeeping. The study also proposed and
implemented a smartphone-based automated switching system that uses BLE beacons that
have the advantage of low cost.
<br>**2.5 An Analysis of the Accuracy of Bluetooth Low Energy for Indoor Positioning Applications**<br>
The introduction of cost-effective, energy-efficient Bluetooth Low Energy (BLE) proximity
detection beacons also provide a new signal for the ability to fine-grained. This paper offers a
comparison of Wi-Fi and BLE fingerprinting with representative hardware in a large interior
with a high precision (3 cm in 3D at 95% confidence) ultrasonic ground truth reference
system [17-18].
Home positioning systems based on Wi-Fi fingerprinting schemes are now well established
due to the ubiquity of Wi-Fi signals and offer a few meters positioning accuracy in a wellsupervised
environment and dense Wi-Fi coverage. However, access points are rarely used
with the ideal density and geometry for positioning, and Wi-Fi is a performance-hungry
protocol. Bluetooth Low Energy (BLE) uses the same 2.4GHz ISM wireless band as Wi-Fi
and fixes many of these shortcomings. It is designed primarily as a short-range, energyefficient
machine to machine communication protocol that features very short messages with
minimal overhead. The standard defines many core capabilities, including simple
approximation. Targeted advertising and simple on me applications already use these
capabilities. However, for most traditional indoor positioning applications, such as asset
tracking, route guidance, unrestricted navigation, and rapid localization, the indoor
positioning system must be available at any location in the area, not just near BLE beacons.
Therefore, the effects of unrestricted indoor positioning when introducing BLE beacons into
an environment must be assessed to determine if BLE can have a significant impact on
solving the larger "indoor GPS" problem.
<br>**2.5.1 Result**<br>
This article is about using Bluetooth Low Energy (BLE) beacons for fingerprint positioning.
We have shown that a significant positional improvement over the existing Wi-Fi
infrastructure is possible, even using a relatively sparse use of beacons when taking into
account the characteristics of BLE signals [19].
<br>1. The low bandwidth of BLE makes it more prone to fast fading and therefore large RSS
fluctuations than Wi-Fi. The use of three ad channels through a BLE beacon, combined with
frequency dependent fading, can cause RSS measurements to vary over a much wider
range than measurement noise with very small signal path length changes. This was
confirmed in simulated and experimental tests.<br>
<br>2. Smoothing BLE-RSS measurements by batch-filtering multiple beacon measurements per
fingerprint is required to address bandwidth and channel change issues. The stack window is
determined by the user speed, and the best performance is provided by collecting a stack of
measurements over one meter of user movement. Assuming a typical step speed, this
results in batch windows of 0.5 to 1 second in length.<br>
<br>3. The positioning accuracy increases with the number of beacons per fingerprint up to a
threshold of about 6-8. In addition, there is no further improvement in the positioning
accuracy. Combining this information with the desired bake power level controls the bake
density required for maximum positioning performance.<br>
<br>4. A rule of thumb has been provided to allow users to estimate their beacon ranges
depending on transmit power and the number of interior walls.<br>
<br>5. There is some evidence that active WLAN scanning and Wi-Fi network access can cause
errors in BLE signal strength measurements. BLE fingerprinting requires careful
consideration of the use of Wi-Fi radio in a smartphone.<br>

<br>**3.REFERENCES**<br>
[1] J.A.Stankovic, “IEEE Internet of Things Journal”,vol.1,pp3-9,Feb.2014<br>
[2] Specification of the Bluetooth System, Covered Core Package, Version: 4.0; The
Bluetooth Special Interest Group: Kirkland, WA, USA, 2010<br>
[3] Gomez, C.; Paradells, J. Wireless home automation networks: A survey of architectures
and technologies. IEEE Commun. Mag. 2010, 48, 92–101. [Google Scholar]<br>
[4] Ludovici, A.; Calveras, A.; Casademont, J. Forwarding techniques for IP fragmented
packets in a real 6LoWPAN network. Sensors 2011, 11, 992–1008. [Google Scholar]<br>
[5] West, A. Smartphone, the key for Bluetooth low energy technology. Available
online: http://www.bluetooth.com/Pages/Smartphones.aspx (accessed on 24 June 2012)<br>
[6] Newman, N. J Direct Data Digit Mark Practice 2014<br>
[7] Wells, Garrett, "The Future of iOS Development: Evaluating the Swift Programming
Language" (2015). CMC Senior Theses. 1179<br>
[8] BJ Miller, ”Introduction” in Sams Teach Yourself Swift™ in 24 Hours,2nd edition, USA,
Pearson Education,2016<br>
[9] Holla, S. & Katti , M. M. (2012). International Journal of Computer Trends and
Technology , 3(3) ,486<br>
[10] C.McMurtry,”WCF,” in Windows Communication Foundation Unleashed, Sams
Indianapolis in 2007<br>
[11] Tobias Ratschiller and Till Gerken, “Development Concepts ,”Web Application
Development with PHP 4.0, Indiana 46290,2000 by New Riders Publishing<br>
[12] S.Chaudhuri, "Microsoft Corporation One Microsoft Way," Redmond, WA, 98052<br>
[13] Luke Welling and Laura Thomson, ”Introduction,” PHP and MySQL Web
Development,2001 by Sams Publishing.<br>
[14] FIDSensNet Lab (2005), A white paper on Automatic Attendance System. Texas A & M
University, Texas, USA.<br>
[15] Chitresh, S and Amit K (2010),”An efficient Automatic Attendance Using Fingerprint
Verification Technique”, International Journal on Computer Science and Engineering
(IJCSE),Vol. 2 No. 2,pp 264-269. 3. Henry. S, S. Arivazhagan and L. Ganesan (2003),
“Fingerprint Verification Using Wavelet Transform”, International Conference on
Computational Intelligence and Multimedia Applications, 2003. 4. Maltoni D, D. Maio, A.
K. Jain, S. Prabhaker (2003), “Handbook of Fingerprint Recognition”, Springer, New York,
Pp 13-20. 5. Arulogun O. T., Olatunbosun, A., Fakolujo O. A., and Olaniyi, O. M (2013),
18
“RFID-Based Students Attendance Management System”, International Journal of Scientific
& Engineering Research Volume 4, Issue 2, February-2013, ISSN 2229-5518.<br>
[16] International Journal of Multimedia and Ubiquitous Engineering Vol.10, No.10 (2015)<br>
[17] Bullock, J. Blake, Chowdhary, Mahesh, Rubin, Dimitri, Leimer, Donald, Turetzky, Greg,
Jarvis, Murray, "Continuous Indoor Positioning Using GNSS, Wi-Fi, and MEMS Dead
Reckoning," Proceedings of the 25th International Technical Meeting of The Satellite
Division of the Institute of Navigation (ION GNSS 2012), Nashville, TN, September 2012,
pp. 2408-2416.<br>
[18] Bahl, P., Padmanabhan, V. and Balachandran, A. (2000). Enhancements to the RADAR
User Location and Tracking System.<br>
[19] Youssef, M., 2004. HORUS: A WLAN-Based indoor location determination system,
Ph.D. Dissertation, University of Maryland, 2004<br>
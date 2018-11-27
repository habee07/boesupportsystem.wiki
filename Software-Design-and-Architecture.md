# **Architectural Overview**
This document provides a comprehensive architectural overview of the WITS Board of Examiners Support system, using different architectural views to depict different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made on the BOE system. 

This document elaborates the Use-Case view, logical view, process view and Deployment view.

The Key requirements and system constraints of the BOE system:
REQ 1. The system should allow user access by means of a log-in interface and prevent unauthorized access, which is ensured by user identification and password control.
REQ 2. The system should allow users to have personalized profiles, which can be edited.
REQ 3. The system should allow admin users to upload the files containing student details, courses and academic history. 
REQ 4. The system should allow the dean to start a live session, and notify the other users about which student he is currently considering.
REQ 5. After a user has logged in,the system should display a list of students, their previous and current courses and year outcomes for each year. This would include data which could not be processed due it not having the correct .csv format and is labelled as "bad data".
REQ 6. The system should allow users to filter through students and highlight courses as they desire.
REQ 7. The system should allow users to filter through "bad data".
REQ 8. The system should display notes if a user requests it, and should allow users to add and update private and public notes for students.
REQ 9. The system should display at most 50 students per page, and allow users to page through.
REQ 10. The system should allow users should be able to sync their interface with the Dean's when a live session is currently running.
REQ 11. The system should allow users to log out of their profiles.
REQ 12. All functionality must be available from local campus PCs.
	
Our system follows the _**three-tier architectural style**_: presentation tier, business tier, and data tier.

•	Presentation Tier: used to format and present the information to the user. This is the UI.

•	Business Tier: used to implement the logic that will drive the system and the reason why the system exists.

•	Data Tier: in charge of storing the data (databases). 


**General Basic Vaadin Layered Architechture**
![](https://imgur.com/98NEXdw.png)

### **Use – Case View**

The BOE Support System Use-Cases are:

•	Create a profile

•	Login

•	View Student grades

•	Add Notes for students

•	Filter Students

•	Highlight courses

The use-cases are initiated by the lecturers.

![](https://imgur.com/e6ulU47.png)



### **Logical View**
VIEWER: End User
Has to do with the functional requirements what the system provides in terms of service.

The logical view of the BOE Support System is comprised of the User Interface. The User interface contains class objects for each of the students stored in the database. It also contains class objects for each user.

**Class Diagram**
![](https://imgur.com/FJRT5K5.png)
![](https://imgur.com/0L5W6K1.png)





### **Process View**
VIEWER: Integrators
Non Functional Requirements: Scalability, performance, concurrency.
 
User Registration: This process allows Users to create a profile, which gets stored in the database, allowing multiple users to access the system.

System Access: This process gives users a view of students registered in the faculty, their courses, grades and outcomes.

•	Analysis Mechanisms: The process allows for users to:
-	Filter students by Course code, Course title, Course Outcome, Final Grades and Supplementary Grades.
-	Highlight Students per course code.
-	Hard Filter students by courses.

•	User Notes: The process allows for a user to add student specific notes to the system to aid making outcome decisions.
![](https://imgur.com/AnjTyA1.png)

**UML Activity Diagrams**
![](https://imgur.com/KmeBlbm.png)
![](https://imgur.com/FFQUbkv.png)
![](https://imgur.com/clwx5IU.png)
![](https://imgur.com/P1N5Dx5.png)
![](https://imgur.com/ELV9r4j.png)
![](https://imgur.com/nhJnRkN.png)
![](https://imgur.com/zfnTISV.png)

### **Implementation/Development View**
VIEWERS: Programmers, Software Managers
Hierarchy of components, software modules organisation, software management.
System from programmers perspective.

**UML Component Diagram**
Describes system components
![](https://imgur.com/3zjASre.png)



### **Deployment/Physical View**
VIEWERS: System Engineers
Non-functional requirements regarding underlying hardware Topology and communication
System from an engineers point of view, software components and physical connection between them.

**Desktop PC:**
Lecturers use local PC’s which are connected to the WITS LAN to create profiles on the system.


**WITS Server:**
All registered lecturers have access to the server through the WITS LAN.

**Database:**
The database is used to store all our student and user information.


**Vaadin Sessions**
![](https://imgur.com/AddGp5Q.png)
**UML Deployment Diagram**
![](https://imgur.com/I5OMpsC.png)



### **Layered View**
![](https://imgur.com/cZVLnCu.png)

### **Class View**
![](https://imgur.com/Qublo7o.png)

### **Work Assignment View**
Habeebullah and Naeem worked on front UI for the general UI of the system.

Lailaa and Ebrahim worked mainly on the database side ensuring all the tables and sql are working fine.

Naeem and Craig has worked on the system and server set up as well as pdf reading.

Lailaa and Ebrahim worked filtering and general notes
Habeebullah and Naeem worked on the users and student data display as well as user specific notes.

Naeem, Lailaa, Ebrahim has worked on test Integration.

Habeebullah worked on the basic models of the system.

Naeem , Habeebullah has worked on the backend connection of the front end with the database/server.




# **Architectural Overview**
This document provides a comprehensive architectural overview of the WITS Board of Examiners Support system, using different architectural views to depict different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made on the BOE system. 

This document elaborates the Use-Case view, logical view, process view and Deployment view.

The functional requirements and system constraints of the BOE system: <br/>
<br/>
REQ 1. The system should allow user access by means of a log-in interface and prevent unauthorized access, which is ensured by user identification and password control. <br/>
REQ 2. The system should allow users to have personalized profiles, which can be edited. <br/>
REQ 3. The system should allow admin users to upload the files containing student details, courses and academic history. <br/>
REQ 4. The system should allow the dean to start a live session, and notify the other users about which student he is currently considering. <br/>
REQ 5. After a user has logged in,the system should display a list of students, their previous and current courses and year outcomes for each year. This would include data which could not be processed due it not having the correct .csv format and is labelled as "bad data". <br/>
REQ 6. The system should allow users to filter through students and highlight courses as they desire. <br/>
REQ 7. The system should allow users to filter through "bad data". <br/>
REQ 8. The system should display notes if a user requests it, and should allow users to add and update private and public notes for students. <br/>
REQ 9. The system should display at most 50 students per page, and allow users to page through. <br/>
REQ 10. The system should allow users should be able to sync their interface with the Dean's when a live session is currently running. <br/>
REQ 11. The system should allow users to log out of their profiles. <br/>
REQ 12. All functionality must be available from local campus PCs. <br/>
<br/>
NON FUNCTIONAL REQUIREMENTS:<br/>
<br/>
REQ 13 : FUNCTIONALITY: The system should be able to perform all the necessary/important functions of a support system for the Board of Examiners without them needing to use other means or other systems to accomplish the tasks of this system. <br/>
REQ 14 : USABILITY: The system should be very user-friendly allowing seemless flow in the running/using of the system. The UI needs to be evenly spaced out, not congested. The user should be able to find everything he needs to use. <br/>
REQ 15 : RELIABILITY: The system needs to show accurate, correct data at all times and also keep confidentiality of the students information. <br/>
REQ 16 : PERFORMANCE: The system should handle/process requests relatively fast such that it provides no inconvenience to the user. The system needs to load the pages within a mere few seconds and be able to retrieve and update the data with relate ease. <br/>
REQ 17 : SCALABILITY: The system should be scalable to allow multiple users to be able to use the system at the same time. The system should also be able to handle large volumes of student data without providing a significant time delay. <br/>
REQ 18 : AGILITY: The system should be agile enough to incoperate different data from different faculties as well as handle incomplete or minimal student data. <br/>
REQ 19 : DEPLOYMENT: The system should be easy to deploy to the wits server but does not require to be high up time as it will only be used after the examination period at the end of the year. <br/>
REQ 20 : TESTABILITY: The system should be easily testable and complete all the relevant testing to ensure it is running appropriately without any major issues or problems as it is dealing with confidential important student data that can affect the outcome of a student. <br/>
REQ 21 : DEVELOPMENT: The sytem should be able to be developed easily to allow updating or improving of the system and adding of new features. <br/>
REQ 22 : SECURITY: The system needs to be safe from any outside intrusion or data hacking to keep the student's data/information safe and secure for only registered/approved users and the system needs to be on the Wits Internal network for reinforced security. <br/>
REQ 23 : MAINTAINABILITY: The System needs to be easy to maintain without needing to make too many complicated changes and easy to improve on. <br/>
<br/>
<br/>
Use Cases:
<br/>
<br/>
UC 1 : As a user , I want to be able to view all the lists of students and their corresponding courses, marks, outcomes, etc. because it is a more efficient way than looking through one huge pdf offline.<br/>
UC 2 : As a user I should be able to add notes for each student so that I can make notes for students to remember what to say in the meeting. <br/>
UC 3 : As a user, I would like to have a soft and hard filter by colours:
I can filter by courses, outcomes, etc 
highlighting or filtering so that I can look for specific students easily and efficiently, without needing to look through every single student  manually. <br/>
UC 4 : A user should be able to filter students by specific criteria such as course name, code, outcome and mark and supp mark ranges. The user must be able to only view students that meet the filter criteria and those students that don't, mustn't be visible. This helps the user be able to see and deal with only the students that they want to look for without the hassle of going through all the students. <br/>
UC 5 : As a user i want to be able to soft filter (highlight) certain students or search for specific criteria so I don't have to manually look through every student. <br/>
UC 6 : As a user, i should be able to create a new account to be added to the BOE system. This should allow me to login to my own session with my profile available to edit any information of mine. Users need their own logins to able to have their notes saved and retrieve previous notes update them etc. So the user can log into his account from anywhere in wits and view data to prepare for the meeting as well as being able to actually log in when the meeting takes place. <br/>
UC 7 : As a user, I should be able to add notes per student. This should be one big area for each student to add 1 big note per student instead of multiple notes per student. This must be such because I would like the ability to add multiple points on one student so that I can note what to say in the meeting or just draft down quick points for further reference.
<br/>
UC 8 : As a user I should be able to apply multiple filters so that i can compare and have different criteria for specific students . <br/>
UC 9 : As a user i should be able to add private and public notes as well as view public notes by all other users per student. <br/>
UC 10 : As a user, I should be able to apply multiple highlighting criteria so that i can view students with similarities and see differences. <br/>
UC 11. As an admin user i would like to be able to upload a csv file with student academic records to the database for all users to view on the dashboard.  <br/>
UC 12. As a user, I should be able to view students in batches of pages instead of one full list of students for convenient viewing. <br/>
UC 13. As a user i should be able to hard and soft filter simultaneously to view students relevant to my courses. <br/>
UC 14. As a user, I would like to view the previous course history of each student and whether they have past course history, so that I may make decisions based on the students entire academic career. <br/>
UC 15. As a user when i log in or change pages the data should load in swiftly to better the user experience. <br/>
UC 16. As a special user/Dean, I should be able to start a live session and notify all other users in the session what student and page i am currently on so that when we hosting the board of Examiners meetings everyone knows which student we are discussing. <br/>
UC 17. As a user, I should be able to have in my view at all times the menu layout, paging and session buttons so that I don't have to scroll all the way up to be able to access the buttons. <br/>
UC 18. As a normal user, I should be notified when the Dean has started a live session, able to see which student and page hes on and be able to sync with him on the same student layout so that I am able to keep up with whichever current student the Dean is busy discussing. <br/>
UC 19. As a user, I would like to see data which could not be processed due to incorrect format and I want to filter that data, so that no course data gets excluded when making decisions. <br/>
<br/>
<br/>
![](https://imgur.com/onK1Zzm.png)

<br/>
<br/>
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




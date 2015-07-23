                   **1.	Project Overview / Goals, objectives / Scope / Use cases.**
                               **(Khomyakov Artyom and Zaerko Denis)**
        This web-application describes cooperation between clients and service station (employees). Client may select service station on aggregation page .Every service station have unique logotype and name. Client may register in system and get personal page. Client may conclude order without registration. Personal page contains full information about client orders in all service station and departments. Client may cancel order or change service station in any time. Client can do comments and exhibit mark for service station. 
If service station successfully perform order, service station get income. Part of income spend on employee wage and spend on stead rent Director may generate financial report.
Employees of service station (mechanic) work on client orders. If mechanic need in same detail he will search detail among the available. If detail not exist, mechanic will expect detail appearance and not end order.
Service station offer next services: repair detail, replacement obsolete equipment and replacement detail. Replacement engine oil, replacement coolant, paint car and details, window tinting, replacement fuel and air filters.
All services have cost. Service cost consist of sum of costs on detail and employee work. This sum cost indicate on document “order comment” and in “order cost”.

                   ** 2.	Domain Model / Entities / General Constraints, Restrictions.**
                                     **(Author Zaerko Denis).**
   Project describes work of set service stations. Service station work base on cooperation between entities. Project include next entities:
    -Service station.
    -Department.
    -Department order.
    -Stead.
    -Detail.
    -Employee.
    -Client.
    -Client security feature. 
    -Service station comment and mark.
   A persistence entity is java class whose state persisted to a table in relation database (MySQL). Instances of such an entity correspond to individual rows in the table. Entities associated with next relations: many-to-one, one-to-one.
Application (Project) use Hibernate one of JPA (Java Persistence API) realization (more see about hibernate http://hibernate.org ) which provides  object-relational mapping (ORM) date from data base to java class as POJO object (see more about https://en.wikipedia.org/wiki/Plain_Old_Java_Object).
More about each entities in project. 
    **Service station** (package com. expositds. servicestationmanagementsystem. model. ServiceStation) entity contain base characteristics (fields) and behavior of service station (methods).Service station have same departments (which have same orders), clients (who do order in departments and write comments, exhibits mark). Also service station have same employee (mechanics and directors).
Service station use relations one-to-many with service station comment and mark entity and one-to-many with department entity. 
Service station may generate reports about income and expenses. Report compiled on same date and include financial characteristics of each department or all service station.
Every service station have same comments, which may see other clients, mechanics, director. Service station have unequal name and logotype for differ from other service stations.
Basic characteristics (model variable):
    -serviceStationName
    -serviceStationLogotype
    -departments
    -serviceStationCommentsMarks
   ** Department** (package com. expositds. servicestationmanagementsystem. model. Department) entity contain base characteristics and behavior of department. Department have same client orders, and use same stead (which have square, cost for day rent). Department is part of service station and performs the same work as other in service station. Department have set of order which perform employee. 
Department have relations one-to-many with his orders, many-to-one with stead, many-to-one with service station. Employees work under the control of the department. Employee may work in couple of departments and even in other service station at the same time.
Basic characteristics (model variable):
   -departmentName
   -stead
   -departmentOrders
   ** Department order** (package com. expositds. servicestationmanagementsystem. model.DepartmentOrder) entity describe base characteristics and behavior of order in department. Department get order from clients. Client described in special document (order description) same requirements to work. Employee (mechanic) designate start and end data of work also invoice (order cost).If mechanic need to replacement details he invoice (and correct) and write report about this (order description).If work not finished (status order) after end data, client may cancel order and conclude in other service station (department) or do nothing.
Client may have many orders in department. Every client order may have many details which need to repair or replacement. Each order execute only one employee.
Department order have relations one-to-many with entity details, many-to-one with client, many-to-one with employee, many-to-one department.
Basic characteristics (model variable):
    -orderDescription
    -orderCost
    -startOrder
    -endOrder
    -orderStatus
    -client
    -department
    -employee
    -details
    **Stead **(package com. expositds. servicestationmanagementsystem. model. Stead) entity describe base characteristics and behavior of stead. Every department locate (part of service station) on the stead. Stead (area) belong same owner. Owner get income from the lease and department get expenses at the same time. One stead may have many departments. One unit (stead area) of rented space have cost on (area cost) in day. 
Stead have relations one-to-many with department.
Basic characteristics (model variable):
   -steadArea
   -steadCost
   -departments
    **Detail **(package com. expositds. servicestationmanagementsystem. model.Detail) entity describe base characteristics and behavior of detail. Most of order (department order) include replacement details. Order may include replacement many details. Every detail have status (detail status).This status indicates the presence or absence of detail (exist or not exist). Detail also have other attributes: name, manufacturer, cost (which include in order cost if detail use in order), warranty (day).
Detail have relations many-to-one with department order.
Basic characteristics (model variable):
    -detailName
    -detailManufacturer
    -detalStatus
    -detalCost
    -detailWarrantyDay
    -departmentOrder
   ** Employee **(package com. expositds. servicestationmanagementsystem. model. Employee) entity describe base characteristics and behavior of employee. Employee execute orders (mechanic) or govern service station (director). Role (function) in service station indicated as position. Employee have unique login and password. Employee get same salary (wage) per working day. Employee (mechanic) may work in couple of departments and even in other service station at the same time.
Mechanic have right to change start and end data order, correct cost and purchase new detail. Mechanic change order status which signal of the end of work. Also mechanic may watch client comments and marks. Director have right to generate report about financial result and create (or delete) new department.
Employee have relations one-to-many with department order.
Basic characteristics (model variable):
   -employeeFirstName
   -employeeLastName
   -employeeMiddleName
   -employeeFunction
   -employeeTelephone
   -employeeBirthday
   -employeeEmail
   -wages
   -employeeLogin
   -employeePassword
   -departmentOrders
    **Client **(package com. expositds. servicestationmanagementsystem. model. Client) entity describe base characteristics and behavior of client. Client make order in service station (one of deportments). Not authorized client may do order also, but must indicate their contact information telephone and email. Client may control order execution. If order not finish, client will cancel order (delete order) or conclude with other service station (renew). All client (authorized or not in system) may do comments and exhibit same mark service station. If client log in system, he will have unique login and password. Entity client security feature responsible for security login and password. Client may have only one login and password.
Client have relations: one-to-many with department order, one-to-many with entity service station comment and mark, one-to-one with client security feature.
Basic characteristics (model variable):
   -clientFirstName
   -clientLastName
   -clientMiddleName
   -clientBirthday
   -clientTelephone
   -clieneEmail
   -clientSecurityFeature
   -serviceStationCommentsMarks
    **Client security feature** (package com. expositds. servicestationmanagementsystem. model. ClientSecuriteFeature) describe additional security characteristics of the client. Security feature is part of client entity. Not all clients have security feature (login, password). Security feature have only registered client. This client may authorized in system and do order in department by themselves.
Client security feature have relation one-to-one with client.
Basic characteristics (model variable):
   -clientLogin
   -clientPassword
   -client
    **Service station comment and mark **(package com. expositds. servicestationmanagementsystem. model. ServiceStationCommentMark) entity describe base characteristics and behavior of comment (and mark). All client, which have order (one or more) in service station (one of departments) may do comments and exhibit same mark of service station. Client may change comment view status. If client want to show comment only director, client will change view status on “director”. If client want to show comment director and mechanic, client change view status on “mechanic”. Else client want show comment director, mechanic and all other clients, client change status on “all”.Service station rating (mark) varies between 1-10. 
Service station comment and mark have next relations: many-to-one with client, many-to-one with service station.
Basic characteristics (model variable):
   -comment
   -viewStatus
   -mark
   -serviceStation
   -client

                                    ** 3. Data Design / Schemas **
                                      **(Author Zaerko Denis).**
    In project use MySQL data base (see more on https://www.mysql.com). For work with data base use driver mysql-connector-java 5.1.36. This driver jdbc (Java DataBase Connectivity) need to connect to data base. Jdbc driver refers to odbc driver.
                                 ER diagram (entity-relationship model).
For design entity relationship use MySQL Workbranch 6.0. (see more on https://www.mysql.com/products/workbench). 
ER diagram for project ServiceStationManagementSystem shown separately in ServiceStationManagementSystemDB file.(Link on google.drive)

                                  ** 4. Security Concepts / Roles**
                                       **(Khomyakov Artyom).**
      Conventionally, the project can be divided into 3 parts: the role of mechanics, the role of client and the role of director. To manage roles will be used Spring Security. http://projects.spring.io/spring-security/
We describe in detail the role of each.
**The client (customer)** - go to the website, the customer sees on the home page a list of all stations, registered in the system, and brief information about them (name, town and the average rating of the work). He can go to a separate page Service Station. This page displays basic information about the work of the Service Station (name, address, phone number, the average assessment of the work). Also, there are displayed all the reviews and evaluation of Service Station. If the client has previously used the services of the service, he can view the status of your order (the status and value of the work) by entering an email into the input field and pressing the "check". Also, on this page the customer can send the application by clicking on the link "Make a request". On the page that appears in special fields should leave your phone number, e-mail, describe the task and click "Send". This request will go mechanics. Also, the customer has the opportunity to register in the system. Go to the registration page can be any page by clicking on the "Sign up". On the registration page the customer must fill in the following fields: name, email, login, password, repeat password, phone number. Once registered in the system, you can go to your personal account (profile). In this account the customer can view the status of their orders. There are 3 status: in a progress, done, overdue.
      ●	In the progress - the date of completion of the work is displayed and the name of the mechanic who is working on the application.
      ●	Done - displayed Date of completion, cost of works, the name of a mechanic perform the work, a link to the page "Add comment".
      ●	Overdue - the date is displayed when the job had to be finished, the name of the mechanic who did not have time to do the job in terms of the link to the page "Renew", "Add comment" button and "Delete" - to delete an application (the mechanic will not have access to this application).
"Add comment" - clicking on this link, the customer goes to a page where you can leave your comment on the service, filling out the form, and make an mark using the selector. It is also necessary, with the switch to set the visibility of the comments: visible to all (visible to users on the site, the mechanics and the director), visible mechanics (see the mechanics and the director), visible only to the Director (a review can only see the director). Director of the review is seen by default, regardless of the choice of the degree of visibility.
To send feedback, you need to press "Send".
    "Renew" - clicking on this link, the client goes to a page where you can renew the expired order. It is proposed to select any of the Service Station registered and any mechanic assigned to the selected Service Station. When you click on "Renew", the application is sent to the selected mechanics, and the client is sent back to his private office. To send a request mechanics, registered client need only provide a description of the application on the page "Make a request" and send a request. Exit account by clicking the button "logout". (more about client - 6.1)
     **Mechanic (performer).** To log into the control system must log in by entering your username and password in the appropriate fields on the home page. In the profile of the mechanics displayed lists all the orders not done, in the progress, done. The set of orders with the same status - a separate table, where the line - it is a separate order.
    Status: not done. This is a table in which the mechanic sees a list of all non-executed orders: a description of the problem, the client`s name, date field the work is completed and click "Save". If the customer is not registered, instead of the name, it will display his email. When the mechanic enters the anticipated date of completion of works and clicks on the button "Save", the application moves to the table with the status "in progress". This table displays a list of all the works that are in the progress: a description of the problem, the customer's name, the date of completion of works, the date of the entry form of the final works, entry form describing the work performed, the field of the input cost of the work, a list of all used details, the link "Order" , button "Finish". Following the link "Order", the mechanic goes to a page where you can order the necessary details by selecting them from the drop down list and press the "Take". The cost of this detail is automatically added to the cost of the work. To complete the task you need to fill out all fields and click "Finish". If the mechanic does not have time to execute the order before the deadline, the application gets the table with overdue orders. If the client does not remove the expired order and renew it on another service, the mechanic has the opportunity to finish late application. Table of applications with the status "done" the mechanics displayed: a description of the problem, the client's name, description of work performed, the date of completion of works and their cost. In the tab "comments" mechanic can view comments left by him and mark, as well as the sender's name. Button "logout" is used to exit from his profile. (more about client - 6.2)
   ** Director (Accounting)** - The role of the director is as follows: gathering information on the work stations and its departments and generation of financial reports. Going into his profile Director tabs displayed: "Income / Costs", "Comments" link and "Report". In the tab "Income / Costs" in the table provided data on income, and the date of receipt of funds (for mechanical work), the expenditure (expenditure on staff salaries and rent of premises) and the date of withdrawal from the account. From the drop-down lists the director can choose: for what period you want to display information about the work of service stations need information (or all the departments at once). In the tab "Comments" Director displays a list of all the comments and marks left by clients. Following the link "Report", the director gets to the page generating financial reports. From the drop-down list to choose the Service Station(or all departments at once), and the period for which you want to generate a report. When you click on "Download PDF" will be downloaded PDF-file, which contains the financial report. (more about client - 6.3)

                           ** 5. System Architecture / Design Concepts**
            **5.1 Modules / Subsystems (Functionality, Decomposition, General Structure).**
                                     **(Author Zaerko Denis).**
      Web application “Service Station Management System” have mvc architecture (Model-View-Controller). MVC pattern need for simple modification and extension application every component without essential changes in the others. Application may divided into next layers and parts:
    ** Model (Domain).** The model provides knowledge: data and methods of work with these data, responding to requests by changing its state. A domain model implemented as an object model within a layer that uses a lower-level layer for persistence and "publishes" an API to a higher-level layer to gain access to the data an behavior of the model.
Model for Service Station Management System is representing in follow classes: ClientSecurityFeature, Clien, Employee, Stead, Detal, DepartmentOrder, Department, ServiceStationCommentMark. ServiceStation.
    **Data access layer (DAL).** This layer offer abstract interface for work with any type data base. This pattern give a chance work with DAO (data-access-object) without matter what kind of storage engine is used and without need for a special way to match this storage engine. All classes which contain word “DAO” provide to work DAL for Service Station Management System application.
It is the following classes: ClientSecurityFeatureDAOImpi, ClientDAOImpi, EmployeeDAOImpi, SteadDAOImpi, DetalDAOImpi, DepartmentOrderDAOImpi, DepartmentDAOImpi, ServiceStationCommentMarkDAOImpi. ServiceStationDAOImpi.
And appropriate interfaces: ClientSecurityFeatureDAO, ClientDAO, EmployeeDAO, SteadDAO, DetalDAO, DepartmentOrderDAO, DepartmentDAO, ServiceStationCommentMarkDAO. ServiceStationDAO.
     **Service layer. **This layer defines the boundary of the application and a set of permitted operations. It encapsulates the business logic of the application and controls the answers in the implementation of operations.
    All classes which contain word “Service: provide to work service layer for Service Station Management System application.
    It is the following classes: ClientSecurityFeatureServiceImpi, ClientServiceImpi, EmployeeServiceImpi, SteadServiceImpi, DetalServiceImpi, DepartmentOrderServiceImpi, DepartmentServiceImpi, ServiceStationCommentMarkServiceImpi. ServiceStationServiceImpi.
And appropriate interfaces: ClientSecurityFeatureService, ClientService, EmployeeService, SteadService, DetalService, DepartmentOrderService, DepartmentService, ServiceStationCommentMarkService. ServiceStationService.
   ** Controller.** It provides communication between the user and the system: controls user input and uses models and views to implement the necessary response.
In Service Station Management System, define three roles Client, Mechanic, Director. For each role, define separate controller. There are ClientController, MechanicController, DirectorController.
    **View (Presentation).** Responsible for display information (visualization).In Service Station Management System application represented as set of JSP pages (see more http://www.oracle.com/technetwork/java/javaee/jsp/index.html ). JSP is a platform independent, portable and easily expandable technology for developing web applications.

                                          **UML Schema.**
       UML schema for application Service Station Management System constructed using ArgoUML (download and see more http://argouml.tigris.org). See ServiceStationManagementSystemUMLDiagram(see on google.drive)

                                           ** Technologies.**
     For successful communication and work with layers application use Spring Framework (see more https://spring.io). This framework use in all part of application. In application use springframework.orm, springframework.stereotype, springframework.dao and other part spring framework. For work with user roles use spring security framework.
     Application use IoC container for configuration of application components and life cycle management Java-objects (DI pattern). Application configuration described in the file spring-hiberante-config.xml
For effective organization and work with ORM application Service Station Management System use Hibernate framework (http://hibernate.org).
       For work with logging application use Log4j (http://logging.apache.org/log4j/2.x). In application Service Station Management System exist, but not use JUL (http://docs.oracle.com/javase/7/docs/api/java/util/logging/package-summary.html) as a part of JDK.
       For test Service Station Management System use, JUnit tests (see more http://junit.org). All classes, which have word “Test”, contain special methods for testing DAO and Service layer in application (classes).

                           **5.2 Run-Time Environment / Software Contex**
                                    **(Author Zaerko Denis).**
Spring framework version: 		4.0.3
Hibernate framework version 		4.3.5
AspectJ version 			1.7.4
MySQL connector java			5.1.36
MySQL					5.0
Java JDK				1.7
Log4J					4.9
Checkstyle 				2.15
Maven					2.9

***

                          ** 6.Human Interface Design Overview / Screens**
                                  **(Author Khomyakov Artyom)**
The user interface was developed in the program Balsamiq Mockups 3.
Download link : https://balsamiq.com/download/
     1.	Сlient Interface - https://drive.google.com/file/d/0B8X-ux0vhiwMQXc1Tm1VTHkzdVE/view
	(ClientManagementSystem.pdf)
     2.	Mechanic Interface - https://drive.google.com/file/d/0B8X-ux0vhiwMRFR3a3BvUHJlUFE/view
	(MechanicManagementSystem.pdf)
     3.	Director Interface - https://drive.google.com/file/d/0B8X-ux0vhiwMNEtST2ZPd25MUnc/view
	(DirectorManagementSystem.pdf)
Routing
To create a routing resources used site draw.io
     1.	Client routing - https://drive.google.com/file/d/0B8X-ux0vhiwMeU9yTmRIb0htTm8/view
	(ClientManagementSystem.png)
     2.	Mechanic routing - https://drive.google.com/file/d/0B8X-ux0vhiwMcjFwakxUQU1tcE0/view
	(MechanicManagementSystem.png)
     3.	Director routing - https://drive.google.com/file/d/0B8X-ux0vhiwMNDhfWUp4V28xajg/view
	(DirectorManagementSystem.png)
     4.	General scheme - https://drive.google.com/file/d/0B8X-ux0vhiwMNHdSZ0hNbHlrY1E/view
	(Scheme.png)
***

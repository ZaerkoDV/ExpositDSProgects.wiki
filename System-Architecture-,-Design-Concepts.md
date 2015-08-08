### Modules / Subsystems ,Functionality, Decomposition, General Structure

Web application “Service Station Management System” have mvc architecture (Model-View-Controller). MVC pattern need for simple modification and extension application every component without essential changes in the others. Application may divided into next layers and parts:

Model (Domain). The model provides knowledge: data and methods of work with these data, responding to requests by changing its state. A domain model implemented as an object model within a layer that uses a lower-level layer for persistence and "publishes" an API to a higher-level layer to gain access to the data an behavior of the model. Model for Service Station Management System is representing in follow classes:ClientSecurityFeature, Client, Employee, Stead, Detal, DepartmentOrder, Department, ServiceStationCommentMark.

Data access layer (DAL). This layer offer abstract interface for work with any type data base. This pattern give a chance work with DAO (data-access-object) without matter what kind of storage engine is used and without need for a special way to match this storage engine. All classes which contain word “DAO” provide to work DAL for Service Station Management System application. It is the following classes: ClientSecurityFeatureDAOImpi, ClientDAOImpi, EmployeeDAOImpi, SteadDAOImpi, DetalDAOImpi, DepartmentOrderDAOImpi, DepartmentDAOImpi, ServiceStationCommentMarkDAOImpi. ServiceStationDAOImpi. And appropriate interfaces: ClientSecurityFeatureDAO, ClientDAO, EmployeeDAO, SteadDAO, DetalDAO, DepartmentOrderDAO, DepartmentDAO, ServiceStationCommentMarkDAO. ServiceStationDAO.

Service layer. This layer defines the boundary of the application and a set of permitted operations. It encapsulates the business logic of the application and controls the answers in the implementation of operations. All classes which contain word “Service: provide to work service layer for Service Station Management System application. It is the following classes: ClientSecurityFeatureServiceImpi, ClientServiceImpi, EmployeeServiceImpi, SteadServiceImpi, DetalServiceImpi, DepartmentOrderServiceImpi, DepartmentServiceImpi, ServiceStationCommentMarkServiceImpi. ServiceStationServiceImpi. And appropriate interfaces: ClientSecurityFeatureService, ClientService, EmployeeService, SteadService, DetalService, DepartmentOrderService, DepartmentService, ServiceStationCommentMarkService. ServiceStationService.

Controller. It provides communication between the user and the system: controls user input and uses models and views to implement the necessary response. In Service Station Management System, define three roles Client, Mechanic, Director. For each role, define separate controller. There are ClientController, MechanicController, DirectorController.

View (Presentation) Responsible for display information (visualization).In Service Station Management System application represented as set of JSP pages (see more http://www.oracle.com/technetwork/java/javaee/jsp/index.html ). JSP is a platform independent, portable and easily expandable technology for developing web applications.

### UML Schema.

UML schema for application Service Station Management System constructed using ArgoUML (download and see more http://argouml.tigris.org). See ServiceStationManagementSystemUMLDiagram
![UML Schema](http://images.vfl.ru/ii/1439023868/84a697c2/9512447.png)
(see more on https://drive.google.com/open?id=0B8X-ux0vhiwMfkFOdDJNWG16QWYzYlJuTkwtSnZQXzhJT1pZQkxtWlV4UG41T2g5VVBjS2c)

### Technologies.

* For successful communication and work with layers application use Spring Framework (see more https://spring.io). This framework use in all part of application. In application use springframework.orm, springframework.stereotype, springframework.dao and other part spring framework. For work with user roles use spring security framework. Application use IoC container for configuration of application components and life cycle management Java-objects (DI pattern). Application configuration described in the file spring-hiberante-config.xml
* For effective organization and work with ORM application Service Station Management System use Hibernate framework (http://hibernate.org).
* For work with logging application use Log4j (http://logging.apache.org/log4j/2.x). In application Service Station Management System exist, but not use JUL (http://docs.oracle.com/javase/7/docs/api/java/util/logging/package-summary.html) as a part of JDK.
* For test Service Station Management System use, JUnit tests (see more http://junit.org). All classes, which have word “Test”, contain special methods for testing DAO and Service layer in application (classes).

### Run-Time Environment / Software Contex 

* Spring framework version: 4.0.3
* Hibernate framework version: 4.3.5
* AspectJ version: 1.7.4
* MySQL connector java 5.1.36
* MySQL 5.0
* Java JDK 1.7
* Log4J 4.9
* Checkstyle 2.15
* Maven 2.9

**(Author Zaerko Denis)**
# Week 2

### Topic

Building a Simple Notification Service using Spring Boot Fundamentals, RESTful Web Services, Scheduled Tasks, Configuration Management, and Dependency Injection.

### Goal of the Project

-   To gain a foundational understanding of core Spring and Spring Boot concepts.
    
-   To practice building a simple, extensible notification service from scratch.
    
-   To implement and understand scheduled message sending within a Spring Boot application.
    
-   To develop and test basic RESTful API endpoints for interaction with the service.
    

### Description

You will create a lightweight application that simulates sending notifications, focusing on the core principles of the Spring Framework, including its Inversion of Control (IoC) container and Dependency Injection (DI) mechanism. The project is structured into three progressive phases, each building upon the previous one.

System Overview:

The Simple Notification Service will be a standalone Spring Boot application. At its core, it will manage and "send" notifications (initially, this means printing to the console). It will expose a REST API endpoint to allow external systems (or manual testing) to trigger notifications. Additionally, it will feature a scheduled task to automatically send notifications at predefined intervals. Configuration values for the application will be managed externally via properties files.

Phases of Development:

Phase 1: Project Setup and Core Components This phase focuses on initializing the project and establishing the basic structure for handling notifications.

-   Project Initialization: You will use Spring Initializr (start.spring.io) to generate a new Maven project. This tool simplifies the setup process by providing a ready-to-use project structure with necessary dependencies. For this project, you will include Spring Web for building web applications and Lombok to reduce boilerplate code. You will also familiarize yourself with the main application class, which serves as the entry point for your Spring Boot application.
    
-   Notification Model and Service: You will define a Notification class to represent the data structure of a notification (e.g., containing a message and a timestamp). Lombok annotations will be used here to automatically generate getters, setters, constructors, and other common methods, reducing manual coding. A NotificationService interface and its implementation, SimpleNotificationService, will be created. The sendNotification method within this service will, for now, simply print the notification message to the console, simulating the act of sending. This service will be managed by Spring's IoC container as a Spring Bean.
    
-   Basic REST Endpoint: A NotificationController will be created to expose a RESTful Web Service endpoint. Specifically, a POST /api/notifications/send endpoint will be implemented. This endpoint will accept a JSON payload (representing a Notification object) in the request body. Jackson, which is integrated with Spring Web, will automatically handle the JSON deserialization of the incoming payload into a Java object. The NotificationService will be injected into the controller to process the received notification, demonstrating Dependency Injection in action. A simple success message will be returned as a response.
    

Phase 2: Scheduling and Configuration This phase introduces automation through scheduled tasks and externalizes application settings.

-   Scheduled Notifications: You will enable Spring Scheduled Tasks in your main application class using the @EnableScheduling annotation. Within the SimpleNotificationService (or a dedicated ScheduledNotificationSender class), a method will be annotated with @Scheduled. This annotation instructs Spring to execute the method periodically at a defined interval, automatically sending a predefined notification message. This showcases Spring Boot's Auto-configuration capabilities, where scheduling infrastructure is set up with minimal explicit configuration.
    
-   Reading Configuration Values: To make the application more flexible, you will externalize configuration parameters. In the application.properties file (located in src/main/resources), you will define properties for a default scheduled notification message and the interval at which the scheduled task should run.
    
-   Optional: Dynamic Scheduled Messages: Implement an additional REST endpoint (e.g., POST /api/notifications/schedule) that allows users to submit a notification message and a future timestamp. The application should then schedule this specific message to be "sent" (printed to the console) at the specified future time. This will involve understanding how to dynamically schedule tasks in Spring.
    

Phase 3: Startup and Refinements The final phase focuses on initial application setup actions and basic robustness.

-   Command Line Runner: You will implement the CommandLineRunner interface in a separate class. This interface provides a way to execute specific code immediately after the Spring Boot application starts up. In its run method, you will inject the NotificationService and send an initial test notification, demonstrating a common use case for executing startup logic.
    
-   Error Handling (Basic): To make the REST endpoint more robust, you will add basic error handling. A try-catch block will be implemented around the notification sending logic in the controller to gracefully handle any exceptions that might occur. In case of an error, an appropriate HTTP status code (e.g., 500 Internal Server Error) and a descriptive error message will be returned to the client.
    

### Deliverables or Expectations

-   A functional Maven Spring Boot project that successfully compiles and runs.
    
-   The application should expose a POST /api/notifications/send endpoint that accepts a JSON Notification object and prints its message to the console.
    
-   The application should automatically send a "Hello from scheduled task!" message to the console at a configurable interval (e.g., every 30 seconds).
    
-   The application should send an initial "Application started! Sending a test notification." message to the console upon startup.
    
-   All configuration values (default message, schedule interval) should be read from application.properties.
    
-   Lombok should be used to reduce boilerplate code, anywhere possible.
    
-   Basic error handling should be implemented for the REST endpoint.
    
-   The project structure should be clean, and the code should be descriptive and adhere to good coding practices.
    
-   A README.md file at the root of the project explaining how to set up, build, run, and test the application (e.g., using curl or Postman for the REST endpoint).
    

### Keywords

-   Spring Framework | Spring Boot | Spring Initializr | IoC (Inversion of Control) | Dependency Injection (DI) | Bean |Auto-configuration | RESTful Web Services | Jackson | Spring Scheduled Tasks | Spring Command Line Runner | Lombok | application.properties | @SpringBootApplication | @RestController | @RequestMapping | @PostMapping | @RequestBody | @EnableScheduling | HTTP Status Codes


---

# Week 3: Phase 3: Data Persistence and Advanced Queries

  

#### Topic

Extending the Simple Notification Service with a data persistence layer using Spring Data JPA and Hibernate. This phase focuses on advanced querying techniques and entity relationships.

#### Goal of the Project

-   To apply fundamental concepts of JPA and Hibernate to persist application data.
    
-   To practice building and using a repository layer for data access.
    
-   To understand and implement advanced query methods using various JPA/Hibernate features.
    
-   To establish and manage relationships between entities, including optimizing data retrieval.
    

#### Description

This document outlines the third phase of the Simple Notification Service project. It assumes you have successfully completed Phases 1 and 2, which established the core Spring Boot application, a REST endpoint, scheduled tasks, and basic configuration.

In this phase, you will transform the application from an in-memory console-based service to a fully persistent one. The primary goal is to save all notifications to a database and retrieve them using a variety of advanced querying techniques. This will provide a deeper understanding of Spring Data JPA and Hibernate.

#### Phase 3: Data Persistence and Advanced Queries (JPA/Hibernate)

This phase extends the application to persist notifications and introduces advanced data access techniques with specific service requirements.

-   JPA and Hibernate Integration:
    

-   Configure application.properties to connect to a database (e.g., H2 or PostgreSQL) and enable SQL logging to monitor generated queries.
    
-   Update your existing Notification class to be a JPA @Entity with an automatically generated UUID as the primary key. This entity should have message, timestamp, recipient, and channel fields. The channel field can be an enum (e.g., EMAIL, SMS, PUSH_NOTIFICATION) to represent the delivery method.
    
-   Add the necessary hibernate-spatial and JTS dependencies if opting for PostgreSQL with Postgis.
    

-   Repository Layer:
    

-   Create a NotificationRepository interface extending JpaRepository<Notification, UUID> to gain basic CRUD operations.
    
-   This repository will serve as the primary data access layer for all subsequent tasks.
    
-   You will also need to create a RecipientRepository interface extending JpaRepository<Recipient, UUID> to manage the data persistence for the Recipient entity.
    

-   Query Creation from Method Names:
    

-   Implement a new REST endpoint, GET /api/notifications/search, which accepts message and optional startDate and endDate parameters.
    
-   Create a repository method with the signature List<Notification> findByMessageContainingIgnoreCaseAndTimestampBetween(String message, Instant startDate, Instant endDate) to fulfill this requirement.
    

-   HQL and Native Queries:
    

-   Add a repository method using the @Query annotation with HQL to find all notifications with a message that matches a given pattern and were sent in the last 24 hours.
    
-   Implement a separate repository method using @Query(nativeQuery = true) to perform a native SQL query that counts the number of notifications sent in the current month.
    

-   Criteria Queries:
    

-   Create a dedicated NotificationCriteriaService class.
    
-   Implement a method within this service that takes optional parameters for message, minTimestamp, maxTimestamp, channel, and recipient. The method should use the JPA Criteria API to dynamically build a query based on the provided parameters.
    

-   EntityGraphs and Relations:
    

-   Create a new @Entity class named Recipient with fields for id, name, email, phoneNumber, and pushNotificationId.
    
-   Establish a @ManyToOne relationship from the Notification entity to the Recipient entity, allowing each notification to be linked to a single recipient.
    
-   Create a new repository method in NotificationRepository that uses @EntityGraph to fetch a list of notifications and their associated Recipient in a single query, demonstrating how to avoid the N+1 select problem.
    

-   Postgis and JTS:
    

-   Add a Point field from the JTS library to your Recipient entity to store its location.
    
-   Create a new POST /api/notifications/send-to-area endpoint that accepts a notification message and a bounding box defined by minLat, minLon, maxLat, and maxLon.
    
-   Implement a new native query repository method in RecipientRepository that uses Postgis functions to find all recipients within the specified bounding box. The service should then iterate through these recipients and send a notification to each one (i.e., save a new Notification entity associated with each Recipient).
    

#### Deliverables or Expectations

-   The existing application from Phases 1 and 2 should be extended to save notifications to and retrieve them from a database.
    
-   New entities (Notification and Recipient) with all their specified fields and the @ManyToOne relationship must be correctly implemented.
    
-   The application should expose the new GET /api/notifications/search and POST /api/notifications/send-to-area REST endpoints.
    
-   Both a NotificationRepository and a RecipientRepository should be created, extending JpaRepository.
    
-   The NotificationRepository must demonstrate a method-based query, an HQL query, a native SQL query, and an optimized query using @EntityGraph.
    
-   A dedicated service method must use the JPA Criteria API to dynamically query notifications based on the optional parameters message, minTimestamp, maxTimestamp, channel, and recipient.
    
-   The application must be able to find recipients within a geographic bounding box and send them notifications.
    
-   The project structure should be clean, and the code should adhere to good coding practices.
    
-   The README.md file must be updated to explain the new database setup, build process, and how to test all the new REST endpoints.
    

#### Keywords

Spring Framework | Spring Boot | Spring Data JPA | JPA | Hibernate | @Entity | @Repository | @Query | HQL | Native Query | Criteria API | EntityGraph | @OneToMany | Postgis | JTS
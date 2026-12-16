
# Selva Raanni GU

**Software Engineer | Java | Python | Spring Boot | FastAPI | REST APIs | PostgreSQL**

I'm a Software Engineer focused on building REST APIs, database-driven applications, and reliable backend services. My technical experience includes layered architecture, microservices, API gateway routing, background processing, concurrency, and real-time communication using Server-Sent Events (SSE). I work with Java, Spring Boot, Python, Flask, FastAPI, Django REST Framework, and PostgreSQL to build maintainable backend applications.

## Technical Skills

- **Languages:** Java, Python, SQL
- **Core Java:** OOP, Collections, Generics, Streams, Lambda Expressions, Multithreading, Exception Handling
- **Core Python:** OOP, Data Structures, Decorators, Generators, Multithreading, Async/Await
- **Frameworks:** Spring Boot, Spring MVC, Spring Data JPA, Hibernate, Flask, FastAPI, Django REST Framework, SQLAlchemy
- **Backend:** REST APIs, API Validation, Exception Handling, Authentication, RBAC, Background Jobs, Redis, Python RQ, Server-Sent Events
- **Databases:** PostgreSQL, MySQL, MongoDB
- **Architecture:** MVC, Layered Architecture, Microservices
- **Tools:** Git, GitHub, Postman, Pytest, AWS S3

## Professional Experience

### Software Engineer — PiLabz Electro Mechanical Systems
*June 2025 – Present*

- Developed and maintained **30+ REST API endpoints** using layered architecture (controller, service, and data access), with request validation and centralized exception handling.
- Reduced processing time from **200 seconds to 80 seconds** by moving long-running tasks to Python RQ background workers.
- Designed PostgreSQL schemas with one-to-many relationships, foreign keys, and cascading deletes to manage project data and generated records.
- Implemented API gateway routing to direct client requests to appropriate microservices and monitor service health.
- Built a report-generation service that collects data from multiple microservices and exposes report job status through polling APIs.
- Implemented real-time status updates using **Server-Sent Events (SSE)**, replacing repeated client-side HTTP polling.
- Designed file-storage paths organized by organization, user, and project to separate uploads, outputs, and reports.
- Added audit and process logging for user actions, background jobs, and failures to trace issues across services.

### Software Engineer Intern — PiLabz Electro Mechanical Systems
*October 2024 – May 2025*

Worked on backend development and API implementation for internal applications.

### Software Engineer Intern — IIT Madras Research Park
*January 2024 – April 2024*

- Built **7+ Flask REST API endpoints** for CRUD operations on project records used by internal applications.
- Designed MongoDB collections and document schemas to store and organize project data.

## Projects

### Java Projects

#### PulseCheck — API & Service Health Monitor
**Java | Spring Boot | Spring Data JPA | PostgreSQL**

- Built REST APIs to register services and track availability, response time, and incident history.
- Implemented concurrent health checks using Java multithreading and computed availability and failure metrics with Streams.

#### PricePulse — Product Price Drop Tracker
**Java | Spring Boot | Spring Data JPA | PostgreSQL**

- Built REST APIs for products, price history, and target prices using JPA relationships and validation.
- Implemented price-drop detection and price-history analysis using Streams and Lambda expressions.

#### RetryGuard — Smart API Retry & Failure Tracker
**Java | Spring Boot | Spring Data JPA | PostgreSQL**

- Built a retry system for transient API failures with configurable retries and exponential backoff.
- Tracked retry attempts, failures, and successful recoveries using Java exception handling and Streams.

### Python Projects

#### Enterprise Workforce HRIS API
**Python | Django REST Framework | MySQL | Threading**

- Built a Django REST API for workforce management with **10+ endpoints**, RBAC, and audit trails.
- Implemented a threaded CSV ingestion pipeline processing **10k+ records per batch** with transaction-level rollback.

#### Concurrency-Safe Ticketing System
**Python | FastAPI | PostgreSQL | Threading**

- Built booking REST APIs using PostgreSQL row-level locking (SELECT FOR UPDATE) and SERIALIZABLE isolation to prevent double-booking.
- Verified zero double-bookings across **50+ concurrent requests** using unit, integration, and threaded load tests.

#### Asynchronous Report Generation API
**Python | Flask | MySQL | SQLAlchemy | Threading**

- Developed a Flask API exporting **50k+ records** through background threads and generator-based streaming.
- Built MySQL-backed polling workflows for export tracking and report delivery.

## Education

**B.Tech in Information Technology**  
PSNA College of Engineering and Technology | 2021–2025  
CGPA: **9.0/10**

## Achievement

- Won **1st Prize** at IIT Madras Research Park's *Mechanica 2023* for a national research paper presentation on **Game-based Audio Metering**.

## Connect

- **GitHub:** [guselvaraanni](https://github.com/guselvaraanni)
- **LeetCode:** [guselvaraanni](https://leetcode.com/u/guselvaraanni/)

---

*I focus on building maintainable backend services with clean architecture, reliable database operations, and efficient API design.*

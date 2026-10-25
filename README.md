# Job Portal — Spring Boot Backend

> This project was developed while following the **EazyBytes Spring Course**. It serves as a comprehensive learning exercise covering modern Spring Boot development, including REST APIs, security, caching, observability, and AOP.

## 📋 Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Domain Model](#domain-model)
- [API Endpoints](#api-endpoints)
- [Security](#security)
- [Caching](#caching)
- [Observability & Monitoring](#observability--monitoring)
- [AOP Aspects](#aop-aspects)
- [Configuration](#configuration)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Developer](#developer)

---

## Overview

**Job Portal** is a full-featured backend REST API for a job listing and application platform. It supports three user roles — **Admin**, **Employer**, and **Job Seeker** — each with distinct capabilities:

- **Admins** can manage companies, users, and contact messages.
- **Employers** can create and manage job postings, view applications, and update application statuses.
- **Job Seekers** can browse jobs, build a profile with a resume, save jobs, and apply for positions.

The application also provides a public contact form, company browsing, and Swagger API documentation.

---

## Tech Stack

| Category | Technology |
|---|---|
| **Framework** | Spring Boot 4.0.1 (Spring WebMVC) |
| **Language** | Java 21 |
| **Build Tool** | Apache Maven |
| **Database** | MySQL 8.x |
| **ORM** | Spring Data JPA (Hibernate) |
| **Security** | Spring Security + JWT (jjwt 0.13.0) |
| **Caching** | Caffeine |
| **Validation** | Jakarta Bean Validation (spring-boot-starter-validation) |
| **API Docs** | SpringDoc OpenAPI (Swagger UI) |
| **Observability** | OpenTelemetry (traces, metrics, logs) + Grafana LGTM stack |
| **Monitoring** | Spring Boot Actuator |
| **Code Generation** | Lombok |
| **Containerization** | Docker Compose (MySQL + Grafana LGTM) |
| **Logging** | Logback with OpenTelemetry appender |

---

## Architecture

The project follows a **layered (n-tier) architecture** with clear separation of concerns:

```
Controller (REST endpoints)
    ↓
Service (Business logic — interface + implementation)
    ↓
Repository (Spring Data JPA — data access)
    ↓
Entity (JPA entities — database mapping)
```

Cross-cutting concerns are handled via **Spring AOP aspects** (logging, auditing, validation).

### Key Design Patterns

- **DTO Pattern**: Data Transfer Objects (`dto/` package) decouple API contracts from internal entities.
- **Repository Pattern**: Spring Data JPA repositories abstract all database operations.
- **Service Layer**: Interface-driven service layer (`I*Service` + `*ServiceImpl`) enables testability and loose coupling.
- **Strategy Pattern**: Custom `AuthenticationProvider` implementations for different environments.
- **Filter Chain**: Custom JWT validation filter integrated into Spring Security filter chain.

---

## Domain Model

The application manages the following core entities:

| Entity | Description |
|---|---|
| **JobPortalUser** | Represents a registered user with a role (ADMIN, EMPLOYER, JOB_SEEKER). Linked to a company (for employers). |
| **Role** | User role: ADMIN, EMPLOYER, or JOB_SEEKER. |
| **Company** | Company profile with details like name, industry, size, rating, locations, and website. |
| **Job** | Job posting with title, description, salary range, location, work type, category, and status. |
| **Profile** | Job seeker's profile with job title, bio, experience level, portfolio, profile picture, and resume. |
| **JobApplication** | Application record linking a user to a job, with status tracking (PENDING → REVIEWED → SHORTLISTED → INTERVIEWED → OFFERED / REJECTED / WITHDRAWN). |
| **Contact** | Contact form submission with name, email, subject, message, and status. |
| **BaseEntity** | Abstract base entity providing audit fields (`createdAt`, `createdBy`, `updatedAt`, `updatedBy`). |

### Entity Relationships

- A **Company** has many **Jobs** (one-to-many, cascade + orphan removal).
- A **Job** belongs to one **Company** (many-to-one, cascade delete).
- A **JobPortalUser** has one **Role** (many-to-one).
- A **JobPortalUser** may have one **Profile** (one-to-one).
- A **JobPortalUser** can save many **Jobs** (many-to-many via `saved_jobs` join table).
- A **JobPortalUser** can submit many **JobApplications** (one-to-many).
- A **Job** can receive many **JobApplications** (one-to-many).

---

## API Endpoints

All endpoints are prefixed with `/api`.

### 🔓 Public Endpoints (No Authentication Required)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login/public` | Authenticate user and receive JWT token |
| `POST` | `/api/auth/register/public` | Register a new job seeker account |
| `GET` | `/api/companies/public` | Browse all companies |
| `POST` | `/api/contacts/public` | Submit a contact message |
| `GET` | `/api/csrf-token/public` | Retrieve CSRF token |

### 👤 Job Seeker Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `PUT` | `/api/users/profile/jobseeker` | Create or update profile (with resume & picture upload) |
| `GET` | `/api/users/profile/jobseeker` | Get current user's profile |
| `GET` | `/api/users/profile/picture/jobseeker` | Download profile picture |
| `GET` | `/api/users/profile/resume/jobseeker` | Download resume |
| `POST` | `/api/users/saved-jobs/{jobId}/jobseeker` | Save a job |
| `DELETE` | `/api/users/saved-jobs/{jobId}/jobseeker` | Unsave a job |
| `GET` | `/api/users/saved-jobs/jobseeker` | List saved jobs |
| `POST` | `/api/users/job-applications/jobseeker` | Apply for a job |
| `DELETE` | `/api/users/job-applications/{jobId}/jobseeker` | Withdraw an application |
| `GET` | `/api/users/job-applications/jobseeker` | List user's job applications |

### 🏢 Employer Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/jobs/employer` | List employer's job postings |
| `POST` | `/api/jobs/employer` | Create a new job posting |
| `PATCH` | `/api/jobs/{jobId}/status/employer` | Update job status (ACTIVE/CLOSED/DRAFT) |
| `GET` | `/api/jobs/applications/{jobId}/employer` | View applications for a job |
| `PATCH` | `/api/jobs/applications/employer` | Update application status and notes |

### 🔧 Admin Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/companies/admin` | Create a company |
| `GET` | `/api/companies/admin` | List all companies (admin view) |
| `PUT` | `/api/companies/{id}/admin` | Update company details |
| `DELETE` | `/api/companies/{id}/admin` | Delete a company |
| `GET` | `/api/contacts/admin` | Fetch new contact messages |
| `GET` | `/api/contacts/sort/admin` | Fetch contact messages with sorting |
| `GET` | `/api/contacts/page/admin` | Fetch contact messages with pagination and sorting |
| `PATCH` | `/api/contacts/{id}/status/admin` | Close a contact message |
| `GET` | `/api/users/search/admin` | Search user by email |
| `PATCH` | `/api/users/{userId}/role/employer/admin` | Elevate user to employer role |
| `PATCH` | `/api/users/{userId}/company/{companyId}/admin` | Assign company to employer |

### 📊 Actuator Endpoints

| Endpoint | Description |
|---|---|
| `/jobportal/actuator/health` | Application health check |
| `/jobportal/actuator/info` | Application info |
| `/jobportal/actuator` | All actuator endpoints (exposed on port 9090) |

### 📖 API Documentation

- **Swagger UI**: `http://localhost:8080/api/swagger-ui.html`

---

## Security

### Authentication

- **JWT-based authentication** using the `jjwt` library (version 0.13.0).
- On successful login, a signed JWT token is issued containing user claims (name, email, mobile number, roles).
- The token is validated on each request via a custom `JwtTokenValidationFilter` that runs before `BasicAuthenticationFilter`.
- JWT configuration (issuer, subject, expiration, secret) is externalized in `jwt.properties`.
- Different expiration times are supported for `prod` vs non-production profiles.

### Authorization

Role-based access control (RBAC) with three roles:

| Role | Access |
|---|---|
| `ADMIN` | Full access to admin endpoints |
| `EMPLOYER` | Access to employer-specific endpoints |
| `JOB_SEEKER` | Access to job seeker endpoints |

Path-based security rules are defined in `PathsConfig.java` and enforced by `JobPortalSecurityConfig.java`.

### Password Security

- Passwords are encoded using **BCrypt**.
- **Have I Been Pwned** API integration checks passwords against known compromised passwords during registration.
- Custom AOP aspect (`RegisterValidationAspect`) validates email/mobile uniqueness and password strength before registration.

### CSRF & CORS

- CSRF protection is enabled with cookie-based token repository.
- CORS is configured via `CorsProperties` with configurable allowed origins, methods, headers, and credentials.

---

## Caching

The application uses **Caffeine** in-memory caching for frequently accessed data:

| Cache Name | TTL | Max Size | Purpose |
|---|---|---|---|
| `jobs` | 10 minutes | 5,000 entries | Cached job listings |
| `companies` | 10 minutes | 500 entries | Cached company data |
| `roles` | 1 day | 100 entries | Cached role data |

Cache configuration is externalized in `application.properties` and managed by `CaffeineCacheConfig.java`.

---

## Observability & Monitoring

### OpenTelemetry

The application is fully instrumented with **OpenTelemetry** for distributed tracing, metrics, and logging:

- **Traces**: Exported to OTLP endpoint at `http://localhost:4318/v1/traces` with 100% sampling.
- **Metrics**: Exported to OTLP endpoint at `http://localhost:4318/v1/metrics` every 10 seconds.
- **Logs**: Exported to OTLP endpoint at `http://localhost:4318/v1/logs` via the OpenTelemetry Logback appender.

### Grafana LGTM Stack

Docker Compose includes the **Grafana LGTM** (Loki, Grafana, Tempo, Mimir) stack for observability:

- **Grafana Dashboard**: `http://localhost:3000`
- **OTLP Receiver**: Ports `4317` (gRPC) and `4318` (HTTP)

### Spring Boot Actuator

- Exposed on a separate management port: **9090**
- Base path: `/jobportal/actuator`
- All endpoints are exposed, including health (with full details), info, env, and config props.
- Shutdown endpoint is enabled for graceful shutdown.

---

## AOP Aspects

Four Spring AOP aspects provide cross-cutting functionality:

| Aspect | Advice Type | Purpose |
|---|---|---|
| `LoggingAndPerformanceAspect` | `@Around` | Logs method entry/exit, arguments, and execution time for all methods in the `com.hamdy.jobPortal` package. |
| `ExceptionAuditAspect` | `@AfterThrowing` | Logs exceptions with method name, arguments, exception type, and message for audit trail. |
| `LoginSuccessAuditAspect` | `@AfterReturning` | Logs successful login events with username and role. |
| `RegisterValidationAspect` | `@Before` | Pre-registration validation: checks for compromised passwords and duplicate email/mobile numbers. |

---

## Configuration

### Profiles

The application supports multiple environments via Spring profiles:

| Profile | Configuration File |
|---|---|
| Default (local dev) | `application.properties` |
| Production | `application-prod.properties` |
| QA | `application-qa.properties` |

### Key Configuration Properties

| Property | Default | Description |
|---|---|---|
| `spring.datasource.url` | `jdbc:mysql://localhost:3306/jobportal` | MySQL connection URL |
| `spring.datasource.username` | `root` | Database username |
| `spring.datasource.password` | `root` | Database password |
| `app.cors.allowed-origins` | `http://localhost:5173` | Allowed CORS origins |
| `management.server.port` | `9090` | Actuator management port |
| `cache.jobs.ttl-minutes` | `10` | Jobs cache TTL |

### Environment Variables

Database credentials can be overridden via environment variables:

- `DATABASE_HOST` — Database host (default: `localhost`)
- `DATABASE_NAME` — Database name (default: `jobportal`)
- `DATABASE_USERNAME` — Database username (default: `root`)
- `DATABASE_PASSWORD` — Database password (default: `root`)
- `LOG_LEVEL` — Logging level (default: `INFO`)
- `SHOW_SQL` — Enable SQL logging (default: `true`)

---

## Getting Started

### Prerequisites

- **Java 21** or later
- **Apache Maven** 3.8+
- **Docker & Docker Compose** (for MySQL and Grafana LGTM stack)

### Quick Start

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd jobPortal
   ```

2. **Start the infrastructure (MySQL + Grafana LGTM):**
   ```bash
   docker compose up -d
   ```

3. **Initialize the database schema:**
   - Uncomment the SQL init lines in `application.properties`, or
   - Run `src/main/resources/sql/jobportal-schema.sql` and `src/main/resources/sql/jobportal-data.sql` manually against the MySQL instance.

4. **Run the application:**
   ```bash
   ./mvnw spring-boot:run
   ```
   Or on Windows:
   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

5. **Access the application:**
   - **API Base URL**: `http://localhost:8080/api`
   - **Swagger UI**: `http://localhost:8080/api/swagger-ui.html`
   - **Actuator**: `http://localhost:9090/jobportal/actuator/health`
   - **Grafana Dashboard**: `http://localhost:3000`

### Build

```bash
./mvnw clean package
```

The built JAR is named `jobportal-aws-deployment.jar` (configured in `pom.xml`).

### Run the JAR

```bash
java -jar target/jobportal-aws-deployment.jar
```

---

## Project Structure

```
jobPortal/
├── src/
│   ├── main/
│   │   ├── java/com/hamdy/jobPortal/
│   │   │   ├── JobPortalApplication.java       # Main application entry point
│   │   │   ├── auth/                           # Authentication controller
│   │   │   │   └── AuthController.java
│   │   │   ├── aspects/                        # AOP aspects
│   │   │   │   ├── ExceptionAuditAspect.java
│   │   │   │   ├── LoggingAndPerformanceAspect.java
│   │   │   │   ├── LoginSuccessAuditAspect.java
│   │   │   │   └── RegisterValidationAspect.java
│   │   │   ├── audit/                          # JPA auditing
│   │   │   │   └── AuditorAwareImpl.java
│   │   │   ├── cache/                          # Caching configuration
│   │   │   │   └── CaffeineCacheConfig.java
│   │   │   ├── company/                        # Company module
│   │   │   │   ├── controller/
│   │   │   │   │   ├── CompanyController.java
│   │   │   │   │   └── LoggingController.java
│   │   │   │   └── service/
│   │   │   │       ├── ICompanyService.java
│   │   │   │       └── impl/CompanyServiceImpl.java
│   │   │   ├── config/                         # General configuration
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   └── WebConfig.java
│   │   │   ├── constants/                      # Application constants
│   │   │   │   └── ApplicationConstants.java
│   │   │   ├── contact/                        # Contact module
│   │   │   │   ├── controller/
│   │   │   │   │   └── ContactController.java
│   │   │   │   └── service/
│   │   │   │       ├── IContactService.java
│   │   │   │       └── impl/ContactServiceImpl.java
│   │   │   ├── dto/                            # Data Transfer Objects
│   │   │   │   ├── ApplyJobRequestDto.java
│   │   │   │   ├── CompanyDto.java
│   │   │   │   ├── ContactRequestDto.java
│   │   │   │   ├── ContactResponseDto.java
│   │   │   │   ├── ErrorResponseDto.java
│   │   │   │   ├── JobApplicationDto.java
│   │   │   │   ├── JobApplicationStatus.java
│   │   │   │   ├── JobDto.java
│   │   │   │   ├── LoginRequestDto.java
│   │   │   │   ├── LoginResponseDto.java
│   │   │   │   ├── ProfileDto.java
│   │   │   │   ├── RegisterRequestDto.java
│   │   │   │   ├── UpdateJobApplicationDto.java
│   │   │   │   └── UserDto.java
│   │   │   ├── entity/                         # JPA Entities
│   │   │   │   ├── BaseEntity.java
│   │   │   │   ├── Company.java
│   │   │   │   ├── Contact.java
│   │   │   │   ├── Job.java
│   │   │   │   ├── JobApplication.java
│   │   │   │   ├── JobPortalUser.java
│   │   │   │   ├── Profile.java
│   │   │   │   └── Role.java
│   │   │   ├── exception/                      # Exception handling
│   │   │   │   ├── GlobalExceptionHandler.java
│   │   │   │   └── RegistrationValidationException.java
│   │   │   ├── job/                            # Job module
│   │   │   │   ├── controller/
│   │   │   │   │   └── JobController.java
│   │   │   │   └── service/
│   │   │   │       ├── IJobService.java
│   │   │   │       └── impl/JobServiceImpl.java
│   │   │   ├── otel/                           # OpenTelemetry config
│   │   │   │   └── OpenTelemetryAppenderInitializer.java
│   │   │   ├── repository/                     # Data access layer
│   │   │   │   ├── CompanyRepository.java
│   │   │   │   ├── ContactRepository.java
│   │   │   │   ├── JobApplicationRepository.java
│   │   │   │   ├── JobPortalUserRepository.java
│   │   │   │   ├── JobRepository.java
│   │   │   │   ├── ProfileRepository.java
│   │   │   │   └── RoleRepository.java
│   │   │   ├── security/                       # Security configuration
│   │   │   │   ├── CsrfController.java
│   │   │   │   ├── JobPortalNonProdUsernamePwdAuthenticationProvider.java
│   │   │   │   ├── JobPortalSecurityConfig.java
│   │   │   │   ├── JobPortalUsernamePwdAuthenticationProvider.java
│   │   │   │   ├── PathsConfig.java
│   │   │   │   ├── filter/
│   │   │   │   │   └── JwtTokenValidationFilter.java
│   │   │   │   └── util/
│   │   │   │       └── JwtUtil.java
│   │   │   ├── user/                           # User module
│   │   │   │   ├── controller/
│   │   │   │   │   └── UserController.java
│   │   │   │   └── service/
│   │   │   │       ├── IUserService.java
│   │   │   │       └── impl/UserServiceImpl.java
│   │   │   └── util/                           # Utility classes
│   │   │       ├── ApplicationUtility.java
│   │   │       └── CorsProperties.java
│   │   └── resources/
│   │       ├── application.properties          # Default configuration
│   │       ├── application-prod.properties     # Production configuration
│   │       ├── application-qa.properties       # QA configuration
│   │       ├── jwt.properties                  # JWT configuration
│   │       ├── logback-spring.xml              # Logging configuration
│   │       └── sql/
│   │           ├── jobportal-schema.sql        # Database schema
│   │           └── jobportal-data.sql          # Seed data
│   └── test/                                   # Test sources
├── compose.yml                                 # Docker Compose (MySQL + Grafana LGTM)
├── pom.xml                                     # Maven build configuration
└── README.md                                   # This file
```

---

## Database Schema

The application uses the following MySQL tables:

| Table | Description |
|---|---|
| `companies` | Company profiles (name, industry, size, rating, etc.) |
| `contacts` | Contact form submissions |
| `jobs` | Job postings with salary, location, type, and status |
| `roles` | User roles (ADMIN, EMPLOYER, JOB_SEEKER) |
| `users` | Registered users with credentials and role assignment |
| `profiles` | Job seeker profiles with bio, resume, and picture |
| `saved_jobs` | Join table for user-saved jobs (many-to-many) |
| `job_applications` | Job application records with status tracking |

All tables include audit columns (`created_at`, `created_by`, `updated_at`, `updated_by`) inherited from `BaseEntity`.

---

## Developer

- **Name**: Mohamed Hamdy

---

## License

This project is a learning exercise created as part of the EazyBytes Spring Boot course.

---

## Certificate

![Course Completion Certificate](UC-6f6ad86a-db23-4bc1-9dcb-3ccb24df6b75.jpg)

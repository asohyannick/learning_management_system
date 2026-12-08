# 🎓 Learning Management System (LMS)

> A modern, secure and AI-assisted **Learning Management Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Create courses, enrol learners, deliver lessons, run quizzes, track progress and award certificates, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security & Data Privacy](#-security--data-privacy)
10. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
11. [📚 API Documentation](#-api-documentation)
12. [🧪 Testing](#-testing)
13. [🐳 Docker](#-docker)
14. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
15. [🩹 Troubleshooting](#-troubleshooting)
16. [🗺️ Roadmap](#️-roadmap)
17. [👨‍💻 Author](#-author)
18. [📄 License](#-license)

---

## 📖 Overview

LMS centralises everything an academy, school, university or company training team needs to deliver learning online: course catalogue, lessons and media, enrolment, assignments, quizzes, grading, progress tracking, certificates, payments and communication. It replaces scattered files, emails and spreadsheets with a single, auditable and secure platform, for one organisation or several.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages organisations, roles and settings |
| 🏫 **Admin** | Manages users, categories, courses, enrolments, reports and branding |
| 👩‍🏫 **Instructor** | Creates courses and lessons, sets quizzes and assignments, grades and supports learners |
| 🧑‍🏫 **Teaching Assistant** | Helps instructors grade, moderate discussions and answer questions |
| 🧑‍🎓 **Student / Learner** | Browses and enrols in courses, learns, submits work, takes quizzes, earns certificates |
| 💰 **Finance Officer** *(optional)* | Reviews payments, refunds, coupons and revenue reports |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵
- [ ] Self-registration with email verification, plus forgot / reset password flow (email via Resend) 📧
- [ ] Invitation-based onboarding for instructors and staff
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `ADMIN`, `INSTRUCTOR`, `TEACHING_ASSISTANT`, `STUDENT`, `FINANCE_OFFICER`
- [ ] Method-level security (`@PreAuthorize`) and data-scope rules (an instructor manages **only their own courses**, a student sees **only their own grades and submissions**)
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] Optional 2FA (future)

### 👤 2. Users & Profiles
- [ ] Create, update, search and deactivate users
- [ ] Profile: name, photo, bio, language, time zone, social links
- [ ] Instructor profile with qualifications and public page
- [ ] Learner preferences and notification settings
- [ ] Profile photo and documents (MinIO) 🖼️
- [ ] Bulk import/export of users (CSV / Excel)
- [ ] Guardian / parent linking for minors (future)

### 🏫 3. Organisation Structure
- [ ] Organisations / schools / tenants (optional multi-tenancy)
- [ ] Departments, faculties and course categories (tree)
- [ ] Cohorts, classes and groups of learners
- [ ] Academic terms / semesters and calendars
- [ ] Branding: logo, colours and custom domain (future)

### 📚 4. Course Catalogue & Authoring
- [ ] Create courses with title, description, level, language, tags, thumbnail and requirements
- [ ] Course structure: **course → sections → lessons**, with drag-and-drop ordering
- [ ] Course lifecycle: `DRAFT → IN_REVIEW → PUBLISHED → ARCHIVED`
- [ ] Course search, filters and categories 🔍
- [ ] Prerequisites and course bundles
- [ ] Co-instructors and course versioning
- [ ] Preview lessons available without enrolment

### 🎬 5. Lessons & Learning Content
- [ ] Lesson types: video, text, PDF/document, slides, audio, external link, embedded resource
- [ ] Video upload (MinIO) with secure playback via **pre-signed URLs** 🎥
- [ ] Downloadable resources and attachments
- [ ] Rich-text editor with code snippets and math formulas
- [ ] Lesson completion rules (watched, read, quiz passed)
- [ ] Drip content: release lessons by date or after earlier lessons are completed
- [ ] SCORM / xAPI package support (future)

### 📝 6. Enrolment & Learning Paths
- [ ] Self-enrolment (free or paid), manual enrolment and bulk enrolment by admin
- [ ] Enrolment lifecycle: `PENDING → ACTIVE → COMPLETED / DROPPED / EXPIRED`
- [ ] Enrolment keys, capacity limits and waiting lists
- [ ] Access windows and expiry dates
- [ ] Learning paths: ordered sets of courses toward a goal 🧭
- [ ] Wishlist and course recommendations

### 🧠 7. Quizzes & Exams
- [ ] **Question bank** with categories and tags
- [ ] Question types: single choice, multiple choice, true/false, short answer, essay, matching, fill-in-the-blank
- [ ] Quiz settings: time limit, attempts, shuffling, passing score, availability window
- [ ] Randomised questions drawn from the bank
- [ ] **Server-side timing and grading**; correct answers are never sent to the client before submission
- [ ] Automatic grading for objective questions, manual grading for essays
- [ ] Feedback and explanations after submission
- [ ] Attempt history and review
- [ ] Exam integrity options: one question per page, browser-focus alerts (proctoring future)

### 📤 8. Assignments & Grading
- [ ] Assignments with instructions, attachments, due dates and late policies
- [ ] Student submissions (files and text) stored in MinIO 📄
- [ ] Rubrics, grading scales and weighted categories
- [ ] Inline feedback, resubmissions and extensions
- [ ] Group assignments and peer review (future)
- [ ] **Gradebook** per course and per learner, with export
- [ ] Grade release and grade-change audit trail

### 📈 9. Progress Tracking
- [ ] Lesson-level progress and course completion percentage
- [ ] Resume where you left off
- [ ] Learning time and activity history
- [ ] Learner dashboard: in-progress, completed, upcoming deadlines
- [ ] Instructor view of struggling and inactive learners
- [ ] Course completion rules (all lessons, minimum grade, or both)

### 🏅 10. Certificates & Badges
- [ ] Certificate templates per course or path
- [ ] Automatic **certificate generation (PDF)** on completion, stored in MinIO 🏆
- [ ] Unique certificate ID and **public verification page**
- [ ] Certificate expiry and renewal
- [ ] Badges, points and achievements 🎖️
- [ ] Share to LinkedIn and download

### 🎥 11. Live Classes & Calendar
- [ ] Schedule live sessions (webinar / classroom) with join links
- [ ] Integration with a video-conferencing provider (future)
- [ ] Attendance recording for live sessions
- [ ] Session recordings attached to the course
- [ ] Personal and course calendar with deadlines and sessions 📅
- [ ] Reminders before sessions and due dates

### 💬 12. Discussions & Collaboration
- [ ] Course discussion forums with threads and replies
- [ ] Q&A on lessons (ask the instructor)
- [ ] Mentions, likes and marking an answer as accepted
- [ ] Moderation tools: report, hide, lock and delete
- [ ] Private messages between learners and instructors
- [ ] Study groups (future)

### 💳 13. Payments & Monetisation
- [ ] Free and paid courses, subscriptions and bundles
- [ ] Online payments via a payment gateway (e.g. **Stripe**) 💵
- [ ] Coupons, discounts and promotional campaigns
- [ ] Refund policy and refund processing
- [ ] Invoices and receipts (PDF) stored in MinIO 🧾
- [ ] Instructor revenue share and payout reports
- [ ] Idempotent payment handling and webhooks

### ⭐ 14. Reviews & Ratings
- [ ] Course ratings and written reviews (only by enrolled learners)
- [ ] Instructor replies to reviews
- [ ] Review moderation and reporting
- [ ] Course feedback surveys at completion

### 📣 15. Notifications & Communication
- [ ] Transactional emails via **Resend** (welcome, enrolment, deadline reminder, grade released, certificate ready, payment receipt)
- [ ] In-app notifications
- [ ] Course announcements to all or selected learners
- [ ] Digest emails with progress and recommendations
- [ ] Push notifications for the mobile app (future)

### 🤖 16. AI-Powered Features (Spring AI)
- [ ] AI study assistant: answers learner questions grounded in the course content 💬
- [ ] Lesson and video-transcript summaries
- [ ] Quiz question generator for instructors (always reviewed before publishing) ✍️
- [ ] Draft feedback suggestions on submissions for instructors
- [ ] Personalised course and study-plan recommendations
- [ ] At-risk learner detection and dropout insights (future)

### 📊 17. Reporting & Analytics
- [ ] Enrolments, completions and drop-off by course
- [ ] Quiz and question analytics (difficulty, discrimination, common wrong answers)
- [ ] Learner engagement and time-on-task
- [ ] Instructor performance and course ratings
- [ ] Revenue, refunds and coupon usage
- [ ] Compliance and mandatory-training reports for organisations
- [ ] Export to CSV / Excel / PDF

### 🛠️ 18. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable grading scales, languages, currencies, tax and email templates
- [ ] **Audit logs** of every sensitive action, such as grade changes, role changes and refunds (who changed what, and when) 📜
- [ ] Content moderation and reported-item queue
- [ ] Data backup and retention policies
- [ ] LTI / SSO integration settings (future)

### 🧱 19. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Privacy**: encryption of sensitive fields, least-privilege access, GDPR-style export/erasure, and extra care for minors' data (e.g. COPPA, FERPA where applicable)
- [ ] **Performance**: Redis caching, pagination, indexed queries, efficient video delivery
- [ ] **Reliability**: transactional enrolment, grading and payments, idempotent operations
- [ ] **Accessibility**: WCAG 2.2 AA, keyboard navigation, captions and transcripts
- [ ] **Internationalisation**: multi-language UI and localised dates and currencies
- [ ] **Observability**: structured logging, Actuator health and metrics
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 20. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login | **Firebase** | Google authentication (optional) |
| 🐘 Database | **PostgreSQL** | Primary datastore |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching & rate-limit counters |
| 🗂️ Storage | **MinIO** (S3-compatible) | Videos, course files, submissions, certificates, photos |
| 💳 Payments | **Stripe** (optional) | Course payments, subscriptions and refunds |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Study assistant & content tools |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Learner, instructor and admin portals |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────┐
                    │      Angular 22 SPA     │
                    │(Learner / Instructor / Admin)│
                    └────────────┬────────────┘
                                 │ HTTPS + JWT
                    ┌────────────▼────────────┐
                    │  Spring Boot 4.2 API    │
                    │ Controller → Service →  │
                    │ Repository  (+ DTO/Mapper)
                    └───┬─────┬─────┬─────┬───┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │   MinIO    │   │ External APIs  │
 │  + Flyway  │  │   (cache)   │ │  (files)   │   │ Resend·Firebase│
 └────────────┘  └─────────────┘ └────────────┘   │ Stripe·AI LLM  │
                                                  └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

---

## 📂 Project Structure

```
learning-management-system/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohComplex/lms/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, MinIO, OpenAPI, Stripe, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, enrolment/course status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, date, file, grading & progress calculators…)
│   │   │   └── 📄 LmsApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, certificate & invoice templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-local.yaml     # Developer machine
│   │       ├── 📄 application-dev.yaml       # Shared dev server
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `lms-ui/`) and talks to this API over REST.
> 📌 Adjust the base package (`com.asohComplex.lms`) and application class name to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd learning-management-system

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "local" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| MinIO Console | http://localhost:9001 |

### 🅰️ Run the Frontend

```bash
cd lms-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → your Spring Boot application**
2. Set **Active profiles** to `local`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `local` | Your laptop with Docker services |
| `dev` | Shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `local`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=lms
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=lms-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key for sensitive data (personal identifiers, payout details)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 💳 Stripe (optional)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_courses_and_enrollments.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below also shows how to **prevent duplicate active enrolments** with a partial unique index:

```sql
-- V1__create_courses_and_enrollments.sql
CREATE TABLE courses (
    id            BIGSERIAL PRIMARY KEY,
    slug          VARCHAR(150)  NOT NULL UNIQUE,
    title         VARCHAR(255)  NOT NULL,
    description   TEXT,
    instructor_id BIGINT        NOT NULL,
    level         VARCHAR(30),
    language      VARCHAR(10)   NOT NULL DEFAULT 'en',
    price         NUMERIC(12,2) NOT NULL DEFAULT 0,
    currency      CHAR(3)       NOT NULL DEFAULT 'USD',
    status        VARCHAR(30)   NOT NULL DEFAULT 'DRAFT',
    created_at    TIMESTAMP     NOT NULL DEFAULT NOW()
);

CREATE TABLE enrollments (
    id           BIGSERIAL PRIMARY KEY,
    student_id   BIGINT      NOT NULL,
    course_id    BIGINT      NOT NULL REFERENCES courses(id),
    status       VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    progress_pct NUMERIC(5,2) NOT NULL DEFAULT 0,
    enrolled_at  TIMESTAMP   NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMP,
    expires_at   TIMESTAMP,
    CHECK (progress_pct BETWEEN 0 AND 100)
);

-- a student can have only one active/pending enrolment per course
CREATE UNIQUE INDEX uq_enrollment_active
    ON enrollments (student_id, course_id)
    WHERE status IN ('PENDING', 'ACTIVE');
```

---

## 🔐 Security & Data Privacy

Learner data, grades and payment information are sensitive. 🛡️ Treat them accordingly, especially when learners are minors.

- 🔑 **JWT**: short-lived access token + refresh token; stateless sessions
- 🛡️ **RBAC + data scoping**: roles enforced with `@PreAuthorize`, plus ownership, enrolment and course-staff checks in services
- 🎬 **Paid content protection**: lessons and videos are served only to enrolled learners through **short-lived pre-signed URLs**
- 🧠 **Assessment integrity**: quizzes are timed and graded on the server; correct answers and the full question bank are never exposed before submission
- 🔒 **Encryption**: personal identifiers and payout details encrypted at rest (field-level)
- 💳 **Card data**: never store raw card numbers or CVV; use the payment gateway's tokens
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 📤 Validate uploads: type, size and file signature; scan if possible; never serve user uploads as executable content
- 🧹 Sanitise rich text and discussion content to prevent XSS
- 📜 **Audit trail** for grade changes, enrolment changes, role changes, refunds and certificate issuance
- 🚫 Never log tokens, passwords, grades or personal identifiers
- 🧯 Rate limiting on login, password-reset, enrolment and quiz-submission endpoints (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 🧒 Apply stricter rules for minors: parental consent where required, minimal data collection and restricted messaging
- 🗑️ Support data export and erasure requests in line with privacy regulations, while keeping records that must be retained (e.g. certificates, transcripts)

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ **Never send identifiable learner data (names, emails, grades, submissions) to an external model** unless it is anonymised and approved; for minors, apply the strictest policy
- AI output is **assistive only**: instructors review and approve generated quiz questions and feedback; AI never assigns or changes official grades on its own
- Ground the study assistant in the course's own content (retrieval) and make it say when it does not know
- Label AI-generated content clearly in the UI
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block lessons, quizzes or grading

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=QuizServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldRejectEnrollment_whenCourseIsAtCapacity()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test grading, weighted-grade and progress calculations with many edge cases (late penalties, dropped lowest score, partial credit, rounding, resubmissions)
- ⏱️ Test quiz rules: attempt limits, time-limit expiry, availability windows and shuffled questions
- 🔐 Test access rules: a student cannot read another student's grades, and an unenrolled user cannot open paid lessons
- 🔁 Test concurrent enrolment and double-submit attempts
- 🚫 No real network calls (Resend, Firebase, Stripe and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: lms
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t lms-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe test key, Firebase service account, AI key…)
- [ ] ▶️ Run the app with the `local` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/LMS-21-quiz-attempts` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(quiz): add attempt limit and time-limit enforcement
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(grading): cover weighted categories and late penalties
refactor(course): extract progress calculator
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals**, resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on service methods that modify data
- 🧮 Use `BigDecimal` for prices and payments, and for grades where rounding matters, never `double`
- 🌍 Store timestamps in UTC (convert to the learner's time zone for display); deadlines are stored as instants and shown with the time zone
- 🔎 Check **who is asking** in every service method that returns learner data (enrolment and ownership checks)
- 🧠 Never put answer keys in API responses for in-progress quizzes
- 🔁 Make enrolment, submission and payment operations **idempotent**
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/courses`, `/api/v1/courses/{id}/lessons`
- Correct HTTP verbs and status codes (`201` on create, `204` on delete, `404`, `409` for conflicts such as duplicate enrolment, `422`)
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Student 42 is already enrolled in course 'intro-to-java'",
  "path": "/api/v1/enrollments"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (course catalogue, categories, public course pages, certificate templates)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- Never cache grades, submissions or progress without a user-scoped key
- Never cache pre-signed URLs beyond their expiry

### 🗂️ File Upload Rules (MinIO)

- Validate content type, extension and size before upload; large videos use multipart/direct upload
- Store files under structured keys: `courses/{courseId}/lessons/{lessonId}/{uuid}.mp4`, `submissions/{assignmentId}/{studentId}/{uuid}.pdf`
- Use opaque keys: no personal names in file paths
- Save only the object key in the database
- Serve private and paid files through **pre-signed URLs** with short expiry, after an enrolment check

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules (roles, enrolment and ownership scope) reviewed for new endpoints
- [ ] Grading, enrolment and payment flows checked for concurrency and idempotency
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs
- 🔐 Report security issues **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=local` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| `409 Conflict` when enrolling | The learner already has an active or pending enrolment in that course |
| Video or file URL returns `403` / expired | Pre-signed URLs are short-lived; request a fresh URL and confirm the user is enrolled |
| Large video upload fails | Check the size limit in config and the reverse-proxy body limit, or switch to multipart upload |
| Quiz submission rejected as late | The server-side timer expired; check the quiz time limit and the server clock |
| Stripe webhook returns 400 | Check `STRIPE_WEBHOOK_SECRET` and that the raw request body is used for signature verification |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, global error handling, audit logs
- [ ] 📚 Course catalogue, sections and lessons
- [ ] 📝 Enrolment and 📈 progress tracking
- [ ] 🧠 Quizzes, 📤 assignments and gradebook
- [ ] 🏅 Certificates and badges
- [ ] 💳 Payments, coupons and revenue share
- [ ] 💬 Discussions, reviews and notifications
- [ ] 🎥 Live classes and calendar
- [ ] 🤖 AI study assistant and instructor tools
- [ ] 📊 Analytics & reporting
- [ ] 🔌 SCORM / xAPI, LTI and SSO integrations
- [ ] 📱 Flutter mobile app for learners
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>
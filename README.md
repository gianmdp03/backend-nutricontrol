# NutriControl Backend

![Java](https://img.shields.io/badge/Java-25-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

> **Spring Boot 4 (Java 25)** backend API for **NutriControl** — a nutrition clinic management platform covering appointments, patient medical records, nutritional plans, prescriptions, certificates, payments, and notifications.

## Key Modules

- **Appointments & Scheduling:** Appointment management, recurring schedule rules, and schedule exceptions (`AppointmentController`, `ScheduleRuleController`, `ScheduleExceptionController`).
- **Clinical & Nutrition Records:** Medical history, medical records, personalized nutritional plans, prescriptions, and medical certificates.
- **Services & Presets:** Configurable clinic services and administrative presets (`ServiceController`, `AdminPresetController`).
- **Payments, Reviews & Notifications:** Billing flows, patient reviews, and automated notification tasks.
- **Security & Health:** Dedicated Spring Security configuration and health ping endpoint (`PingController`).

## Tech Stack

- **Java 25** + **Spring Boot 4.0.6**
- **Spring Data JPA** & layered architecture (`controller`, `service`, `repository`, `model`, `dto`, `mapper`)
- **Docker & Docker Compose** for containerized local/deployment environments
- **Maven Wrapper** (`./mvnw`, `mvnw.cmd`)

## Getting Started

```bash
# Run locally using Maven Wrapper
./mvnw spring-boot:run

# Or with Docker Compose
docker compose up --build
```

## Related Repositories

- [`frontend-nutricontrol`](https://github.com/gianmdp03/frontend-nutricontrol) — Next.js 16 (React 19) web application

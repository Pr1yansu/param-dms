<div align="center">

# Param DMS

**Document management backend with biometric login and queued uploads.**

![Java 21](https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

</div>

> [!NOTE]
> **Showcase repository.** This is client work built at Runtime Solutions, and its source code is private. This page documents the product, my role and the engineering behind it.

## Overview

A document management service for the Param group: users upload, organize and retrieve project documents from web and mobile clients, with role-based access and device-bound biometric sign-in.

## My role

**Initial backend author**: I bootstrapped the service (project setup, error handling, tracing, auth and user management, upload pipeline) before the team extended it.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Java 21, Spring Boot 3, Spring Security, Spring AOP, Spring Data JPA |
| Data & cache | MySQL, Flyway, Caffeine |
| Messaging & storage | RabbitMQ, S3-compatible object storage (multipart uploads) |
| Resilience & ops | Resilience4j, Micrometer + Prometheus, springdoc OpenAPI, Firebase |

## Architecture

```mermaid
flowchart LR
  C[Web & mobile clients] --> API[Spring Boot API]
  API --> AUTH[JWT + biometric<br/>device registration]
  API --> Q[[RabbitMQ]] --> W[Upload consumer] --> S3[(Object storage)]
  API --> DB[(MySQL)]
  API --> M[Prometheus metrics]
```

## What I built

- **Authentication**: JWT with a three-role model, plus biometric and face login backed by device registration and verification.
- **Upload pipeline**: RabbitMQ-backed processing with multipart upload to S3-compatible storage, including single-part handling for files under 5 MB.
- **Tracing & errors**: a correlation-ID filter, request-logging aspect, consistent API error responses, and specific token-expired/invalid messages.
- **Foundations**: async configuration, caching, enum option management and fast CI runs.

---

<div align="center">

**Priyansu Chowdhury**: Backend-leaning full-stack developer (Java / Spring Boot · Next.js / TypeScript)

[LinkedIn](https://linkedin.com/in/priyansu-chowdhury) · [GitHub](https://github.com/Pr1yansu)

</div>

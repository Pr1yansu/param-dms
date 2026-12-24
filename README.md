# Param DMS

Keeps project documents for the Param group. People upload and find files from the web or a phone.

Client work at Runtime Solutions, so the code is private. This page covers what it does and what I built.

## What I built

- **The first version of the service.** I set up the project, sign-in, users and uploads before the team extended it.
- **Sign-in.** Passwords, or fingerprint and face from a registered phone.
- **Uploads.** Go through a queue to S3-style storage, in parts when the file is large.
- **Tracing.** Every request carries an id, so one problem can be followed through the logs.

## Stack

Java 21, Spring Boot, MySQL, RabbitMQ, S3-compatible storage, Resilience4j, Prometheus

---

Priyansu Chowdhury · [GitHub](https://github.com/Pr1yansu) · [LinkedIn](https://linkedin.com/in/priyansu-chowdhury)

# Hi, I'm Fırat Vural

**Java Backend Engineer · Ankara, Türkiye**

I build backend services for banking and public sector applications. I have over four years of experience in software development and data migration.

My work focuses on modernizing legacy systems, maintaining data integrity, and developing reliable, testable backend services.

## Professional experience

- **Legacy modernization** — I migrate business logic from stored procedures to Java 25 and Spring Boot microservices.
- **Financial correctness** — I write regression tests to detect rounding discrepancies as small as TRY 0.01.
- **Integration testing** — I helped build reusable testing infrastructure with Embedded Kafka and ActiveMQ Artemis. I added Embedded Kafka support so integration tests could run locally and in CI/CD without an external Kafka broker.
- **Data migration** — I migrated asset records for approximately 20 municipalities and reconciled financial totals with municipal staff. Our team migrated more than 100 million records across the project.

## Technical expertise

| Area | Technologies |
| --- | --- |
| Backend | Java 25, 17, 11, 8 · Spring Boot · REST APIs |
| Persistence | PostgreSQL · Spring Data JPA · Hibernate |
| Messaging | Apache Kafka · ActiveMQ Artemis · IBM MQ |
| Testing | JUnit 5 · Mockito · Embedded Kafka · Testcontainers |
| Infrastructure | Docker · Maven · Gradle · Git · CI/CD |
| Data engineering | SQL · KNIME · ETL · XML |

## Engineering interests

- Distributed systems and microservice architecture
- Transaction management and concurrency
- Integration testing and test automation
- Database performance and data integrity
- Legacy system modernization

## Featured Projects

### [Financial Transaction Service](https://github.com/frtvrl/financial-transaction-service)

When a client loses the response to a transfer, retrying can debit the sender twice. This Spring Boot API uses an idempotency key to return the original receipt on a matching retry. It locks accounts in a consistent order and commits the balance changes, receipt and Kafka outbox entry in one PostgreSQL transaction.

### [Spring Messaging Test Kit](https://github.com/frtvrl/spring-messaging-test-kit)

Two integration tests may need to observe the same Kafka event. Each Java 25 probe captures partition offsets before the action under test, then waits for a matching key or predicate with a timeout. The JUnit suite runs against an embedded KRaft broker.

### [Data Migration Toolkit](https://github.com/frtvrl/data-migration-toolkit)

A repeated CSV import should leave unchanged records alone and catch discrepancies before commit. This Java 25 CLI stages asset records in PostgreSQL, upserts only new or changed rows, and verifies names and exact amounts against the source. Dry runs roll back the entire transaction.

### [Design Patterns in Java 25](https://github.com/frtvrl/designpatterns)

How can one checkout handle two banks with different message formats? In this payment simulation, an Abstract Factory pairs each bank’s request builder with its response parser. Tests show how to add a third provider without changing the checkout client.

## Open Source Contributions

### OpenE2EE — Android VPN

Implemented TCP and UDP traffic forwarding in Kotlin for an Android VPN application.

- Separated packet forwarding logic from socket I/O through dedicated interfaces.
- Implemented concurrent connection management and resource cleanup.
- Developed 11 JUnit unit tests and two Flutter integration test scenarios covering packet sampling and VPN lifecycle management.

**Technologies:** Kotlin, Dart, Flutter, JUnit, Concurrency, Network Programming

[View pull request #4](https://github.com/opene2ee-com/e2ee-app/pull/4)

### OpenE2EE — Website

Extended multilingual metadata handling and implemented technical SEO improvements for the project's website.

- Added dynamic Open Graph and Twitter Card metadata.
- Implemented JSON-LD structured data, canonical URLs and XML sitemap support.

**Technologies:** JavaScript, HTML, XML, JSON-LD

[View pull request #2](https://github.com/opene2ee-com/website/pull/2)

[View all merged pull requests](https://github.com/search?q=is%3Apr+author%3Afrtvrl+is%3Amerged&type=pullrequests)

[LinkedIn](https://www.linkedin.com/in/sfiratvural/)

# Java Backend Engineer Lab

A hands-on engineering portfolio focused on Java backend fundamentals and the gradual implementation of enterprise backend capabilities.

> **Project status:** The current repository contains completed Java fundamentals and object-oriented programming exercises. The remaining modules are part of the planned roadmap and will be added as they are implemented and verified.

## Current implementation

### 01 — Core Java

- JVM, stack and heap demonstrations
- Object references and pass-by-value
- Garbage-collection reachability concepts
- A simple memory-retention example
- Stack overflow demonstration

### 02 — Object-Oriented Programming

- Encapsulation with a `BankAccount` example
- Inheritance, abstraction and runtime polymorphism
- Payment-method examples: card, bank transfer and wallet
- A standalone validation test harness covering nine invalid-input and transaction scenarios

## Technology direction

The learning roadmap targets:

- Java 21
- Spring Boot
- REST APIs
- PostgreSQL and Redis
- Apache Kafka and event-driven architecture
- JUnit 5, Mockito and Cucumber
- Docker and Kubernetes
- CI/CD, observability and application security
- System design

These technologies are **planned learning and implementation areas**, not claims that every component is already present in this repository.

## Repository structure

```text
.
├── 01-core-java/
│   ├── 01-jvm-basics/
│   └── 02-oop/
├── 02-concurrency/       # planned
├── 03-spring/            # planned
├── 04-rest-api/          # planned
├── 05-database/          # planned
├── 06-kafka/             # planned
├── 07-event-driven/      # planned
├── 08-testing/           # planned
├── 09-observability/     # planned
├── 10-docker/            # planned
├── 11-gitlab-ci/         # planned
├── 12-kubernetes/        # planned
├── 13-security/          # planned
├── 14-system-design/     # planned
└── capstone-project/     # planned
```

## Run the current OOP exercises

Requirements: a Java JDK installed and available on your `PATH`.

Open a terminal in `01-core-java/02-oop` and run:

```bash
javac EncapsulationDemo.java OopPillarsDemo.java BankAccountValidationTest.java
java EncapsulationDemo
java OopPillarsDemo
java BankAccountValidationTest
```

The validation harness currently checks nine scenarios, including null, zero and negative amounts and insufficient funds. It is a plain Java test harness, not yet a JUnit test suite.

## Engineering workflow

Each module should follow this workflow:

1. Understand the concept and its trade-offs.
2. Implement a focused example.
3. Compile and run it.
4. Add automated tests where appropriate.
5. Document decisions, edge cases and results.
6. Explain the implementation in clear technical English.
7. Commit a small, meaningful change.

## Roadmap

- [x] JVM and memory fundamentals exercises
- [x] OOP and payment-method examples
- [x] Bank account validation scenarios
- [ ] Standardise the project with Maven and a consistent package structure
- [ ] Replace the standalone test harness with JUnit 5 tests
- [ ] Implement concurrency examples
- [ ] Build a Spring Boot REST service
- [ ] Add persistence with PostgreSQL
- [ ] Add Kafka-based event processing
- [ ] Add security, observability and containerisation
- [ ] Deliver a documented fintech capstone

## Scope and accuracy

This repository is an evolving practical portfolio. Features will be marked complete only after code, tests and documentation are present and verified. No production deployment, client delivery or performance metric is claimed by this repository.

# Task 2 Starter Repo
Contains Everything you need to get started on task 2 of Forage's Wells Fargo software engineering program

# Wells Fargo Software Engineering Virtual Experience Program

## Overview

This repository contains my work completed as part of the Wells Fargo Software Engineering Virtual Experience Program on Forage.

The project focuses on designing and implementing a portfolio management system for financial advisors using Java, Spring Boot, JPA, and a relational database.

## Project Objectives

* Design a relational data model using an Entity Relationship Diagram (ERD)
* Implement the data model using Java Persistence API (JPA)
* Create entity relationships and database mappings
* Apply Spring Boot and ORM concepts
* Practice software design and backend development workflows

## Technologies Used

* Java
* Spring Boot
* Spring Data JPA
* Hibernate
* Maven
* Relational Database
* Git & GitHub
* IntelliJ IDEA

## Data Model

The system manages:

### Financial Advisors

* Create and manage clients
* Maintain advisor-client relationships

### Clients

* Associated with a financial advisor
* Own a portfolio

### Portfolios

* Belong to a client
* Contain multiple securities

### Securities

* Name
* Category
* Purchase Date
* Purchase Price
* Quantity

## Entity Relationships

* One Financial Advisor → Many Clients
* One Client → One Portfolio
* One Portfolio → Many Securities

## Learning Outcomes

Through this simulation I gained experience with:

* Entity Relationship Diagram (ERD) design
* Relational database modeling
* Spring Boot development
* JPA entity mapping
* Object-relational mapping (ORM)
* Git version control
* Software engineering best practices

## Repository Structure

```text
src/
 ├── entities/
 ├── repositories/
 ├── services/
 ├── controllers/
 └── resources/
```

## Getting Started

Clone the repository:

```bash
git clone <repository-url>
```

Navigate to the project:

```bash
cd wells-fargo-task-2
```

Run the application:

```bash
./mvnw spring-boot:run
```

## Disclaimer

This project was completed as part of the Wells Fargo Software Engineering Virtual Experience Program provided by Forage and is intended for educational purposes.

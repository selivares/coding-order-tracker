# Order Tracker

This is a Spring Boot Java 17 project for a coding exercise.

## Objective

Implement a REST API for tracking customer investment orders.

## Functional Requirements

1. Define an `Order` entity:
   - id (UUID)
   - customerId (String)
   - productCode (String)
   - quantity (int)
   - orderType (BUY or SELL)
   - createdAt (timestamp)

2. Expose an endpoint to create an order and use in-memory H2 database to persist the data.

3. Expose an endpoint to list orders by customer

OPTIONAL EXTENSION:

4. Add simple search by `orderType`

## How to Run

```bash
./gradlew bootRun
```

## Tech Stack

- Java 17
- Spring Boot
- H2 (in-memory database)
- Gradle

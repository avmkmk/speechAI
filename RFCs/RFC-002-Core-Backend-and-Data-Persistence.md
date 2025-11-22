
# RFC-002: Core Backend and Data Persistence

## 1. Summary

This RFC details the foundational setup of the main backend application, named `interview-service`. It covers the creation of the Spring Boot project, the definition of the PostgreSQL database schema, the implementation of the event-driven architecture for data persistence, and the creation of a data-deletion endpoint for compliance. This RFC lays the groundwork upon which all core application logic will be built.

## 2. Features Addressed

*   **F10: Asynchronous Event Publishing:** The main service must publish analysis events to a message broker.
*   **F11: Event-Driven Database Persistence:** A consumer service saves event data to the database.
*   **F12: Database Schema:** The PostgreSQL database schema is set up.
*   **F13: Data Deletion Endpoint:** An endpoint for users to request data deletion.

## 3. Technical Approach

*   **Main Service (`interview-service`):**
    *   A new Spring Boot 3.x project will be created using Maven.
    *   It will be responsible for handling user sessions and the core AI logic (though the AI logic itself is implemented in RFC-003).
    *   It will include a RabbitMQ producer configuration to publish `AnalysisEvent` messages.
*   **Persistence Service (`persistence-service`):**
    *   A second, lightweight Spring Boot project will be created.
    *   It will act as a RabbitMQ consumer, listening for `AnalysisEvent` messages.
    *   It will use Spring Data JPA to map event data to entities and persist them in the PostgreSQL database.
*   **Database:**
    *   A PostgreSQL database will be used.
    *   The schema will be managed using JPA/Hibernate's schema generation capabilities for initial development, with Flyway or Liquibase considered for future schema migrations.

## 4. Database Schema

The `persistence-service` will manage the following JPA entities:

*   **`InterviewSession`**
    *   `id` (UUID, Primary Key)
    *   `userId` (String)
    *   `startTime` (Timestamp)
    *   `endTime` (Timestamp)
*   **`ConversationTurn`** (Replaces separate Question/Response/Tags tables for simplicity)
    *   `id` (UUID, Primary Key)
    *   `session` (ManyToOne relationship to `InterviewSession`)
    *   `turnNumber` (Integer)
    *   `questionText` (Text)
    *   `responseText` (Text, from transcription)
    *   `analysisPayload` (JSONB) - Stores the entire analysis JSON from the AI agent, including `questionCategory`, `answerRating`, `comments`, etc.
    *   `timestamp` (Timestamp)

## 5. Event-Driven Architecture

*   **Event:** `AnalysisEvent`
    *   A simple POJO containing the `interviewSessionId` and the full `analysisPayload` JSON from the AI agent.
*   **Producer (`interview-service`):**
    *   After the AI agent generates an analysis, the service will wrap it in an `AnalysisEvent` object and send it to a RabbitMQ exchange.
*   **Consumer (`persistence-service`):**
    *   A listener will be configured to receive `AnalysisEvent` messages from a queue bound to the exchange.
    *   Upon receiving an event, it will create or update the relevant entities and save them to the database.

## 6. API Contract

*   **Data Deletion Endpoint:**
    *   **Endpoint:** `DELETE /api/v1/user/me`
    *   **Service:** `interview-service`
    *   **Description:** Deletes all data associated with the authenticated user. This will require a mechanism to get the user's ID from the security context.
    *   **Response:** `204 No Content` on success.

## 7. Acceptance Criteria

*   Two new Spring Boot projects (`interview-service`, `persistence-service`) are created.
*   The database schema is created in PostgreSQL on application startup.
*   The `interview-service` can successfully publish an `AnalysisEvent` to RabbitMQ.
*   The `persistence-service` can successfully consume the event and persist the data to the database.
*   The data in the database correctly reflects the data sent in the event.
*   The `DELETE /api/v1/user/me` endpoint is functional and removes all data for a given user.
*   Both services are fully containerized.


# SpeechAI: Project Rules & Guidelines

## 1. Technology Stack

*   **Java Backend:**
    *   **Language:** Java 17 (LTS)
    *   **Framework:** Spring Boot 3.x
    *   **AI Integration:** Spring AI
    *   **Build Tool:** Maven
*   **Frontend:**
    *   **Framework:** React 18.x
    *   **State Management:** React Context or Zustand (to be chosen based on complexity)
    *   **Styling:** A modern CSS framework like Tailwind CSS is preferred.
*   **Database:**
    *   **System:** PostgreSQL 15.x
    *   **Interaction:** Spring Data JPA
*   **Speech-to-Text:**
    *   **Model:** OpenAI Whisper (offline model). Implementation may be a separate Python/C++ microservice if direct Java integration is not feasible.
*   **Asynchronous Communication:**
    *   **Broker:** Locally installed and managed Kafka server will be used for the Event-Driven Architecture.
*   **Infrastructure:**
    *   **Containerization:** All services MUST be containerized using Docker.
    *   **Deployment:** Deployment will be on a cloud platform (e.g., AWS, GCP, Azure) but this is at a later stage.

## 2. Architectural Principles

*   **Microservices:** The application will follow a microservices architecture. The `speech-to-text` service and the `data-persistence-consumer` will be separate from the main `interview-service` backend.
*   **Event-Driven Architecture (EDA):** Communication between the main application and the data persistence service MUST be asynchronous via RabbitMQ. This ensures the conversational loop is not blocked by database operations.
*   **API Design:** All internal and external APIs must be designed following RESTful principles. Use standard HTTP verbs and status codes.

## 3. Code Organization & Naming Conventions

*   **General:**
    *   Use kebab-case for file names (e.g., `user-session.service.js`).
    *   Use English for all variable names, comments, and documentation.
*   **Java Backend:**
    *   **Packages:** Organize code by feature (e.g., `com.speechai.session`, `com.speechai.agent`).
    *   **Classes:** Use PascalCase (e.g., `UserSessionController`).
    *   **Methods/Variables:** Use camelCase (e.g., `startSession`).
    *   **Constants:** Use `UPPER_SNAKE_CASE`.
*   **React Frontend:**
    *   **Components:** Use PascalCase for component files and folders (e.g., `src/components/InterviewScreen/InterviewScreen.js`).
    *   **Hooks/Services:** Use camelCase (e.g., `src/hooks/useAudioRecorder.js`).
*   **API Endpoints:**
    *   Use kebab-case and plural nouns (e.g., `/api/v1/interview-sessions`).

## 4. Development Standards

*   **Testing:**
    *   **Unit Tests:** All new business logic in the backend MUST be covered by JUnit tests. A minimum of **80% code coverage** is required for new code.
    *   **Integration Tests:** Integration tests are required for API endpoints and the interaction between services (e.g., publishing to and consuming from RabbitMQ).
    *   **No Mocking the Universe:** Mock external dependencies, but do not mock simple internal classes or data structures.
*   **Error Handling:**
    *   The backend must NEVER expose raw exceptions to the client. A global exception handler must be implemented to return standardized error responses.
    *   All potential errors (e.g., API failures, database issues) must be handled gracefully.
*   **Documentation:**
    *   **Backend:** All public methods and classes must have Javadoc comments.
    *   **Frontend:** All React components must have comments explaining their props and purpose.
    *   **API:** API endpoints must be documented (e.g., using OpenAPI/Swagger).
*   **Code Quality:**
    *   Code must be formatted using a consistent style (e.g., Google Java Style).
    *   Pull Requests with `// TODO` or `// FIXME` comments will not be merged unless they are accompanied by a ticket ID.
    *   Keep methods and components small and focused on a single responsibility (SOLID principles).

## 5. Implementation Priorities

1.  **De-risk the Speech Service:** The first priority is the **Speech Service Proof-of-Concept**. No significant work on other components should begin until a viable, low-latency transcription solution is demonstrated.
2.  **Core Backend Logic:** The second priority is the AI agent and the event-driven data persistence flow.
3.  **Frontend Integration:** The frontend is the final piece to be integrated once the backend services are stable.

## 6. General Guidelines

*   **Follow Requirements Precisely:** All implementation must adhere strictly to the features and acceptance criteria defined in `FEATURES.md`.
*   **No Placeholders:** Do not merge code with placeholder logic or incomplete functionality.
*   **Ask for Clarification:** If any requirement is ambiguous, do not make assumptions. Ask for clarification first.
*   **Security First:** Be mindful of security in all development. Sanitize inputs, use parameterized queries, and follow authentication/authorization best practices.
*   **Git Workflow:**
    *   Create feature branches from the `develop` branch.
    *   Commit messages should be clear and concise.
    *   All code must be reviewed and approved by at least one other team member before merging.

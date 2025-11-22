
# RFC-003: AI Agent and Session Management

## 1. Summary

This RFC details the implementation of the core application intelligence within the `interview-service`. It covers the complete lifecycle of a user session, the interaction with the STT service (RFC-001), and the complex conversational logic of the AI Interviewer Agent. This includes initializing the agent with user-provided context and the real-time analysis and tagging of the conversation. This RFC builds directly on the backend foundation established in RFC-002.

## 2. Features Addressed

*   **F1: Start and End Session:** Manually start and end an interview session.
*   **F2: Session Timer:** A 30-minute session timer.
*   **F3: Context Document Upload:** Process resume, JD, and company name.
*   **F4: Privacy and Consent:** (Backend handling of user consent).
*   **F7: Conversational AI Response:** Generate conversational responses and hints.
*   **F8: AI Context Initialization:** Use context documents to create a tailored interview.
*   **F9: Real-time Analysis & Tagging:** Generate the structured JSON analysis after each user response.

## 3. Technical Approach

*   **Session Management:**
    *   A `SessionManager` component will be created to handle the lifecycle of an interview session.
    *   It will expose endpoints to start and end a session.
    *   When a session starts, it will receive the context documents (resume, JD), create a new `InterviewSession` record via an event, and establish a WebSocket connection to the STT service (RFC-001).
*   **AI Agent Service:**
    *   An `AIAgentService` will encapsulate all interaction with the LLM via Spring AI.
    *   **Context Initialization:** On session start, the service will use a dedicated prompt template to feed the resume and JD content to the LLM, instructing it to generate an interview plan and adopt an interviewer persona.
    *   **Conversational Loop:** This is the core of the service. It will:
        1.  Receive transcribed text from the STT service.
        2.  Append the user's response to the conversation history.
        3.  Call the LLM with the updated history and a highly specific prompt demanding a JSON output with `next_question` and `analysis` fields.
        4.  Parse the LLM's JSON response.
        5.  Publish the `analysis` portion as an `AnalysisEvent` to RabbitMQ.
        6.  Return the `next_question` portion to be synthesized into speech for the user.
*   **Prompt Engineering:**
    *   Significant effort will be placed on creating robust prompt templates.
    *   A "system prompt" will define the AI's persona and its obligation to respond in the specified JSON format.
    *   A "user prompt" will contain the conversation history and the user's latest transcribed response.

## 4. API Contract

The `interview-service` will expose the following endpoints for session management.

*   **Endpoint:** `POST /api/v1/interview-sessions/start`
    *   **Request Body:** `multipart/form-data` containing `resume` (file), `jobDescription` (text), and `companyName` (text).
    *   **Response:** `200 OK` with `{ "sessionId": "uuid-goes-here" }`.
    *   **Action:** Creates a session, initializes the AI agent, and opens a WebSocket connection to the frontend for the conversational loop.

*   **Endpoint:** `POST /api/v1/interview-sessions/{sessionId}/end`
    *   **Response:** `204 No Content`.
    *   **Action:** Terminates the session and associated connections.

*   **WebSocket Communication (with Frontend):**
    *   A WebSocket endpoint (e.g., `/ws/v1/interview/{sessionId}`) will be created to manage the real-time conversation with the client.
    *   **Server-to-Client:** Sends AI questions to be read to the user.
    *   **Client-to-Server:** Streams user audio data to be forwarded to the STT service.

## 5. Acceptance Criteria

*   The `POST /start` endpoint successfully initializes a session and returns a `sessionId`.
*   The AI agent correctly uses the resume and JD to ask relevant initial questions.
*   For each user response, the service correctly calls the LLM and receives a valid JSON response.
*   The `analysis` part of the JSON is successfully published to RabbitMQ.
*   The `next_question` part of the JSON is sent back to the client via the WebSocket connection.
*   The session timer correctly terminates the session after 30 minutes.
*   The `POST /end` endpoint successfully terminates the session.
*   All interactions are covered by integration tests.

## 6. Implementation Considerations

*   **State Management:** The conversation history for each active session must be managed carefully. A cache like Redis could be considered for this in the future, but for the MVP, in-memory management is acceptable.
*   **Resilience:** The service must be resilient to malformed JSON from the LLM. A retry mechanism or a fallback prompt should be implemented.
*   **Prompt Injection:** Basic safeguards should be put in place to prevent users from overriding the system prompt by manipulating the context documents.
*   **Authentication:** The endpoints must be secured, ensuring a user can only manage their own session. The user's identity will be retrieved from the security context.

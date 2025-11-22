
# Product Requirements Document: SpeechAI - The Mock Interview Coach (v1.1)

## 1. Overview

**SpeechAI** is a real-time, AI-powered mock interview platform designed to help job candidates improve their interviewing skills. The platform simulates a realistic interview experience where an AI agent, acting as a hiring manager, asks relevant questions based on the user's resume, the job description, and the target company.

The core value proposition is providing **instant, data-driven feedback**. During the conversation, the system transcribes the user's speech in real-time, and the AI agent provides analytical data on answer quality, technical relevance, and soft skills. This data is used to generate a comprehensive post-interview performance report, providing users with actionable insights.

### Key MVP Features:
*   Real-time, streaming AI conversation.
*   Contextual interview based on user's resume and a Job Description.
*   Live transcription and automated feedback tagging.
*   A detailed, single-session performance report.

## 2. Goals and Objectives

*   **Product Goal:** To provide job seekers with a realistic and effective tool to practice for interviews and receive immediate, actionable feedback.
*   **Business Goal:** To establish a foundational, extensible platform for various voice-based AI agentic workflows.
*   **Technical Goal:** To build a robust, real-time, event-driven architecture capable of handling streaming audio, AI processing, and asynchronous data persistence.

## 3. Scope

### In Scope (MVP)
*   **Real-time Conversation:** A single, continuous, streaming conversation between the user and the AI interviewer.
*   **User Input:** Users can provide a Job Description (JD), their resume, and a company name.
*   **AI Interviewer Agent:** A single LLM-powered agent to generate questions and tag user responses.
*   **Speech-to-Text Service:** An accurate, low-latency speech transcription service (exploring OpenAI's Whisper).
*   **Backend Service:** A Java/Spring Boot application using Spring AI.
*   **Frontend:** A simple React-based UI for the session and final report.
*   **Data Persistence:** Asynchronously persist conversation data to a PostgreSQL database via EDA.
*   **Single-Session Report:** A post-interview report summarizing user performance.

### Out of Scope (Future Enhancements)
*   Multi-session historical dashboard.
*   Chaining multiple AI agents.
*   A feature for human coaches to review or add feedback.
*   Multi-language support or video analysis.

## 4. User Personas

*   **Primary Persona: The Job Seeker**
    *   **Description:** An individual in the software, IT, or non-tech sectors preparing for job interviews.
    *   **Needs:** A safe practice environment, realistic questions, immediate objective feedback, and specific improvement pointers.

*   **Secondary Persona: The Developer (Internal)**
    *   **Description:** A developer using the SpeechAI platform as a starting point for other voice-based AI applications.
    *   **Needs:** A well-structured codebase, clear documentation, and a reliable speech service.

## 5. Functional Requirements (MVP)

### 5.1. User Session Management (Must-Have)
*   The user can start and end an interview session.
*   A session will have a fixed duration (e.g., 30 minutes).
*   The system shall capture the user's resume, a job description, and a company name.

### 5.2. Real-time Conversation Flow (Must-Have)
*   The system must capture streaming audio from the user's microphone.
*   The audio must be transcribed in real-time with low latency.
*   The AI agent must receive the transcribed text and generate a conversational response.
*   The agent can provide hints or rephrase questions if the user is stuck.

### 5.3. AI-Powered Analysis & Tagging (Must-Have)
*   The AI agent must initialize its context using the provided resume, JD, and company name.
*   After each user response, the agent must generate a JSON object containing the *next question* and the *analysis of the user's previous answer*.
*   This analysis will include tags such as `questionCategory`, `answerRating`, `comments`, and `softSkillRating`.

### 5.4. Data Persistence (Must-Have)
*   Every tagged output from the LLM must be published as an event.
*   A service will consume these events and persist the data to a PostgreSQL database.
*   The schema will include tables for `InterviewSessions`, `Questions`, `Responses`, and `Tags`.

### 5.5. Post-Session Reporting (Should-Have)
*   At the end of the session, the system will generate a final report from the session's data.
*   The report will provide an overall performance summary, analytics, and actionable tips.
*   The report will be displayed to the user on the React frontend.

## 6. Non-Functional Requirements

*   **Performance:** End-to-end latency (user speaks to AI responds) must be under 3 seconds to feel conversational.
*   **Scalability:** The initial deployment should support up to 100 concurrent users.
*   **Reliability:** The system must have >99% uptime for all core services. Error handling must be robust.
*   **Security:** All user data (resumes, PII, recordings) must be encrypted at rest and in transit.

## 7. Data Privacy & Compliance

*   The system must be designed in accordance with GDPR and CCPA principles.
*   A clear privacy policy must be presented to the user, explaining what data is collected and how it is used.
*   Users must have a mechanism to request the deletion of their data.

## 8. User Journey

1.  **Start:** User navigates to the web app and clicks "Start Mock Interview."
2.  **Consent:** User agrees to the privacy policy and microphone access.
3.  **Input:** User uploads their resume, pastes a job description, and enters a company name.
4.  **Interview:** The AI greets the user and a real-time, back-and-forth conversation begins.
5.  **Completion:** The session ends automatically at 30 minutes or when the user manually stops it.
6.  **Report Generation:** The system processes the session data.
7.  **Review:** The user is immediately presented with a detailed performance report.

## 9. Success Metrics

*   **Transcription Accuracy:** Word Error Rate (WER) < 5%.
*   **User Satisfaction:** Post-session survey rating for "Helpfulness of Feedback" > 4.0/5.0.
*   **Session Completion Rate:** >70% of users complete the full 30-minute session.
*   **Task Success Rate:** >99% of completed sessions successfully generate a report.

## 10. Technology & Infrastructure

*   **Frontend:** React
*   **Backend:** Java, Spring Boot, Spring AI
*   **Database:** PostgreSQL
*   **Speech-to-Text:** Offline Whisper model (via a potential Python/C++ microservice).
*   **Messaging:** An event bus/message queue (e.g., RabbitMQ, Kafka) for the EDA.
*   **Hosting Environment:** To be deployed on a cloud platform (e.g., AWS, GCP, Azure). Services to be containerized using Docker.

## 11. Testing & Deployment

*   **Testing:**
    *   **Unit Tests:** For all backend business logic.
    *   **Integration Tests:** For the interaction between services (e.g., Backend <-> Database, Backend <-> Speech Service).
    *   **End-to-End (E2E) Tests:** To simulate the full user journey.
*   **Deployment:** A CI/CD pipeline will be established for automated builds, testing, and deployment.

## 12. Milestones & Timeline (High-Level)

*   **Phase 1 (Weeks 1-2): Speech Service Proof-of-Concept.**
    *   Goal: Set up and test the Whisper model. Achieve real-time transcription with target accuracy and latency. This is the highest technical risk.
*   **Phase 2 (Weeks 3-5): Backend & Agent Development.**
    *   Goal: Build the Spring Boot application, the data persistence layer, and the core AI interviewer agent logic.
*   **Phase 3 (Weeks 6-7): Frontend Integration & Reporting.**
    *   Goal: Develop the React frontend, connect it to the backend, and build the final report view.
*   **Phase 4 (Week 8): E2E Testing & MVP Launch.**
    *   Goal: Conduct comprehensive testing and deploy the MVP for initial user feedback.

## 13. Open Questions & Assumptions

*   **Key Technical Risk:** The assumption that the LLM can reliably generate a structured JSON analysis of the user's previous answer while simultaneously formulating the next conversational question is high-risk and requires a dedicated proof-of-concept.
*   **Assumption:** A suitable offline model of Whisper can be integrated with the Java backend, potentially through a Python/C++ microservice.
*   **Open Question:** What is the most effective and cost-efficient way to host the speech-to-text model?
*   **Open Question:** What specific events and data contracts will be used in the Event-Driven Architecture?

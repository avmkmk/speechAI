
# Product Requirements Document: SpeechAI - The Mock Interview Coach

## 1. Overview

**SpeechAI** is a real-time, AI-powered mock interview platform designed to help job candidates improve their interviewing skills. The platform simulates a realistic interview experience where an AI agent, acting as a hiring manager, asks relevant questions based on the user's resume, the job description, and the target company.

The core of the product lies in its ability to provide instant, detailed feedback. During the conversation, the system transcribes the user's speech in real-time and the AI agent tags its own questions and the user's responses with analytical data, including answer quality, technical relevance, and soft skills assessment. This data is persisted asynchronously and used to generate a comprehensive post-interview performance report, providing users with actionable insights for improvement.

The initial product (MVP) will focus on delivering a seamless, single-session mock interview experience, with a robust speech-to-text service at its heart.

## 2. Goals and Objectives

*   **Product Goal:** To provide job seekers with a realistic and effective tool to practice for interviews and receive immediate, actionable feedback.
*   **Business Goal:** To establish a foundational, extensible platform for various voice-based AI agentic workflows, starting with the mock interview use case.
*   **Technical Goal:** To build a robust, real-time, event-driven architecture capable of handling streaming audio, AI processing, and asynchronous data persistence.

## 3. Scope

### In Scope (MVP)

*   **Real-time Conversation:** A single, continuous, streaming conversation between the user and the AI interviewer.
*   **User Input:** Users can provide a Job Description (JD), their resume, and a company name to contextualize the interview.
*   **AI Interviewer Agent:** A single LLM-powered agent responsible for:
    *   Analyzing user inputs (JD, resume) to generate relevant interview questions.
    *   Conducting the interview in a conversational, real-time manner.
    *   Tagging its questions and the user's responses with analytical data (e.g., category, rating, comments).
*   **Speech-to-Text Service:** An accurate, low-latency speech transcription service (exploring OpenAI's Whisper offline model).
*   **Backend Service:** A Java/Spring Boot application using Spring AI to manage the agentic logic.
*   **Frontend:** A simple React-based UI to handle the user session, input collection, and display of the final report.
*   **Data Persistence:** Asynchronously persist conversation data (questions, responses, tags, timestamps, session ID) to a PostgreSQL database via an Event-Driven Architecture (EDA).
*   **Single-Session Report:** A post-interview report summarizing the user's performance based on the tagged conversation data.

### Out of Scope (Future Enhancements)

*   **Multi-session Dashboard:** A historical dashboard showing user progress, rating history, and trends over multiple interviews.
*   **Agent Chaining:** The ability to chain multiple AI agents (e.g., Interviewer -> Report Writer -> Career Coach).
*   **Human-in-the-Loop (HITL) for Coaches:** A feature for human coaches to review, override, or add to the AI's feedback.
*   **Multi-language Support.**
*   **Video Analysis** (body language, eye contact).

## 4. User Personas

*   **Primary Persona: The Job Seeker**
    *   **Description:** An individual actively applying for jobs in the software, IT, or non-tech sectors. They want to practice their interviewing skills to feel more confident and perform better in real interviews.
    *   **Needs:**
        *   A safe, low-pressure environment to practice.
        *   Realistic questions tailored to the jobs they are applying for.
        *   Immediate, objective feedback on their performance.
        *   Specific pointers on where and how to improve.

*   **Secondary Persona: The Developer (Internal)**
    *   **Description:** A developer using the SpeechAI platform as a starting point to build other voice-based AI applications.
    *   **Needs:**
        *   A well-structured, modular, and extensible codebase.
        *   Clear documentation for the agentic workflow and data models.
        *   A reliable and accurate speech service.

## 5. Functional Requirements

### 5.1. User Session Management
*   The user can start and end an interview session.
*   A session will have a fixed duration (e.g., 30 minutes).
*   The system will capture the user's resume, a job description, and a company name at the beginning of the session.

### 5.2. Real-time Speech-to-Text
*   The system must capture audio from the user's microphone via the React frontend.
*   The audio must be streamed to the backend for real-time transcription.
*   The transcription service must have low latency and high accuracy (target: >95% word accuracy).
*   The offline Whisper model will be the primary candidate for this service.

### 5.3. AI Interviewer Agent
*   The agent must initialize its context using the provided resume, JD, and company name.
*   The agent must generate and ask relevant interview questions in a conversational flow.
*   The agent can provide hints or rephrase questions if the user is stuck.
*   After the user responds, the agent must generate a new JSON object containing the *next question* and the *analysis of the user's previous answer*. This analysis will include tags such as:
    *   `questionCategory`: (e.g., "Technical -> Java -> Arrays")
    *   `answerRating`: (e.g., "5/10")
    *   `comments`: (e.g., "Took a long time to respond, answer was not complete.")
    *   `softSkillRating`: (e.g., "6/10")

### 5.4. Data Persistence (Event-Driven)
*   Every tagged output from the LLM must be published as an event.
*   A separate service will consume these events and persist the data to a PostgreSQL database.
*   The database schema will include tables for `InterviewSessions`, `Questions`, `Responses`, and `Tags`.

### 5.5. Post-Session Reporting
*   At the end of the session, the system will query the database for all data related to that `interviewSessionID`.
*   A final report will be generated, providing an overall performance summary, analytics, and actionable tips for improvement.
*   The report will be displayed to the user on the React frontend.

## 6. Non-Functional Requirements

*   **Performance:** The end-to-end latency from the user speaking to the AI responding should be low enough to feel like a natural conversation.
*   **Scalability:** The architecture should be able to handle multiple concurrent interview sessions. The EDA approach will support this.
*   **Reliability:** The system, especially the speech service and AI agent, must be robust and handle potential errors gracefully.
*   **Security:** User data (resumes, conversations) must be handled securely.

## 7. User Journey

1.  **Start:** The user navigates to the SpeechAI web application and clicks "Start Mock Interview."
2.  **Input:** The user uploads their resume, pastes a job description, and enters a company name.
3.  **Interview:** The AI Interviewer greets the user and begins asking questions. The user responds verbally. This continues in a back-and-forth conversational manner for the duration of the session.
4.  **Completion:** The session ends when the timer runs out or the user chooses to end it.
5.  **Report:** The user is immediately presented with a detailed performance report on the screen.

## 8. Success Metrics

*   **Transcription Accuracy:** Word Error Rate (WER) of the speech-to-text service should be below 5%.
*   **User Satisfaction:** A simple post-session survey where users rate the helpfulness of the feedback on a scale of 1-5. Target score > 4.0.
*   **Session Completion Rate:** Percentage of users who complete the full 30-minute session. Target > 70%.
*   **Task Success Rate:** The system successfully generates a final report for >99% of completed sessions.

## 9. Open Questions & Assumptions

*   **Assumption:** A suitable offline model of Whisper can be integrated with the Java backend, potentially through a Python/C++ microservice if needed.
*   **Assumption:** The LLM is capable of providing the detailed, structured JSON output for tagging in a single pass while maintaining a conversational flow. This may require significant prompt engineering.
*   **Open Question:** What is the most effective and cost-efficient way to host the speech-to-text model?
*   **Open Question:** What specific events and data contracts will be used in the Event-Driven Architecture? This needs to be defined.

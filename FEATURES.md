
# SpeechAI: MVP Features

## Summary

This document outlines the features for the Minimum Viable Product (MVP) of the SpeechAI platform.

*   **Total Features:** 16
*   **Must-Have:** 14
*   **Should-Have:** 2

---

## Category: User & Session Management

### F1: Start and End Session
*   **ID:** F1
*   **Priority:** Must-Have
*   **Complexity:** Low
*   **Description:** The user must be able to manually start a new interview session and end an in-progress session.
*   **Acceptance Criteria:**
    1.  A "Start Interview" button is present and initiates a new session.
    2.  An "End Interview" button is present during a session and terminates it.
    3.  A new `InterviewSessionID` is created when a session starts.

### F2: Session Timer
*   **ID:** F2
*   **Priority:** Must-Have
*   **Complexity:** Low
*   **Description:** A 30-minute timer will start when a session begins and automatically end the session when the time is up.
*   **Acceptance Criteria:**
    1.  A timer is displayed on the UI when the session starts.
    2.  The timer counts down from 30:00.
    3.  The session automatically terminates and proceeds to the reporting step when the timer reaches 00:00.

### F3: Context Document Upload
*   **ID:** F3
*   **Priority:** Must-Have
*   **Complexity:** Medium
*   **Description:** The user must be able to provide their resume, a job description, and a company name to give context to the AI interviewer.
*   **Acceptance Criteria:**
    1.  The UI provides fields for the user to upload a resume file (e.g., PDF, DOCX).
    2.  The UI provides a text area for the user to paste a job description.
    3.  The UI provides a text input for the company name.
    4.  This data is successfully sent to the backend when the session starts.

### F4: Privacy and Consent
*   **ID:** F4
*   **Priority:** Must-Have
*   **Complexity:** Low
*   **Description:** Before the first session, the user must agree to a privacy policy and grant the application access to their microphone.
*   **Acceptance Criteria:**
    1.  A privacy policy is displayed to the user.
    2.  The application prompts for microphone access.
    3.  The interview session does not begin until the user accepts the policy and grants microphone permission.

---

## Category: Core Interview Experience

### F5: Streaming Audio Capture
*   **ID:** F5
*   **Priority:** Must-Have
*   **Complexity:** Medium
*   **Description:** The frontend application must capture audio from the user's microphone and stream it to the backend in real-time.
*   **Acceptance Criteria:**
    1.  The React application captures microphone audio when a session is active.
    2.  The audio is sent to the backend over a persistent connection (e.g., WebSockets).
    3.  Audio capture stops when the session ends.

### F6: Real-time Transcription Service
*   **ID:** F6
*   **Priority:** Must-Have
*   **Complexity:** High
*   **Description:** A dedicated service that receives the audio stream and transcribes it into text with low latency and high accuracy. This is a major technical risk.
*   **Acceptance Criteria:**
    1.  The service can receive a real-time audio stream.
    2.  It uses the Whisper model to transcribe the audio.
    3.  The Word Error Rate (WER) is below 5% in tests.
    4.  The transcription text is available to the backend services within 1 second of the user finishing a sentence.

### F7: Conversational AI Response
*   **ID:** F7
*   **Priority:** Must-Have
*   **Complexity:** Medium
*   **Description:** The AI Interviewer agent must generate conversational responses and questions based on the transcribed user input.
*   **Acceptance Criteria:**
    1.  The agent's response is contextually relevant to the user's answer.
    2.  The agent can provide a hint if the user's response is "I don't know" or they are silent.
    3.  The agent's responses are natural and avoid repetitive phrasing.

---

## Category: AI & Data Backend

### F8: AI Context Initialization
*   **ID:** F8
*   **Priority:** Must-Have
*   **Complexity:** Medium
*   **Description:** The AI agent must use the resume, JD, and company name to create a tailored interview plan and persona.
*   **Acceptance Criteria:**
    1.  The initial prompt to the LLM includes the content from the user's uploaded documents.
    2.  The first question asked by the AI is relevant to the provided context.
    3.  The agent determines the categories of questions to ask (e.g., Java, Behavioral, System Design) based on the context.

### F9: Real-time Analysis & Tagging
*   **ID:** F9
*   **Priority:** Must-Have
*   **Complexity:** High
*   **Description:** After each user response, the AI agent must generate a structured JSON object containing the next question and a detailed analysis of the user's last answer.
*   **Acceptance Criteria:**
    1.  The LLM call returns a valid JSON object.
    2.  The JSON contains a field for the `next_question` (string).
    3.  The JSON contains a field for `analysis` (object) with keys like `questionCategory`, `answerRating`, `comments`, and `softSkillRating`.
    4.  This process does not add more than 2 seconds to the AI's response time.

### F10: Asynchronous Event Publishing
*   **ID:** F10
*   **Priority:** Must-Have
*   **Complexity:** Medium
*   **Description:** The main backend service must publish an event for every analysis JSON object generated by the AI.
*   **Acceptance Criteria:**
    1.  An event is successfully published to the message bus (e.g., RabbitMQ, Kafka) after each turn of the conversation.
    2.  The event payload contains the full analysis JSON and the `InterviewSessionID`.
    3.  The publishing process is non-blocking and does not add significant latency to the conversational loop.

### F11: Event-Driven Database Persistence
*   **ID:** F11
*   **Priority:** Must-Have
*   **Complexity:** Medium
*   **Description:** A separate consumer service must listen for analysis events and save the data to the PostgreSQL database.
*   **Acceptance Criteria:**
    1.  The consumer service correctly parses the event payload.
    2.  The data is saved to the correct tables (`Questions`, `Responses`, `Tags`) with the corresponding `InterviewSessionID`.
    3.  The service can handle and log any database errors gracefully.

### F12: Database Schema
*   **ID:** F12
*   **Priority:** Must-Have
*   **Complexity:** Low
*   **Description:** The PostgreSQL database must be set up with the required schema to store session and analysis data.
*   **Acceptance Criteria:**
    1.  The database contains tables like `InterviewSessions`, `Questions`, `Responses`, `Tags`.
    2.  Relationships between tables (e.g., via `InterviewSessionID`) are correctly defined.

### F13: Data Deletion Endpoint
*   **ID:** F13
*   **Priority:** Must-Have
*   **Complexity:** Low
*   **Description:** An API endpoint must be available for users to request the deletion of their personal data, in compliance with privacy regulations.
*   **Acceptance Criteria:**
    1.  A `DELETE /api/user/me` endpoint is created.
    2.  When called, it removes all data associated with the authenticated user from the database.

---

## Category: Reporting

### F14: Report Data Aggregation
*   **ID:** F14
*   **Priority:** Should-Have
*   **Complexity:** Medium
*   **Description:** At the end of a session, the backend must query the database and aggregate all analysis data for that session.
*   **Acceptance Criteria:**
    1.  The system can retrieve all questions, responses, and tags for a given `InterviewSessionID`.
    2.  The data is processed to calculate overall scores and identify key strengths and weaknesses.

### F15: Report Generation
*   **ID:** F15
*   **Priority:** Should-Have
*   **Complexity:** Medium
*   **Description:** The backend will compile the aggregated data into a structured report format (e.g., JSON) to be sent to the frontend.
*   **Acceptance Criteria:**
    1.  The report includes an overall performance score.
    2.  It lists key areas for improvement with actionable tips.
    3.  It provides a breakdown of performance by question category.

### F16: Report Display
*   **ID:** F16
*   **Priority:** Should-Have
*   **Complexity:** Medium
*   **Description:** The frontend will receive the report data and display it to the user in a clear, easy-to-understand format.
*   **Acceptance Criteria:**
    1.  The report is displayed automatically after the session ends.
    2.  The UI uses charts or graphs to visualize performance metrics.
    3.  The user can easily navigate through different sections of the report.

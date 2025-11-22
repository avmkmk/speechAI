
# RFC-001: Speech-to-Text Service Proof-of-Concept

## 1. Summary

This RFC covers the design and implementation of a standalone Speech-to-Text (STT) microservice. The primary goal is to create a proof-of-concept (PoC) that validates our ability to perform real-time, low-latency, and high-accuracy audio transcription using the OpenAI Whisper model. This service is the highest technical risk in the project and is critical for the conversational nature of the application.

## 2. Features Addressed

*   **F6: Real-time Transcription Service:** A dedicated service that receives an audio stream and transcribes it into text with low latency and high accuracy.

## 3. Technical Approach

*   **Microservice Architecture:** The STT service will be built as a completely independent microservice, separate from the main Java backend. This allows for independent scaling, deployment, and technology choices.
*   **Technology:** Given that the most mature libraries for Whisper are in Python, this service will be developed in **Python** using a web framework like **FastAPI**.
*   **Communication:** The service will expose a **WebSocket** endpoint to accept streaming audio data. The main backend will connect to this endpoint as a client.
*   **Model:** The service will use an offline version of the **OpenAI Whisper model**. The specific model size (e.g., tiny, base, small) will be chosen to balance accuracy and performance. The "base" model is the initial target.
*   **Containerization:** The service will be fully containerized using Docker for portability and consistent deployment.

## 4. API Contract

The service will expose a single WebSocket endpoint.

*   **Endpoint:** `ws://speech-service:8000/api/v1/transcribe`

*   **Client-to-Server Communication:**
    *   The client (main backend) will send a stream of raw audio chunks (e.g., PCM 16-bit mono at 16kHz).
    *   The audio format will be standardized and agreed upon before implementation.

*   **Server-to-Client Communication:**
    *   As the service transcribes the audio, it will send back JSON messages containing the transcribed text.
    *   To manage the real-time nature, the service will send back partial transcriptions as the user speaks and a final, more accurate transcription after a pause.
    *   **Message Format:**
        ```json
        {
          "text": "This is the transcribed text...",
          "is_final": false
        }
        ```
        ```json
        {
          "text": "This is the final, corrected transcribed text for the utterance.",
          "is_final": true
        }
        ```

## 5. Acceptance Criteria

*   The service must be a standalone, containerized application.
*   It must expose a WebSocket endpoint for streaming audio.
*   It must use an offline Whisper model for transcription.
*   **Performance:** The end-to-end latency for a final transcript (from audio chunk received to `is_final: true` message sent) must be **under 1 second** on average.
*   **Accuracy:** The Word Error Rate (WER) must be **below 5%** on a standardized test dataset.
*   The service must handle connection errors and client disconnections gracefully.

## 6. Implementation Considerations

*   **Model Loading:** The Whisper model should be loaded into memory on service startup to avoid long delays on the first transcription request.
*   **Hardware:** The resource requirements (CPU/GPU, RAM) for the chosen Whisper model need to be determined and provisioned for in the deployment environment. A GPU is highly recommended for acceptable performance.
*   **Scalability:** The service should be designed to be stateless if possible, allowing for horizontal scaling (running multiple instances) if needed in the future.
*   **Testing:** A suite of tests will be required, including sending pre-recorded audio files to the service and asserting the accuracy and latency of the transcription.

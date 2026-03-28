# Software Engineering Specifications: AirCord

## 1. Project Overview
AirCord is a real-time, AI-native community platform. It provides persistent chat, voice, and media sharing, enhanced by integrated AI agents and automated intelligent features.

## 2. System Architecture
AirCord follows a modern, distributed architecture to handle real-time communication and intensive AI workloads.

### 2.1 Frontend
*   **Web/Desktop:** React (TypeScript) with Tailwind CSS for a responsive, modern UI. Electron for desktop packaging.
*   **State Management:** Redux Toolkit or TanStack Query for caching and global state.
*   **Real-time:** Socket.io client for bi-directional communication.

### 2.2 Backend
*   **API Server:** Node.js (Express or NestJS) for RESTful endpoints and business logic.
*   **Real-time Engine:** WebSocket (Socket.io) server for instant message delivery and presence.
*   **AI Integration Layer:** A dedicated microservice (Python/FastAPI) to interface with LLMs (OpenAI, Anthropic, or local models). It handles summarization, categorization, and persona logic.
*   **Media Server:** WebRTC (e.g., LiveKit or Mediasoup) for low-latency voice and video.

### 2.3 Data Storage
*   **Relational Database:** PostgreSQL for structured data (Users, Servers, Channels, Permissions).
*   **NoSQL/Document Store:** MongoDB or specialized time-series DB for message history (optimized for rapid writes and retrieval).
*   **Vector Database:** Pinecone or Weaviate for AI persona long-term memory and semantic search.
*   **Cache:** Redis for session management, presence data, and AI task queuing.

## 3. Data Models

### 3.1 User
*   `id`: UUID
*   `username`: String
*   `email`: String
*   `avatar_url`: String
*   `is_ai`: Boolean (flag to distinguish AI agents from humans)
*   `settings`: JSON (theme, notification preferences)

### 3.2 Server (Guild)
*   `id`: UUID
*   `name`: String
*   `owner_id`: UUID
*   `icon_url`: String
*   `members`: List[Member]

### 3.3 Channel
*   `id`: UUID
*   `server_id`: UUID
*   `name`: String
*   `type`: Enum (TEXT, VOICE, AI_WORKSPACE)
*   `topic`: String

### 3.4 Message
*   `id`: UUID
*   `channel_id`: UUID
*   `author_id`: UUID
*   `content`: Text
*   `timestamp`: DateTime
*   `attachments`: List[URL]
*   `ai_metadata`: JSON (sentiment score, categorization tags)

### 3.5 AI Persona
*   `id`: UUID
*   `server_id`: UUID (scope)
*   `name`: String
*   `role_instruction`: Text (System Prompt)
*   `capabilities`: List[String] (e.g., ["coding", "moderation", "summarization"])
*   `memory_index`: UUID (Pointer to vector DB namespace)

## 4. Functional Requirements

### 4.1 Real-time Messaging
*   Users must be able to send and receive text messages with < 100ms latency.
*   Support for message editing, deletion, and reactions.
*   Rich media support (images, videos, files).

### 4.2 AI-Enhanced Features
*   **Smart Categorization:** The AI service must tag messages with relevant topics (e.g., #bug-report, #feature-request) automatically.
*   **Live Summarization:** A "Catch Up" button in each channel that triggers an LLM request to summarize the last N messages since the user's last seen timestamp.
*   **Proactive Moderation:** AI checks messages against community rules and can auto-hide or flag content for human review.

### 4.3 AI Personas
*   AI Personas must appear in the member list with a specific "AI" badge.
*   Users can @mention AI personas to trigger responses.
*   AI personas can have "proactive" modes where they join discussions based on keywords or context.

## 5. Non-Functional Requirements
*   **Scalability:** The system should support horizontal scaling of both the API and WebSocket layers.
*   **Latency:** AI responses should stream to the client to minimize perceived wait time.
*   **Security:** JWT-based authentication. End-to-end encryption for private DMs (future).
*   **Availability:** 99.9% uptime for core messaging services.

## 6. API Design (High-level)

### REST Endpoints
*   `POST /auth/register|login`
*   `GET /servers/:id/channels`
*   `POST /channels/:id/messages`
*   `GET /channels/:id/summarize` (Triggers AI summarization)
*   `POST /servers/:id/personas` (Create a new AI agent)

### WebSocket Events
*   `msg_send`: Client sends a message.
*   `msg_receive`: Server broadcasts a message.
*   `ai_typing`: Server indicates an AI agent is generating a response.
*   `user_presence`: Updates online/offline status.

## 7. Recommended Tech Stack
*   **Languages:** TypeScript (Frontend/Backend), Python (AI Layer).
*   **Frameworks:** React, NestJS, FastAPI.
*   **AI Models:** GPT-4o for complex reasoning, Llama 3 for local/cost-efficient tasks.
*   **Infrastructure:** AWS or GCP with Kubernetes (EKS/GKE) for orchestration.

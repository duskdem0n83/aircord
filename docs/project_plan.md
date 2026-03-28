# AirCord Project Plan & Agile Backlog

This document outlines the strategic execution plan for AirCord, designed for a team of 5-8 senior developers.

---

## 1. Epics

### [EPIC-01] Core Infrastructure & Identity
Establishing the foundation: Authentication, Server/Channel management, and the baseline API architecture.
*   **Focus:** Security, Data Integrity, Scalability.

### [EPIC-02] Real-time Messaging Engine
The "heartbeat" of AirCord. Low-latency bi-directional communication.
*   **Focus:** Latency (<100ms), Reliability, Message Persistence.

### [EPIC-03] AI Integration Service (The Brain)
Development of the Python/FastAPI microservice for LLM orchestration.
*   **Focus:** Async processing, Token management, Model flexibility.

### [EPIC-04] Intelligent Channel Features
Implementing Smart Categorization, Summarization, and Proactive Moderation.
*   **Focus:** UX utility, AI Accuracy.

### [EPIC-05] AI Personas & Persistent Memory
Creating AI agents as first-class citizens with long-term memory via Vector DBs.
*   **Focus:** Contextual awareness, Persona consistency.

### [EPIC-06] High-Fidelity Voice & Media
Real-time voice channels and media sharing capabilities.
*   **Focus:** WebRTC stability, Bandwidth optimization.

---

## 2. User Stories & Acceptance Tests (User Tests)

### EPIC-01: Core Infrastructure
*   **User Story [US-1.1]:** As a user, I want to create an account and log in securely so that my data is protected.
    *   **User Test [UT-1.1.1]:** Verify JWT is issued on successful login.
    *   **User Test [UT-1.1.2]:** Verify password hashing (Argon2/bcrypt) in PostgreSQL.
*   **User Story [US-1.2]:** As a server owner, I want to create channels and manage roles so that I can organize my community.
    *   **User Test [UT-1.2.1]:** Verify RBAC prevents non-admins from creating channels.

### EPIC-02: Real-time Messaging
*   **User Story [US-2.1]:** As a user, I want to send a message and see it appear instantly for others.
    *   **User Test [UT-2.1.1]:** Measure end-to-end latency; must be < 100ms on 4G/Broadband.
    *   **User Test [UT-2.1.2]:** Verify message persistence in MongoDB after WebSocket broadcast.

### EPIC-04: Intelligent Features
*   **User Story [US-4.1]:** As a busy user, I want a summary of missed messages so I can catch up quickly.
    *   **User Test [UT-4.1.1]:** Click "Catch Up" and verify the summary accurately reflects the last 50 missed messages.
    *   **User Test [UT-4.1.2]:** Verify the summary is generated in < 3 seconds.

### EPIC-05: AI Personas
*   **User Story [US-5.1]:** As a user, I want to @mention an AI Persona to get expert help in a specific topic.
    *   **User Test [UT-5.1.1]:** Mention @CodingAssistant and verify it responds with valid code snippets.
    *   **User Test [UT-5.1.2]:** Verify the AI response streams into the UI (word-by-word) for better UX.

---

## 3. Sprint Backlog (Sprint 1: Foundation)

**Goal:** Establish a working "Walking Skeleton" (Auth + Basic Messaging + AI Layer Hello World).

| Task ID | Description | Assigned To | Est. (Story Points) |
| :--- | :--- | :--- | :--- |
| **TSK-101** | Setup NestJS Backend Boilerplate & PostgreSQL Schema | Dev A (Senior BE) | 5 |
| **TSK-102** | Implement JWT Auth & User Service | Dev B (Senior BE) | 3 |
| **TSK-103** | Setup React + Vite + Tailwind + Redux Toolkit Foundation | Dev C (Senior FE) | 5 |
| **TSK-104** | Implement Socket.io Server & Basic Message Broadcast | Dev D (Senior BE/Real-time) | 8 |
| **TSK-105** | Setup Python FastAPI service with OpenAI/Anthropic integration | Dev E (AI/Data Eng) | 8 |
| **TSK-106** | Create shared UI components (Sidebar, MessageList, Input) | Dev F (Senior FE) | 5 |
| **TSK-107** | DevOps: Dockerize services & Setup CI/CD pipeline | Dev G (SRE/DevOps) | 5 |

---

## 4. Engineering Standards for the Team
*   **Testing:** 80% minimum code coverage for business logic. Integration tests for all WebSocket events.
*   **PR Review:** Minimum 2 approvals from senior peers. Focus on architectural alignment and edge-case handling.
*   **AI Budgeting:** Implement token usage tracking and rate-limiting from Day 1.
*   **Documentation:** All API endpoints must be documented via Swagger/OpenAPI.

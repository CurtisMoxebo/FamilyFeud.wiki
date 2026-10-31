# Family Feud Online

Welcome to the engineering documentation and system specification for the **Family Feud Online** multiplayer web platform.

This platform faithfully brings the classic TV game show experience to web browsers, supporting dual-display architecture (Host TV display vs. Player mobile controllers), real-time synchronized gameplay via WebSockets, AI-powered question and scoring generation via Google Gemini, and automated host Text-to-Speech (TTS).

---

## 🧭 Navigation

### [1. Product & Requirements](1-Product-and-Requirements)
* [1.1 Project Vision & Scope](1-Product-and-Requirements#11-project-vision--scope)
* [1.2 User Personas & User Journeys](1-Product-and-Requirements#12-user-personas--user-journeys)
* [1.3 Game Rules: Fast Money Mode](1-Product-and-Requirements#13-game-rules-fast-money-mode)
* [1.4 Game Rules: Main Game Mode](1-Product-and-Requirements#14-game-rules-main-game-mode)

### [2. Architecture & System Design](2-Architecture-and-System-Design)
* [2.1 High-Level System Architecture](2-Architecture-and-System-Design#21-high-level-system-architecture)
* [2.2 Code-First Database Design & Prisma Schema](2-Architecture-and-System-Design#22-code-first-database-design--prisma-schema)
* [2.3 Real-Time State Machine & Synchronization](2-Architecture-and-System-Design#23-real-time-state-machine--synchronization)
* [2.4 Google Gemini AI Integration Specification](2-Architecture-and-System-Design#24-google-gemini-ai-integration-specification)

### [3. UI/UX Specifications & Wireframes](3-UI-UX-Specifications-and-Wireframes)
* [3.1 Host Display Wireframes & Flow](3-UI-UX-Specifications-and-Wireframes#31-host-display-wireframes--flow)
* [3.2 Player Display Wireframes & Flow](3-UI-UX-Specifications-and-Wireframes#32-player-display-wireframes--flow)
* [3.3 Audio Effects & TTS Engine Specification](3-UI-UX-Specifications-and-Wireframes#33-audio-effects--tts-engine-specification)

### [4. Interface Protocols & Specifications](4-Interface-Protocols-and-Specifications)
* [4.1 REST API Endpoints Specification](4-Interface-Protocols-and-Specifications#41-rest-api-endpoints-specification)
* [4.2 WebSocket Events Catalog & Payloads](4-Interface-Protocols-and-Specifications#42-websocket-events-catalog--payloads)

### [5. Development & Deployment Guide](5-Development-and-Deployment-Guide)
* [5.1 Local Development Setup](5-Development-and-Deployment-Guide#51-local-development-setup)
* [5.2 Environment Variables & Deployment](5-Development-and-Deployment-Guide#52-environment-variables--deployment)

---

## 🛠️ Technology Stack Summary

- **Frontend**: React 18, TypeScript, Tailwind CSS, Lucide Icons, Socket.io-client, Canvas Confetti.
- **Backend**: Node.js, Express, TypeScript, Socket.io, `@google/genai` (Google Gemini SDK).
- **Database & ORM**: MySQL 8.0 with Prisma ORM (Code-First schema and versioned migrations).
- **AI Engine**: Google Gemini API (`gemini-2.0-flash` or `gemini-1.5-flash`) for survey generation and fuzzy semantic answer validation.
- **Audio & Speech**: Browser Native Web Speech API (`window.speechSynthesis`) + Web Audio API sound synthesizer.

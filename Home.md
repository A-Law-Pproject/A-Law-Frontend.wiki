# A-Law Frontend Wiki

> AI-powered lease contract analysis service — Frontend development documentation

---

## Table of Contents

| Page | Description |
|------|-------------|
| [🖼️ Demo](Demo) | Screenshots and live demo |
| [🚀 Getting Started](Getting-Started) | Environment setup and how to run the project |
| [🏗️ Project Structure](Project-Structure) | Directory layout and file descriptions |
| [🔄 User Flow](User-Flow) | Screen transition flows by user scenario |
| [🧩 Components](Components) | Key component descriptions and props |
| [🌐 API Reference](API-Reference) | API endpoints, request/response specs |
| [🔐 Authentication](Authentication) | Kakao OAuth2 login flow |
| [🎙️ Voice Recording](Voice-Recording) | Voice recording feature and state management |

---

## Project Overview

**A-Law** is a mobile web application that allows users to photograph or upload a lease contract image and have it automatically analyzed by AI — helping everyday users understand complex contract terms.

### Core Features

- **Contract Scan & OCR** — Camera capture or album image upload
- **AI Analysis** — Real-time streaming summary and risk clause analysis via SSE
- **Plain Language Explanation** — Drag to select a clause and get an AI-simplified explanation
- **Chatbot Consultation** — Real-time AI Q&A about contract contents
- **Voice Recording** — Record contract-related conversations and link them to contracts
- **Contract Management** — List view with filtering, sorting, and bookmarks

### Tech Stack

| Category | Technology |
|----------|------------|
| Framework | React 19 + TypeScript |
| Build Tool | Vite |
| Routing | React Router DOM 7 |
| State Management | Context API |
| HTTP Client | Axios |
| Animation | Framer Motion |
| Authentication | Kakao OAuth2 |
| Icons | React Icons |

# System Architecture

## 1. Project Overview

**AI ChatBot** is a multi-user conversational AI web application built with a **strictly layered backend** (Routes → Services → Storage / External LLM) and a **React single-page application** frontend.

Key architectural goals:
- **Separation of concerns:** HTTP routing, business logic, data persistence, and LLM communication live in independent modules.
- **Provider-agnostic LLM layer:** Switching between cloud providers (e.g., Groq, OpenAI) and local inference (Ollama) requires only `.env` configuration changes.
- **Swappable storage layer:** Persistence is abstracted behind a storage module interface (`mongo_store.py`), allowing the backend to switch storage engines with a single import change in `chat_service.py`.
- **Stateless cookie authentication:** JWTs stored in `HttpOnly` cookies authenticate every `/chats/*` request and isolate user data.

---

## 2. Technology Stack

- **Frontend:** React 19, Vite 6, native `fetch` API (`credentials: "include"`), CSS variables
- **Backend API:** FastAPI, Uvicorn, Pydantic v2
- **Authentication:** `PyJWT` (HS256), `bcrypt`
- **Database:** MongoDB Atlas via `pymongo`
- **LLM Client:** `httpx` calling an OpenAI-compatible `/v1/chat/completions` endpoint
- **Deployment:** Vercel (Static SPA) + Render (FastAPI Web Service)

---

## 3. High-Level Architecture

```mermaid
flowchart LR
    User["Browser (React 19 SPA on Vercel)"]
    API["FastAPI Routes (/auth, /chats)"]
    AuthSvc["users_service.py (bcrypt + PyJWT)"]
    ChatSvc["chat_service.py (Orchestration)"]
    LLMSvc["llm_service.py (httpx)"]
    Store["mongo_store.py (pymongo)"]
    Mongo[("MongoDB Atlas: users, chats, messages")]
    LLM["OpenAI-Compatible LLM API (Groq / Ollama)"]

    User <-->|"HTTPS + HttpOnly Cookie"| API
    API --> AuthSvc
    API --> ChatSvc
    AuthSvc --> Store
    ChatSvc --> Store
    ChatSvc --> LLMSvc
    Store <--> Mongo
    LLMSvc <-->|"POST /v1/chat/completions"| LLM
```

---

## 4. System Components

### 4.1 Frontend (`frontend/src/`)
- **`api/chatApi.js`:** Centralized HTTP client wrapping `fetch` with `credentials: "include"` and unified error parsing (`handleResponse`). Reads `VITE_API_URL` at build time (falling back to `http://<hostname>:8000` locally) and strips trailing slashes.
- **`App.jsx`:** Top-level application state. On mount, checks backend health (`GET /`) and current session (`GET /auth/me`), rendering either `AuthScreen` or the chat workspace (`Sidebar` + `ChatWindow`).
- **`components/AuthScreen.jsx`:** Tabbed Sign In / Create Account form and live backend connection status indicator.
- **`components/Sidebar.jsx`:** Displays user's chats, client-side search filter, two-step delete confirmation, collapsible layout, and user badge with logout.
- **`components/ChatWindow.jsx` & `MessageContent.jsx`:** Renders message history with optimistic user messages, typing indicator, starter prompts, multi-line composer, and Markdown/code-block formatting with copy buttons.

### 4.2 Backend (`backend/`)
The backend enforces a unidirectional dependency flow: **Routes → Services → Storage / LLM**. Routes never import storage directly.

- **Entrypoint (`main.py`):** Initializes the FastAPI app, configures `CORSMiddleware` (`allow_credentials=True` for `localhost:5173`, `127.0.0.1:5173`, and the Vercel origin), and mounts `auth_router` and `chat_router`.
- **Routes (`routes/`):**
  - `auth.py`: Handles `/auth/register`, `/auth/login`, `/auth/logout`, `/auth/me`, cookie management (`_set_auth_cookie`), and the reusable `get_current_user` FastAPI dependency.
  - `chat.py`: Exposes the 6 `/chats/*` endpoints, all protected via `Depends(get_current_user)` and scoped to `current_user.id`. Wraps LLM/runtime errors into `502 Bad Gateway`.
- **Schemas (`schemas/`):**
  - `users.py`: `UserCreate`, `UserLogin`, `UserOut` (auto-generates UUID `id`), and `UserInDB` (`hashed_pass`).
  - `chat.py`: `ChatCreate`, `ChatSummary`, `Chat`, `MessageCreate`, `Message`, and `SendMessageResponse`.
- **Services (`services/`):**
  - `users_service.py`: Password hashing/verification (`bcrypt`), JWT creation/decoding (`HS256`, 7-day expiry), registration (duplicate email check), and authentication.
  - `chat_service.py`: Coordinates chat creation, listing, retrieval, deletion, and the send-message pipeline (persist user message → fetch conversation history → generate AI reply → persist assistant message).
  - `llm_service.py`: Translates Pydantic `Message` objects into OpenAI-style `[{"role", "content"}]` payloads, prepends the system prompt, calls `LLM_API_URL` via `httpx.post`, and returns the assistant's reply text.
- **Storage (`storage/`):**
  - `mongo_store.py`: Connects to MongoDB Atlas using `MONGODB_URI` and `MONGODB_DB_NAME`, initializes indexes on startup, and implements user & chat CRUD with ownership filtering (`user_id`).
  - `json_store.py`: Initial local JSON storage implementation retained as a reference.

---

## 5. Database Design (MongoDB Atlas)

Database: `ai_chatbot` (configurable via `MONGODB_DB_NAME`).

| Collection | Key Fields | Indexes | Notes |
|------------|------------|---------|-------|
| `users` | `id`, `username`, `email`, `hashed_pass`, `created_at` | `id` (unique), `email` (unique) | `hashed_pass` is stripped before returning `UserOut` |
| `chats` | `id`, `user_id`, `title`, `created_at` | `id` (unique), `user_id` | Metadata only; sorted newest-first per user |
| `messages` | `id`, `chat_id`, `role`, `content`, `created_at` | `chat_id` | Stored separately from `chats`; cascade-deleted when parent chat is deleted |

---

## 6. Authentication & Security Flow

1. **Registration / Login:** `users_service` hashes passwords with `bcrypt` (random salt) and issues a signed JWT (`sub = user.id`, 7-day `exp`).
2. **Cookie Delivery:** `routes/auth.py` sets the JWT in an `HttpOnly` cookie (`access_token`) with `samesite="none"` and `secure=True` so cross-origin requests from Vercel to Render include credentials over HTTPS.
3. **Request Authorization:** Every `/chats/*` endpoint injects `current_user: UserOut = Depends(get_current_user)`, which reads the cookie, verifies the JWT signature and expiry, and loads the user from MongoDB.
4. **Data Isolation:** All queries in `mongo_store.py` filter by both `chat_id` and `user_id`, returning `404 Not Found` if a user attempts to access another user's chat.

---

## 7. Request-Response Workflows

### 7.1 Send Message Flow (`POST /chats/{chat_id}/messages`)

```mermaid
sequenceDiagram
    participant C as React Frontend
    participant R as routes/chat.py
    participant S as chat_service.py
    participant DB as mongo_store.py
    participant L as llm_service.py

    C->>R: POST /chats/{id}/messages (cookie + content)
    R->>R: get_current_user() validates JWT cookie
    R->>S: send_message(chat_id, body, user_id)
    S->>DB: get_chat(chat_id, user_id)
    DB-->>S: Chat + message history (or None -> 404)
    S->>DB: add_message(chat_id, user_msg, user_id)
    S->>L: generate_reply(history + user_msg)
    L-->>S: AI reply text
    S->>DB: add_message(chat_id, assistant_msg, user_id)
    S-->>R: SendMessageResponse(user_message, assistant_message)
    R-->>C: 201 Created (JSON)
```

---

## 8. External Dependencies

- **MongoDB Atlas:** Managed cloud MongoDB cluster (`MONGODB_URI`).
- **LLM Provider:** Any OpenAI-compatible Chat Completions API (`LLM_API_URL`, `LLM_MODEL`, `LLM_API_KEY`). Currently configured for Groq (`openai/gpt-oss-20b`), with local Ollama fallback defaults.
- **Vercel & Render:** Vercel serves the static Vite bundle; Render runs the Uvicorn/FastAPI process.

---

## 9. Future Improvements

- **Streaming Responses:** Stream LLM tokens to the frontend via Server-Sent Events (SSE) instead of waiting for full completion.
- **Account Deletion:** Add `DELETE /auth/me` with cascade deletion of the user's `chats` and `messages` documents.
- **Rate Limiting:** Protect `/auth/*` and `/chats/*/messages` endpoints from abuse.
- **Environment-Aware Cookie Flags:** Toggle `secure` / `samesite` dynamically via an `ENV` variable for seamless local HTTP vs. HTTPS production parity.

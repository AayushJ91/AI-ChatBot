# AI ChatBot

A full-stack AI ChatBot web application built with **FastAPI**, **React 19**, **MongoDB Atlas**, and an **OpenAI-compatible LLM API** (configured for Groq, swappable with Ollama or any OpenAI-compatible provider via environment variables).

- **Live Frontend (Vercel):** https://ai-chat-bot-azure-chi.vercel.app
- **Live Backend API (Render):** https://ai-chatbot-f9dh.onrender.com

---

## Features

- **User Authentication:** Sign up, sign in, and sign out using `bcrypt` password hashing and `PyJWT` (`HS256`) stored in `HttpOnly` cookies.
- **Per-User Chat Isolation:** Every chat and message is scoped to the authenticated user (`user_id`); users can only view, message, or delete their own conversations.
- **Persistent Conversations:** Chats and messages are persisted in **MongoDB Atlas** with cascade deletion of messages when a chat is deleted.
- **Provider-Agnostic LLM Integration:** Uses any OpenAI-compatible `/v1/chat/completions` endpoint (Groq, Ollama, OpenAI, etc.) configured purely through `.env`.
- **Modern React UI:**
  - Collapsible sidebar with chat search and two-step delete confirmation
  - Markdown rendering with fenced code blocks and one-click copy buttons
  - Starter prompt cards, optimistic UI updates, and typing indicator
  - Dark & light theme toggle persisted in `localStorage`

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 19, Vite 6, CSS custom properties |
| **Backend** | Python 3.11, FastAPI, Uvicorn, Pydantic v2, HTTPX |
| **Auth** | PyJWT (HS256), bcrypt, `HttpOnly` cookies |
| **Database** | MongoDB Atlas (`pymongo`) |
| **LLM** | Groq API (or any OpenAI-compatible `/v1/chat/completions` endpoint) |
| **Hosting** | Vercel (Frontend) + Render (Backend) |

---

## Project Structure

```text
AI-ChatBot/
├── backend/
│   ├── main.py                  # FastAPI app, CORS middleware, router registration
│   ├── requirements.txt         # Python dependencies
│   ├── .python-version          # Python 3.11.9
│   ├── routes/
│   │   ├── auth.py              # /auth/* endpoints + get_current_user dependency
│   │   └── chat.py              # /chats/* endpoints (protected)
│   ├── schemas/
│   │   ├── users.py             # UserCreate, UserLogin, UserOut, UserInDB
│   │   └── chat.py              # Chat, ChatCreate, ChatSummary, Message, SendMessageResponse
│   ├── services/
│   │   ├── users_service.py     # Password hashing, JWT tokens, user auth logic
│   │   ├── chat_service.py      # Chat orchestration & LLM call coordination
│   │   └── llm_service.py       # Provider-agnostic OpenAI-compatible LLM client
│   └── storage/
│       ├── mongo_store.py       # MongoDB Atlas CRUD + indexes (active)
│       └── json_store.py        # Legacy local JSON file store
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx              # Root state, auth gate, theme & chat handlers
│       ├── App.css              # Dark/light theme variables & component styles
│       ├── api/
│       │   └── chatApi.js       # Fetch wrapper with credentials: "include"
│       └── components/
│           ├── AuthScreen.jsx   # Sign In / Create Account UI + API health indicator
│           ├── Sidebar.jsx      # Chat list, search, delete confirmation, user badge
│           ├── ChatWindow.jsx   # Message feed, starter prompts, multi-line composer
│           └── MessageContent.jsx # Markdown & code-block renderer
├── architecture.md              # Detailed system architecture & data flow
└── README.md
```

---

## Local Development Setup

### Prerequisites
- Python **3.11+**
- Node.js **18+** and `npm`
- A **MongoDB Atlas** connection string (or local MongoDB instance)
- An API key for an OpenAI-compatible LLM provider (e.g., [Groq](https://console.groq.com/)) or local [Ollama](https://ollama.com/)

### 1. Backend Setup

```bash
cd backend
python -m venv .venv

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

Create `backend/.env`:

```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB_NAME=ai_chatbot

JWT_SECRET_KEY=replace-with-a-random-secret-at-least-32-chars

LLM_API_URL=https://api.groq.com/openai/v1/chat/completions
LLM_MODEL=openai/gpt-oss-20b
LLM_API_KEY=your-groq-api-key
```

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

The API will run at `http://localhost:8000` (interactive docs at `http://localhost:8000/docs`).

> [!NOTE]
> For local HTTP development (`http://localhost:5173`), browsers allow `Secure=False` cookies on `localhost`, whereas cross-site production (`Vercel` ↔ `Render`) uses `samesite="none"` and `secure=True` over HTTPS in `backend/routes/auth.py`.

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will run at `http://localhost:5173`. By default (`VITE_API_URL` unset), it connects to `http://<current-host>:8000`.

---

## API Endpoints

### Health
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/` | No | Health check (`{"message": "Hello World"}`) |

### Authentication (`/auth`)
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/auth/register` | No | Create account, hash password, set `access_token` cookie |
| `POST` | `/auth/login` | No | Verify credentials, set `access_token` cookie |
| `POST` | `/auth/logout` | No | Clear `access_token` cookie |
| `GET` | `/auth/me` | Cookie | Return currently authenticated user |

### Chats (`/chats`)
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/chats/` | Cookie | List all chats for the logged-in user (metadata only) |
| `POST` | `/chats/` | Cookie | Create a new chat |
| `GET` | `/chats/{chat_id}` | Cookie | Get a specific chat with its messages |
| `GET` | `/chats/{chat_id}/messages` | Cookie | Get all messages for a chat |
| `POST` | `/chats/{chat_id}/messages` | Cookie | Save user message, call LLM, save & return AI reply |
| `DELETE` | `/chats/{chat_id}` | Cookie | Delete a chat and cascade-delete its messages |

---

## Deployment

- **Backend (Render):**
  - Root directory: `backend`
  - Build command: `pip install -r requirements.txt`
  - Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
  - Add all environment variables from `backend/.env` in Render's **Environment** tab.
  - Ensure your Vercel origin is listed in `allow_origins` in `backend/main.py` (without a trailing `/`).
- **Frontend (Vercel):**
  - Root directory: `frontend`
  - Framework preset: `Vite`
  - Add `VITE_API_URL=https://ai-chatbot-f9dh.onrender.com` in Vercel's **Environment Variables** (redeploy after changing, as Vite injects `VITE_*` variables at build time).

---

## Architecture

See [architecture.md](architecture.md) for the full system design, layered backend breakdown, MongoDB schema, and request-response workflows.

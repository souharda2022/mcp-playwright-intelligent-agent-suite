# QA Testing UI — Project Plan

A simple web app where QA testers type plain-English prompts, an LLM (hosted on your server PC via **Ollama**) does the work, and the existing **Playwright QA pipeline** runs the actual tests. Built with **Spring Boot**, works like **Cline**: switch LLM models anytime, nothing else changes.

---

## 1. The Big Picture

```
 Tester's Browser                Server PC (one machine)
┌──────────────────┐    ┌─────────────────────────────────────┐
│  Web UI          │    │  Spring Boot App (port 8080)        │
│  - Chat box      │───▶│  ┌───────────────────────────────┐  │
│  - Model picker  │    │  │ REST API + WebSocket          │  │
│  - History list  │    │  └──────┬──────────────┬─────────┘  │
└──────────────────┘    │         │              │            │
 (many testers          │  ┌──────▼─────┐  ┌─────▼──────────┐ │
  connect at once)      │  │ LLM Service │  │ Pipeline Runner│ │
                        │  │ (provider-  │  │ (runs Playwright│ │
                        │  │  agnostic)  │  │  QA pipeline)  │ │
                        │  └──────┬─────┘  └─────┬──────────┘ │
                        │         │              │            │
                        │  ┌──────▼─────┐  ┌─────▼──────────┐ │
                        │  │ Ollama      │  │ Node/Playwright│ │
                        │  │ (big models)│  │ + report files │ │
                        │  └────────────┘  └────────────────┘ │
                        │                                     │
                        │  ┌────────────────────────────────┐ │
                        │  │ H2 Database (file on disk)     │ │
                        │  │ users, projects, chats, runs   │ │
                        │  └────────────────────────────────┘ │
                        └─────────────────────────────────────┘
```

**One sentence:** Browser talks to Spring Boot → Spring Boot talks to Ollama (for thinking) and Playwright (for testing) → everything is saved to a database so you can come back later.

---

## 2. Tech Stack (and why)

| Part | Choice | Why |
|---|---|---|
| Backend | Spring Boot 3 (Java 17) | Required. One runnable `.jar`. |
| Frontend | Plain HTML + CSS + JavaScript, served by Spring Boot | No extra build tools. One jar = whole app. |
| LLM hosting | Ollama on server PC | Hosts large models locally, lists models automatically, easy to add/remove models. |
| LLM client | Provider interface (`LlmProvider`) with Ollama implementation | Cline-style: add OpenAI/Anthropic later without touching the rest. |
| Live updates | WebSocket (streaming) | Tester sees the LLM answer word-by-word, and live pipeline logs. |
| Database | H2 (file-based, embedded) | Zero install. Stores users, projects, chat history, test runs. |
| Test engine | Existing `mcp-playwright-intelligent-agent-suite` | Reuse what you already have. |

---

## 3. How Model Switching Works (the Cline idea)

The app never hardcodes a model. Instead:

1. **`LlmProvider` interface** — one Java interface with methods like `listModels()` and `streamChat()`.
2. **`OllamaProvider`** — first implementation. Calls Ollama's API (`/api/tags` to list models, `/api/chat` to chat).
3. **Model dropdown in the UI** — filled live from `listModels()`. Pull a new model in Ollama → it appears in the dropdown. No restart, no code change.
4. **Per-conversation model choice** — each message records which model was used. Switch mid-project anytime.
5. **Later:** add `OpenAiProvider` / `AnthropicProvider` classes → cloud models appear in the same dropdown.

---

## 4. How a QA Tester Uses It (user flow)

1. Open `http://server-pc:8080` in browser.
2. Log in (simple — see open question below).
3. Click **New Project**, give it a name (e.g. "Login page testing").
4. Pick a model from the dropdown (e.g. `llama3.1:70b`).
5. Type a simple prompt: *"Test the login page of https://myapp.com with user admin"* — optionally upload a use-case file (PDF/DOCX).
6. The LLM responds; when ready, tester clicks **Run Pipeline** (or the LLM triggers it) → the Playwright QA pipeline runs: analyze → plan → generate → heal → report.
7. Live logs stream into the chat. When done, the **test report** appears in the project.
8. Close the browser, come back tomorrow → open the project from **History**, read old chats/reports, continue with new prompts.

---

## 5. Project History Feature

Sidebar in the UI, like ChatGPT/Cline history:

- **List** — all your projects, newest first, with status (Running / Passed / Failed / Idle).
- **Open** — click one → full chat history + all test runs + reports load.
- **Continue** — type a new prompt in an old project; LLM gets the previous context.
- **Manage** — rename, delete, search projects.

Stored in DB tables: `users` → `projects` → `messages` (chat) and `test_runs` (pipeline results + report file paths).

---

## 6. Code Structure

```
qa-testing-ui/
├── pom.xml
├── src/main/java/com/qa/ui/
│   ├── QaTestingUiApplication.java
│   ├── controller/        # REST: /api/projects, /api/chat, /api/models, /api/pipeline
│   ├── websocket/         # streaming LLM answers + live pipeline logs
│   ├── llm/
│   │   ├── LlmProvider.java        # the interface (Cline-style plug point)
│   │   ├── OllamaProvider.java     # talks to Ollama
│   │   └── LlmService.java         # picks provider+model per request
│   ├── pipeline/
│   │   └── PipelineRunner.java     # runs Playwright pipeline as a process, streams logs
│   ├── model/             # JPA entities: User, Project, Message, TestRun
│   ├── repository/        # Spring Data repositories
│   └── service/           # business logic
├── src/main/resources/
│   ├── application.yml    # Ollama URL, pipeline folder path, DB path — all configurable
│   └── static/            # index.html, app.js, style.css  (the whole UI)
└── data/                  # H2 database file + uploaded use-case files
```

---

## 7. Main API Endpoints

| Endpoint | What it does |
|---|---|
| `GET /api/models` | List available LLM models (live from Ollama) |
| `POST /api/projects` | Create a new testing project |
| `GET /api/projects` | List my projects (history) |
| `GET /api/projects/{id}` | Open a project: chats + runs + reports |
| `POST /api/projects/{id}/chat` | Send a prompt (model name included) — answer streams back over WebSocket |
| `POST /api/projects/{id}/pipeline` | Run the Playwright QA pipeline for this project |
| `GET /api/projects/{id}/report` | Get the final test report |

---

## 8. Build Order (phases)

| Phase | What gets built | You can test it by… |
|---|---|---|
| **1. Skeleton** | Spring Boot app, H2 DB, entities, basic UI page loads | opening `localhost:8080` |
| **2. LLM chat** | OllamaProvider, model dropdown, streaming chat | chatting with any Ollama model, switching models |
| **3. History** | Projects sidebar, save/load/continue/rename/delete | closing browser, reopening, continuing a project |
| **4. Pipeline** | PipelineRunner triggers Playwright suite, live logs, report viewing | running a real QA pipeline from a prompt |
| **5. Multi-user** | Login, per-user history, concurrent request handling | two browsers, two users at once |

Each phase works on its own — you can try the app after every phase.

---

## 9. Open Question (need your answer)

**Login style?**
- **A. Simple username** — just type a name, no password (fine for trusted office LAN) ← recommended
- **B. Username + password** — real accounts (Spring Security)
- **C. No login** — everyone shares one history

---

## 10. What You Need on the Server PC

- Java 17+
- Ollama installed with at least one model pulled (e.g. `ollama pull llama3.1`)
- Node.js (already there — for Playwright)
- The existing `mcp-playwright-intelligent-agent-suite` folder

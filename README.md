# PageSense – AI-Powered RAG Web Chat

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq%20API-orange)
![Render](https://img.shields.io/badge/Deployed%20on-Render-46E3B7?logo=render&logoColor=black)

**PageSense** is an AI-powered Chrome extension (Manifest V3) backed by FastAPI that lets you chat with any webpage in real time. It extracts live page content, retrieves the most relevant passages using a lightweight in-memory BM25-style RAG pipeline, maintains per-tab conversational memory, and automatically falls back to DuckDuckGo web search when the page lacks the answer.

---

## 🌐 Live Deployment

| Resource | URL |
| :--- | :--- |
| **Live Backend API** | [https://pagesense-api.onrender.com](https://pagesense-api.onrender.com) |
| **Interactive API Docs (Swagger UI)** | [https://pagesense-api.onrender.com/docs](https://pagesense-api.onrender.com/docs) |
| **Health Check** | [https://pagesense-api.onrender.com/health](https://pagesense-api.onrender.com/health) |

> **Note:** Hosted on Render's free tier. After 15 minutes of inactivity, the first request may take 30–50 seconds while the server wakes up. Subsequent requests respond in a few seconds.

---

## ✨ Key Features

- **Real-Time Webpage Q&A:** Ask questions about any open webpage directly from the Chrome toolbar.
- **Lightweight BM25 RAG Retrieval:** Chunks page text and ranks relevant passages in milliseconds with minimal RAM overhead (engineered to run reliably within Render's 512 MB free tier).
- **Groq LLM Inference:** Powered by `openai/gpt-oss-120b` via the Groq API for fast, grounded responses.
- **Automatic Web Search Fallback:** Uses DuckDuckGo Search when webpage context is insufficient to answer the query.
- **Per-Tab Conversational Memory:** Tracks the last 5 user/AI turns per Chrome tab using an in-memory `deque`, keeping conversations isolated across tabs.
- **Typewriter Streaming UI:** Clean Manifest V3 popup with smooth word-by-word rendering and `Enter`-to-submit support.

---

## 🏗️ System Architecture

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Ext as Chrome Extension (MV3)
    participant API as FastAPI Backend (Render)
    participant Ret as BM25 Retriever
    participant LLM as Groq LLM
    participant Search as DuckDuckGo Search

    User->>Ext: Enter question & click Ask
    Ext->>Ext: Extract visible text (document.body.innerText)
    Ext->>API: POST /chat {text, query, session_id}
    API->>API: Split webpage text into overlapping chunks
    API->>Ret: Score & rank chunks against query
    Ret-->>API: Return top relevant chunks
    API->>LLM: Send system prompt + tab history + context + query

    alt Webpage context is sufficient
        LLM-->>API: Generate grounded answer
    else Webpage context is insufficient
        LLM-->>API: Trigger web_search tool call
        API->>Search: Query DuckDuckGo
        Search-->>API: Return web search results
        API->>LLM: Synthesize final answer with search results
        LLM-->>API: Return final answer
    end

    API-->>Ext: JSON { "answer": "..." }
    Ext-->>User: Stream answer word-by-word
```

---

## 🔄 End-to-End Workflow

1. **Extract:** The Chrome extension reads visible text from the active tab (`document.body.innerText`) and captures the tab's unique `tabId` as `session_id`.
2. **Chunk:** The FastAPI backend splits the text into 1,000-character chunks (100-character overlap) using LangChain's `RecursiveCharacterTextSplitter`.
3. **Retrieve:** An in-memory BM25-style scorer ranks chunks against the user's query and selects the top 4 passages (falling back to the opening chunks for broad overview questions like *"What is this page about?"*).
4. **Reason & Fallback:** The retrieved context and last 5 turns of tab history are sent to Groq (`openai/gpt-oss-120b`). If the page doesn't contain the answer, the model invokes the `web_search` tool (DuckDuckGo).
5. **Respond:** FastAPI returns `{"answer": "..."}` and updates the tab's session history; the extension streams the text smoothly in the popup.

---

## 🔌 API Reference

### `GET /health`
Returns service status.
```json
{ "status": "ok" }
```

### `POST /chat`
Accepts webpage text, a user query, and a session identifier.

**Example Request:**
```bash
curl -X POST [https://pagesense-api.onrender.com/chat](https://pagesense-api.onrender.com/chat) \
  -H "Content-Type: application/json" \
  -d '{
    "text": "PageSense is a Chrome extension that lets users chat with any webpage using FastAPI and Groq.",
    "query": "What is this page about?",
    "session_id": "tab-1"
  }'
```

**Example Response:**
```json
{
  "answer": "The page describes PageSense—a Chrome extension that enables users to chat with any webpage, powered by FastAPI and Groq."
}
```

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend (Extension)** | HTML, CSS, JavaScript, Chrome Extension Manifest V3 |
| **Backend** | Python, FastAPI, Pydantic, Uvicorn |
| **AI & RAG** | LangChain, Custom BM25-Style Retriever, Groq API (`openai/gpt-oss-120b`) |
| **External Search** | DuckDuckGo Search (`langchain-community`) |
| **Deployment** | Render (Cloud Web Service) |

---

## 📁 Project Structure

```text
PageSense/
├── backend/
│   ├── main.py              # FastAPI app, BM25 retriever, Groq + DuckDuckGo agent
│   ├── rag_prototype.py     # Early RAG experimentation script
│   └── requirements.txt     # Backend Python dependencies
├── extension/
│   ├── manifest.json        # Chrome Manifest V3 configuration
│   ├── popup.html           # Extension popup UI
│   ├── popup.js             # Page extraction, API calls, typewriter streaming
│   ├── content.js           # Content script
│   └── icon.jpg             # Extension icon
├── .gitignore
└── README.md
```

---

## 🚀 Quick Start (Using the Live Render Backend)

The extension is pre-configured to use the live backend (`https://pagesense-api.onrender.com/chat`), so no local server setup is needed:

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/Shubhoo22/PageSense.git](https://github.com/Shubhoo22/PageSense.git)
   ```
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the `PageSense/extension/` folder.
5. Pin **RAG Web Chat / PageSense** to your toolbar, open any webpage, type a question, and click **Ask**.

---

## ⚙️ Local Development Setup (Optional)

1. **Clone & create a virtual environment:**
   ```bash
   git clone [https://github.com/Shubhoo22/PageSense.git](https://github.com/Shubhoo22/PageSense.git)
   cd PageSense
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r backend/requirements.txt
   ```

3. **Set your Groq API key:**
   Create a `.env` file in the project root (excluded from Git via `.gitignore`):
   ```text
   GROQ_API_KEY=your_groq_api_key_here
   ```

4. **Run the FastAPI server:**
   ```bash
   cd backend
   uvicorn main:app --host 127.0.0.1 --port 8000 --reload
   ```
   *(To point the extension to your local server, change the `fetch` URL in `extension/popup.js` to `http://127.0.0.1:8000/chat` and reload the extension in `chrome://extensions/`.)*

---

## 🗺️ Future Improvements

- True server-side token streaming (SSE)
- One-click page summarization and selected-text Q&A
- Inline source/passage citations
- Persistent conversation history across browser restarts
- Optional hybrid dense + sparse retrieval via hosted embedding APIs

---

## 👨‍💻 Author

**Subham Mondal**  
M.Tech – Computer Technology, Jadavpur University  
GitHub: [github.com/Shubhoo22](https://github.com/Shubhoo22)

## 📄 License

This project is open-source and intended for educational and portfolio purposes.

# Document Chat System

The **Document Chat System** is a Streamlit-based application that allows users to upload documents (PDF, TXT, DOCX), ingest them, and then interact with their contents through a chat interface.  
It supports both **Agent-based Retrieval-Augmented Generation (RAG)** and **Streaming RAG**, along with optional voice input for queries.

---

## Features

- **Login System**
  - Admin (`admin/admin`)
  - User (`user/user`)
  - Demo login available

- **File Upload**
  - Supports PDF, TXT, and DOCX (up to 10 MB)
  - Duplicate detection (skips already-ingested files)
  - Progress bar and real-time status updates

- **Chat with Documents**
  - Two modes: Agent-based RAG and Streaming RAG
  - Multi-language support (English, Spanish, Hindi, French, etc.)
  - Stores recent chat history

- **Voice Input**
  - Ask questions by speaking instead of typing
  - Uses the `speech_recognition` package and Google API

- **Logging**
  - Application logs stored in `app.log` with rotation enabled

---

## Tech Stack

- **Frontend/UI:** Streamlit  
- **Backend/Orchestration:** Custom ingestion and retrieval services  
- **Voice Recognition:** SpeechRecognition  
- **WebSockets:** `websockets` library for streaming responses  
- **Utilities:** `dotenv`, `asyncio`, `logging`, `pydantic`  

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/your-repo/document-chat.git
cd document-chat

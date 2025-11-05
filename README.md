# 🌾 Holos Agri Assistant – Setup & Installation Guide

## 👉 Overview

**Holos Agri Assistant** is an AI-powered agricultural chatbot that integrates:

* 📚 RAG-based document retrieval
* 🌦️ Weather and CSV data analysis
* 📊 Visualization (charts & documents)
* 🎤 Voice-to-text support (via Whisper)

The system runs locally using **FastAPI** for the backend and **Streamlit** for the frontend.

---

## ⚙️ Folder Structure

```
Holos-Chatbot-main/
│
├── holos/
│   ├── api.py
│   ├── simple_rag.py
│   ├── rag.py
│   ├── csv_rag.py
│   ├── csm_runner.py
│   ├── conversation.py
│   ├── pdf_utils.py
│   ├── manual_convert.py
│   ├── weather.py
│   ├── models.py
│   └── __init__.py
│
├── data/
│   ├── docs/          ← contains crop documents (rice, cotton, wheat, etc.)
│   ├── weather/       ← contains weather JSON files
│   └── csm/           ← simulation data
│
├── .env               ← stores API keys and environment variables
├── requirements.txt   ← all dependencies
├── streamlit_app.py   ← frontend UI
├── farmer_welcome.jpg
└── README.md
```

---

## 🧰 Step-by-Step Setup

### 1️⃣ Clone or Download the Project

```bash
git clone https://github.com/<your-repo>/Holos-Chatbot-main.git
cd Holos-Chatbot-main
```

---

### 2️⃣ Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate it:

#### macOS/Linux:

```bash
source .venv/bin/activate
```

#### Windows PowerShell:

```bash
.venv\Scripts\activate
```

You should now see:

```
(.venv)
```

---

### 3️⃣ Install All Requirements

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

### 4️⃣ Create and Configure `.env`

In your root folder, create a file called `.env` and add:

```env
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxx
CORS_ORIGINS=http://localhost:8501
MODEL_NAME=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small
VECTOR_PATH=.holos/faiss
```

✅ **Make sure your key starts with `sk-` (not `sk-proj-`).**

---

### 5️⃣ Build the FAISS Index (First Run Only)

```bash
python -m holos.rag
```

This will:

* Scan all files in `data/docs/`
* Generate embeddings
* Save a FAISS index in `.holos/faiss/`

---

### 6️⃣ Run the Backend (FastAPI)

Start the backend server:

```bash
uvicorn holos.api:app --host 127.0.0.1 --port 8001 --reload
```

You should see:

```
INFO:     Application startup complete.
[DEBUG] API key loaded: sk-xxxxx...xxxxx
```

Backend is now running at
👉 [http://127.0.0.1:8001](http://127.0.0.1:8001)

---

### 7️⃣ Run the Frontend (Streamlit)

Open a **new terminal** (while backend is still running) and execute:

```bash
streamlit run streamlit_app.py --server.port 8501
```

Then visit
👉 [http://localhost:8501](http://localhost:8501)

---

### 8️⃣ Enable Voice Feature (Optional)

If your system supports microphone input, install:

```bash
pip install sounddevice scipy
```

Then in Streamlit, click:
🎤 **“Start Recording (5s)”** → Speak → The query will transcribe automatically.

---

### 9️⃣ View Visualizations

Ask queries like:

* “Show me the rice yield chart”
* “Display cotton nitrogen analysis”
* “Show me documents about wheat varieties”

📊 The chatbot will fetch images from `data/docs/<crop>/<region>/`.

---

### 🔟 Manual PDF to Image Conversion (if needed)

If PDFs don’t display:

```bash
python -m holos.manual_convert
```

This will list missing conversions and guide you to generate PNGs.

---

## ⚡ Command Summary

| Action                    | Command                                      |
| ------------------------- | -------------------------------------------- |
| Create venv               | `python3 -m venv .venv`                      |
| Activate venv (Mac/Linux) | `source .venv/bin/activate`                  |
| Activate venv (Windows)   | `.venv\Scripts\activate`                     |
| Install dependencies      | `pip install -r requirements.txt`            |
| Build FAISS               | `python -m holos.rag`                        |
| Run backend               | `uvicorn holos.api:app --port 8001 --reload` |
| Run frontend              | `streamlit run streamlit_app.py`             |
| Voice packages            | `pip install sounddevice scipy`              |
| PDF conversion check      | `python -m holos.manual_convert`             |

---

## 🧭 Setup Flowchart

```
           ┌────────────────────────┐
           │  Create Virtual Env    │
           │  python -m venv .venv  │
           └────────────┬───────────┘
                        │
                        ▼
            ┌─────────────────────────┐
            │  Activate Environment   │
            │  source .venv/bin/act.  │
            └────────────┬────────────┘
                        │
                        ▼
             ┌────────────────────────┐
             │  Install Requirements  │
             │  pip install -r req.   │
             └────────────┬───────────┘
                        │
                        ▼
           ┌───────────────────────────┐
           │  Create .env with API key │
           └────────────┬──────────────┘
                        │
                        ▼
            ┌─────────────────────────┐
            │  Build FAISS index      │
            │  python -m holos.rag    │
            └────────────┬────────────┘
                        │
                        ▼
         ┌────────────────────────────┐
         │  Start Backend (FastAPI)   │
         │  uvicorn holos.api:app     │
         └────────────┬───────────────┘
                        │
                        ▼
         ┌────────────────────────────┐
         │ Start Frontend (Streamlit) │
         │ streamlit run app.py       │
         └────────────┬───────────────┘
                        │
                        ▼
          🌾 Holos Agri Assistant Ready
```

---

## 🧪 Example Test Queries

* “What’s the expected cotton yield in Lubbock?”
* “Show me the rice yield trend chart.”
* “Give me wheat nitrogen analysis.”
* “Tell me weather conditions for Texas.”
* “Summarize CSV insights for corn.”

---

## ✅ Troubleshooting

| Issue                              | Cause                         | Fix                                  |
| ---------------------------------- | ----------------------------- | ------------------------------------ |
| `ModuleNotFoundError: sounddevice` | Installed outside venv        | Reinstall inside active venv         |
| `Invalid API Key`                  | Wrong key format (`sk-proj-`) | Replace with normal `sk-` key        |
| `500 Server Error`                 | Backend crash                 | Check FastAPI terminal logs          |
| Visuals not showing                | Missing PNGs                  | Run `python -m holos.manual_convert` |
| Voice not recording                | Mic permission                | Allow microphone access for terminal |

---

🌱 **Holos Agri Assistant** is now ready to run locally — your AI-powered agricultural companion for yield analysis, insights, and more!

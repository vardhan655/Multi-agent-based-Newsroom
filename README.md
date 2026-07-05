# AI Newsroom: Multi-Agent Automated Reporter & Audio Briefer

AI Newsroom is a sophisticated **multi-agent workflow** designed to research any topic, curate supporting visuals, draft a professional feature article, run an editorial review, and generate a spoken-word MP3 executive briefing.

It combines **LangGraph** for workflow orchestration, **CrewAI** for specialized agent behaviors, **Chroma DB** for local RAG memory, and **Edge-TTS** for realistic text-to-speech rendering, all wrapped in a sleek, dark-themed **Flask** web interface.

---

## 🌟 Key Features

- 🔍 **Automated Research**: Performs multi-query web searches and retrieves prior vector memories. Includes a fallback search strategy if the initial search yield is low.
- 🎨 **Visual Curation**: Photo Editor agent searches for relevant, attribution-friendly graphics and drafts placement hints.
- ✍️ **Professional Writing & Editing**: 
  - **Senior Journalist Agent**: Drafts long-form, professional articles with embedded source links.
  - **Managing Editor Agent**: Fact-checks claims, ensures citation coverage, flags issues, and outputs a revised, publishable Markdown report.
- 🎙️ **Spoken Audio Briefings**: Edge-TTS generates high-fidelity spoken briefings in 3 lengths: Short (Overview), Brief (Top Findings), and Detailed (Full Analysis).
- 💾 **RAG Memory**: Local Chroma DB stores the final articles to act as persistent context for future runs.
- 📱 **Sleek Web Interface**: Responsive, modern web interface with loading micro-animations and a built-in audio player.

---

## 🛠️ Tech Stack

- **Frameworks**: Flask (web app), LangGraph (state machine), CrewAI (agent execution).
- **LLM Engine**: Groq API (`llama-3.3-70b-versatile` for writing/editing, `llama-3.1-8b-instant` for fast tasks).
- **TTS Engine**: Microsoft `edge-tts`.
- **Database**: Chroma DB (vector store).
- **Frontend**: HTML5, Vanilla CSS (Glassmorphism, custom linear gradients, responsive styling).

---

## 🚀 Local Installation & Setup

### Prerequisites
- **Python 3.11.x** (Highly Recommended). CrewAI and its dependencies have compatibility conflicts with Python 3.13+.

### 1. Clone & Navigate
```bash
git clone https://github.com/vardhan655/Multi-agent-based-Newsroom.git
cd Multi-agent-based-Newsroom
```

### 2. Configure Environment
Create a `.env` file in the root directory:
```env
GROQ_API_KEY=your_groq_api_key_here
PEXELS_API_KEY=your_pexels_api_key_here
```

### 3. Setup Virtual Environment & Install Dependencies
```bash
# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# On macOS/Linux:
source venv/bin/activate

# Install requirements (includes litellm & gunicorn)
pip install -r requirements.txt
```

### 4. Run the Application
```bash
python app.py
```
Open your browser and navigate to **`http://127.0.0.1:5000`**.

---

## 🌐 Cloud Deployment

This project includes a `Procfile` and `wsgi.py` and is fully optimized for hosting services like **Render**, **Railway**, or **Heroku**.

### Recommended Render Config:
- **Runtime**: `Python`
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `gunicorn wsgi:app`
- **Environment Variables**: Add your `GROQ_API_KEY` and set `PYTHON_VERSION` to `3.11.9`.

> [!NOTE]
> Since standard free cloud hosting filesystems are ephemeral (wiped on restart), you should attach a **Persistent Disk** (e.g. at `/opt/newsroom_memory`) if you wish to persist Chroma DB vector memories across redeployments.

---

## 📂 Project Structure

```
├── app.py                  # Flask routes and web server initialization
├── wsgi.py                 # WSGI entrypoint for cloud hosting (Gunicorn)
├── requirements.txt        # PIP dependencies
├── Procfile                # Deploy build specifications
├── templates/              # HTML views (index.html, report.html)
├── static/                 # Stylesheets & dynamically generated audio
│   ├── style.css
│   └── audio/              # Spoken briefings (.mp3)
└── src/                    # Python pipeline files
    ├── main.py             # LangGraph runner script
    ├── workflow.py         # LangGraph state machine node graph definitions
    ├── agents.py           # CrewAI LLM setups, agents definitions & patches
    ├── tasks.py            # Pydantic models for structured output shapes
    ├── rag.py              # Chroma DB setup and embedding configurations
    └── audio.py            # Edge-TTS rendering script
```

# 💼 AI Job Recommender System

An AI-powered job recommender that analyzes your resume, identifies skill gaps, charts a career roadmap, and fetches live job listings from **LinkedIn** and **Naukri** — all from a single PDF upload. Built with **Groq LLM**, **Apify** web scraping, a **Streamlit** frontend, and an optional **MCP server** for agent integration.

---

## ✨ Features

- **PDF Resume Upload** — Extracts raw text from any PDF resume using PyMuPDF.
- **AI Resume Summary** — Groq LLM summarizes skills, education, and experience in seconds.
- **Skill Gap Analysis** — Identifies missing skills, certifications, and experiences needed for better opportunities.
- **Career Roadmap** — Suggests a personalized future learning and certification plan based on the resume.
- **AI Keyword Extraction** — Automatically derives the best job search keywords from the resume summary.
- **Live Job Fetching** — Scrapes up to 60 live job listings each from **LinkedIn** (USA) and **Naukri** (USA) via Apify actors.
- **MCP Server** — Exposes `fetchlinkedin` and `fetchnaukri` as MCP tools so AI agents can query live jobs programmatically.

---

## 🏗️ Architecture

```
User uploads PDF resume
         │
         ▼
┌────────────────────────────────────────────────────────┐
│                  Streamlit App (app.py)                │
│                                                        │
│  extract_text_from_pdf()  ←── PyMuPDF                  │
│         │                                              │
│         ▼                                              │
│  ask_groq("Summarize resume...")     → Resume Summary  │
│  ask_groq("Find skill gaps...")      → Skill Gaps      │
│  ask_groq("Create roadmap...")       → Career Roadmap  │
│         │                                              │
│  [Get Job Recommendations button]                      │
│         │                                              │
│  ask_groq("Extract job keywords...") → Keywords        │
│         │                                              │
│         ▼                                              │
│  fetch_linkedin_jobs(keywords, rows=60)                │
│  fetch_naukri_jobs(keywords, rows=60)  ←── Apify       │
│         │                                              │
│  Display: Title, Company, Location, Link               │
└────────────────────────────────────────────────────────┘

                    ┌─────────────────────────────────┐
                    │      MCP Server (mcp_server.py) │  ← Optional
                    │                                 │
                    │  @mcp.tool() fetchlinkedin()    │
                    │  @mcp.tool() fetchnaukri()      │
                    │                                 │
                    │  transport: stdio               │
                    └─────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Language** | Python 3.11+ | Core application language |
| **UI Framework** | Streamlit | PDF upload, spinner feedback, formatted results display |
| **LLM** | Groq API — `llama-3.3-70b-versatile` | Resume summary, skill gap analysis, roadmap, keyword extraction |
| **LLM Client** | OpenAI Python SDK | OpenAI-compatible client pointed at Groq's endpoint |
| **PDF Parsing** | PyMuPDF (`pymupdf`) | Extract raw text from uploaded PDF resumes |
| **Job Scraping** | Apify Client | Scrape live LinkedIn and Naukri job listings via Apify actors |
| **MCP Server** | FastMCP (`mcp.server.fastmcp`) | Expose job fetching tools as MCP-compatible endpoints |
| **Config** | python-dotenv | Load `GROQ_API_KEY` and `APIFY_API_KEY` from `.env` |

---

## 📁 Project Structure

```
job-recommender-system/
├── app.py                  # Streamlit UI — resume analysis + job recommendation flow
├── mcp_server.py           # FastMCP server — exposes fetchlinkedin & fetchnaukri as tools
├── requirements.txt        # Python dependencies
├── pyproject.toml          # Python project config
├── .gitignore
├── README.md
│
└── src/
    ├── helper.py           # extract_text_from_pdf(), ask_groq()
    └── job_api.py          # fetch_linkedin_jobs(), fetch_naukri_jobs() via Apify
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- A [Groq API key](https://console.groq.com/)
- An [Apify account](https://apify.com/) with an API token (for LinkedIn and Naukri scraping)

### 1. Clone the Repository

```bash
git clone https://github.com/janvipatel23/job-recommender-system.git
cd job-recommender-system
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
APIFY_API_KEY=your_apify_api_key_here
```

### 4. Launch the Streamlit App

```bash
streamlit run app.py
```

Open your browser at `http://localhost:8501`.

---

## 🔄 App Workflow

```
1. Upload PDF resume
         │
         ▼
2. Resume text extracted (PyMuPDF)
         │
         ▼
3. Three parallel Groq LLM calls:
   ├── Resume Summary     (max 500 tokens)
   ├── Skill Gap Analysis (max 400 tokens)
   └── Career Roadmap     (max 400 tokens)
         │
         ▼
4. Results displayed in styled black cards
         │
         ▼
5. Click "🔎 Get Job Recommendations"
         │
         ▼
6. Groq extracts job keywords from summary (max 100 tokens)
   → comma-separated list only, no explanation
         │
         ▼
7. Apify scrapes jobs:
   ├── LinkedIn (USA) — 60 results
   └── Naukri   (USA) — 60 results
         │
         ▼
8. Jobs displayed:
   Title | Company | Location | 🔗 View Job link
```

---

## 🤖 MCP Server — Agent Integration

The `mcp_server.py` exposes the job-fetching functions as **MCP tools**, making them callable by any MCP-compatible AI agent (Claude, Cursor, etc.) via stdio transport.

### Available Tools

| Tool | Function | Description |
|---|---|---|
| `fetchlinkedin` | `fetch_linkedin_jobs(listofkey)` | Fetch live LinkedIn job listings by keyword list |
| `fetchnaukri` | `fetch_naukri_jobs(listofkey)` | Fetch live Naukri job listings by keyword list |

### Running the MCP Server

```bash
python mcp_server.py
```

The server runs on `stdio` transport — connect it to any MCP client that supports stdio-based tool servers.

### Connecting to Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "job-recommender": {
      "command": "python",
      "args": ["/path/to/job-recommender-system/mcp_server.py"]
    }
  }
}
```

Once connected, Claude can call `fetchlinkedin` and `fetchnaukri` directly from a conversation.

---

## 🖥️ App UI Layout

```
┌───────────────────────────────────────────────────────────────┐
│  📄 AI Job Recommender                                        │
│  Upload your resume and get job recommendations from          │
│  LinkedIn and Naukri                                          │
│                                                               │
│  [ Upload your resume (PDF) ──────────────────── ]           │
│                                                               │
│  ─────────────────────────────────────────────────           │
│  📑 Resume Summary                                            │
│  ┌─────────────────────────────────────────────┐             │
│  │  [Black card — AI-generated summary]        │             │
│  └─────────────────────────────────────────────┘             │
│                                                               │
│  🛠️ Skill Gaps & Missing Areas                                │
│  ┌─────────────────────────────────────────────┐             │
│  │  [Black card — skill gap analysis]          │             │
│  └─────────────────────────────────────────────┘             │
│                                                               │
│  🚀 Future Roadmap & Preparation Strategy                     │
│  ┌─────────────────────────────────────────────┐             │
│  │  [Black card — career roadmap]              │             │
│  └─────────────────────────────────────────────┘             │
│                                                               │
│  ✅ Analysis Completed Successfully!                          │
│                                                               │
│  [ 🔎 Get Job Recommendations ]                              │
│                                                               │
│  💼 Top LinkedIn Jobs (USA)                                   │
│  **Job Title** at *Company*                                   │
│  - 📍 Location                                                │
│  - 🔗 View Job                                                │
│                                                               │
│  💼 Top Naukri Jobs (USA)                                     │
│  **Job Title** at *Company*                                   │
│  - 📍 Location                                                │
│  - 🔗 View Job                                                │
└───────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Configuration Reference

| Parameter | Value | Description |
|---|---|---|
| LLM model | `llama-3.3-70b-versatile` | Groq model used for all LLM calls |
| Resume summary max tokens | `500` | Tokens for resume summary response |
| Skill gap max tokens | `400` | Tokens for skill gap analysis |
| Career roadmap max tokens | `400` | Tokens for roadmap response |
| Keyword extraction max tokens | `100` | Tokens for job keyword extraction |
| LinkedIn results | `rows=60` | Max job listings fetched from LinkedIn |
| Naukri results | `rows=60` | Max job listings fetched from Naukri |
| MCP transport | `stdio` | MCP server communication protocol |
| Streamlit layout | `wide` | Page layout mode |

---

## 📦 Dependencies

```
streamlit
openai
pymupdf
python-dotenv
apify-client
```

Install:
```bash
pip install -r requirements.txt
```

---

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome! Feel free to open a pull request or issue on [GitHub](https://github.com/janvipatel23/job-recommender-system).

---

## 📄 License

This project is open source. See the repository for license details.
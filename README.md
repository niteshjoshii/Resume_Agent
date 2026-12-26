# Autonomous AI Resume Management Agent (n8n)

An end-to-end, cloud-native **AI Resume Management Agent** built with **n8n Cloud**, **Telegram**, **Google Gemini**, **Google Drive**, and **PDFShift**. 

Instead of manually editing resume templates every time you learn a new skill, complete a project, or earn a certificate, simply message your Telegram bot in natural language—or send a GitHub repo link, certificate photo, or PDF—and the agent automatically updates your master `resume_data.json` on Google Drive, generates a clean **ATS-friendly PDF**, and sends it back to you on Telegram.

---

## Workflow Architecture

![n8n Workflow Architecture](./Resume_Agent/Resume_Agent.png)

---

## Key Features

- **Multi-Modal Input Routing:** Automatically detects and routes incoming **Text messages**, **Certificate Photos**, and **PDF Documents** via a `Switch` node.
- **Natural Language CRUD Operations:** Add, update, or delete skills, projects, certifications, summaries, or contact details using plain conversational commands.
- **Automated GitHub Project Extraction:** Send any GitHub repository URL and the agent uses the `fetch_github_readme` tool to read the `README.md`, extract the tech stack, craft ATS-friendly bullet points, and update both projects and skills.
- **Certificate Parsing (Vision & PDF):**
  - **Images:** Analyzed using **Google Gemini Vision** (`Analyze an Image`) to extract certificate titles, issuers, dates, and technical skills.
  - **PDFs:** Parsed directly using n8n's `Extract from File` (PDF) node.
- **Single Source of Truth on Google Drive:** Reads and updates a structured `resume_data.json` file on Google Drive after every command.
- **Instant ATS-Friendly PDF Delivery:** Compiles the updated JSON into a clean, minimalist HTML resume, converts it to an A4 PDF via **PDFShift**, and delivers it directly to your Telegram chat.

---

## Step-by-Step Pipeline

1. **Telegram Trigger:** Listens for incoming `message` updates (text, photo, or document).
2. **Switch (Router):** Routes the input into 3 branches:
   - **Branch 1 (`Photo`):** `Analyze an Image` (Gemini Vision) -> `Edit Fields`
   - **Branch 2 (`PDF`):** `Extract from File1` (Extract From PDF) -> `Edit Fields1`
   - **Branch 3 (`Text`):** `Edit Fields2`
3. **Unified Input:** Merges all branches into a single standardized `user_command` payload.
4. **Download & Extract JSON:** Fetches `resume_data.json` from Google Drive (`Download file`) and parses it into a readable object (`Extract from File`).
5. **AI Agent (Core Reasoning):**
   - **Chat Model:** Google Gemini
   - **Tool:** `fetch_github_readme` (HTTP Request Tool querying the GitHub API for raw `README.md` content)
   - Applies the requested CRUD operation strictly against the existing JSON without hallucinating metrics or deleting unrelated data.
6. **Clean & Save JSON:**
   - `Code in JavaScript`: Strips any markdown fences and validates the JSON object.
   - `Convert to File`: Converts the JSON back into a binary file (`resume_data.json`).
   - `Update file`: Overwrites the master file on Google Drive.
7. **HTML Generation & PDF Compilation:**
   - `Code in JavaScript1`: Renders the updated JSON into a clean, ATS-friendly HTML template.
   - `HTTP Request`: Sends the HTML payload to the **PDFShift API** (`POST https://api.pdfshift.io/v3/convert/pdf`) to generate an A4 PDF binary.
8. **Send a Document:** Delivers the freshly generated PDF back to the user on Telegram.

---

## Tech Stack

- **Orchestration:** n8n Cloud (serverless, no Docker/ngrok required)
- **LLM & Vision:** Google Gemini Chat Model & Gemini Vision
- **Input / Output Interface:** Telegram Bot API
- **Data Storage:** Google Drive (`resume_data.json`)
- **External APIs:** GitHub REST API (raw README fetching), PDFShift API (HTML to PDF conversion)

---

## Sample `resume_data.json` Schema

```json
{
  "name": "Nitesh Joshi",
  "title": "AI Automation & Data Analytics",
  "contact": {
    "email": "niteshjoshi200506@gmail.com",
    "linkedin": "[https://www.linkedin.com/in/nitesh-joshi-6b0a39372/](https://www.linkedin.com/in/nitesh-joshi-6b0a39372/)",
    "github": "[https://github.com/niteshjoshii](https://github.com/niteshjoshii)",
    "location": "Delhi, India"
  },
  "summary": "B.Tech CSE (AI & ML) student focused on building Agentic AI, workflow automation, and data-driven systems using Python, n8n, and modern LLM APIs.",
  "skills": [
    "Python",
    "n8n",
    "FastAPI",
    "Pydantic",
    "Groq API",
    "Qdrant",
    "PostgreSQL",
    "SQL",
    "Pandas",
    "Docker",
    "Webhooks",
    "Data Analytics",
    "Data Cleaning"
  ],
  "projects": [
    {
      "name": "COD Shield & NDR Recovery Agent",
      "tech_stack": ["n8n", "Qdrant", "Google Sheets", "Telegram Bot API"],
      "link": "[https://github.com/niteshjoshii/automated-cod-risk-alerts](https://github.com/niteshjoshii/automated-cod-risk-alerts)",
      "bullets": [
        "Built a multi-agent n8n automation pipeline with RAG (Qdrant Cloud) for COD order confirmation and Non-Delivery Report (NDR) recovery.",
        "Automated customer status updates via Telegram Bot API with real-time Google Sheets synchronization."
      ]
    },
    {
      "name": "Personal Resume AI Chatbot",
      "tech_stack": ["FastAPI", "Groq API", "Pydantic", "Vercel"],
      "link": "[https://personal-resume-ai-chatbot.vercel.app](https://personal-resume-ai-chatbot.vercel.app)",
      "bullets": [
        "Developed and deployed an interactive streaming AI chatbot to answer recruiter inquiries directly from structured resume data."
      ]
    }
  ],
  "certifications": [
    {
      "title": "Advanced SQL Certification",
      "issuer": "HackerRank",
      "date": "July 2026"
    },
    {
      "title": "Power BI Course Completion",
      "issuer": "Online Certification",
      "date": "July 2026"
    }
  ],
  "education": [
    {
      "degree": "B.Tech in Computer Science & Engineering (AI & ML)",
      "institution": "R.D. Engineering College",
      "year": "2023 - 2027"
    }
  ]
}
```

---

## Setup Guide

1. **Create a Telegram Bot:** Message `@BotFather` on Telegram, create a new bot, and save your API token.
2. **Prepare Master JSON:** Upload `resume_data.json` to your Google Drive.
3. **Import Workflow into n8n Cloud:**
   - Import the workflow JSON file into your n8n Cloud workspace.
   - Connect your **Telegram Bot**, **Google Drive**, and **Google Gemini** credentials.
   - Add your **PDFShift API key** using Basic Auth (`username: api`, `password: <YOUR_API_KEY>`) in the `HTTP Request` node.
4. **Select File IDs:** In both Google Drive nodes (`Download file` and `Update file`), select your uploaded `resume_data.json`.
5. **Activate & Test:** Toggle the workflow **Active** and send a message, GitHub link, or certificate to your Telegram bot!

---

## Author

**Nitesh Joshi**
- GitHub: [@niteshjoshii](https://github.com/niteshjoshii)
- LinkedIn: [Nitesh Joshi](https://www.linkedin.com/in/nitesh-joshi-6b0a39372/)

# Personal AI Content Strategist 🧠✍️

An automated, AI-driven LinkedIn content pipeline built with **n8n**, **Google Gemini**, and **Telegram**. This private automation fetches trending topics, integrates personal professional context, generates high-impact professional posts, and delivers them directly to Telegram for final approval.

<div align="left">
  <img src="https://img.shields.io/badge/n8n-v1.0+-EA4A5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/LLM-Google%20Gemini-8E75C2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Delivery-Telegram-0088cc?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  <img src="https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge" alt="License" />
</div>

---

## 📌 Architecture Diagram

Below is the workflow architecture detailing how the automation operates from trigger to delivery:

```mermaid
graph TD
    A[📅 Schedule Trigger<br/>Daily at 20:01 IST] --> B[👤 Profile Context Node<br/>Sets Personal Brand Metadata]
    B --> C[🌐 HTTP Request Node<br/>Fetches AI/ML trends from Hacker News]
    C --> D[🤖 AI Agent Node<br/>Executes LLM Prompt & Rules]
    E[✨ Google Gemini Chat Model<br/>Powers the Agent Backend] -.-> D
    D --> F[📢 Telegram Node<br/>Pushes Draft to Telegram Chat]

    style A fill:#4F46E5,stroke:#312E81,stroke-width:2px,color:#fff
    style B fill:#0D9488,stroke:#115E59,stroke-width:2px,color:#fff
    style C fill:#D97706,stroke:#78350F,stroke-width:2px,color:#fff
    style D fill:#2563EB,stroke:#1E3A8A,stroke-width:2px,color:#fff
    style E fill:#9333EA,stroke:#581C87,stroke-width:2px,color:#fff
    style F fill:#0EA5E9,stroke:#0369A1,stroke-width:2px,color:#fff
```

---

## 📂 Repository Structure

```text
Personal AI Content Strategist/
│
├── My workflow.json      # The exported n8n workflow file
├── README.md             # Project documentation (this file)
└── .gitignore            # Git ignore file for local config & secrets
```

---

## 🛠️ Workflow Nodes Breakdown

### 1. 📅 Schedule Trigger
- **Type**: `n8n-nodes-base.scheduleTrigger`
- **Execution Time**: Executes daily at **20:01 (8:01 PM) Asia/Kolkata** timezone.
- **Purpose**: Triggers the pipeline at peak LinkedIn engagement hours.

### 2. 👤 Profile Context (Set Node)
- **Type**: `n8n-nodes-base.set`
- **Purpose**: Defines the persona variables used to guide the AI's content generation. This ensures the output reflects genuine expertise and projects.
- **Defined Variables**:
  - `role`: B.Sc Information Technology Student
  - `goal`: Grow LinkedIn and personal brand
  - `skill`: `python, flutter, tensorflow, sql`
  - `project`: `AI Legislative Analyzer`, `Step2Win: Territory-based fitness app`, `Email Triage Assistant`
  - `content_topics`: `AI, ML, coding journey, projects`
  - `audience`: Students, developers, recruiters
  - `content_style`: Professional, educational

### 3. 🌐 HTTP Request (Hacker News API)
- **Type**: `n8n-nodes-base.httpRequest`
- **Endpoint**: `https://hn.algolia.com/api/v1/search_by_date?query=artificial+intelligence+OR+machine+learning+OR+generative+ai`
- **Purpose**: Dynamic search querying Hacker News (via Algolia API) to fetch the newest discussion topics related to AI, Machine Learning, and GenAI. This prevents generated content from feeling stale or repetitive.

### 4. 🤖 AI Agent (LangChain)
- **Type**: `@n8n/n8n-nodes-langchain.agent`
- **Inputs**:
  - `Profile Context` node variables
  - `HTTP Request` API payload (Trending topics)
- **Engine**: Gemini Chat Model (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`)
- **System Prompt Guidelines**:
  - **Persona**: Acts as a personal LinkedIn content strategist.
  - **Topics Selection**: Automatically selects one topic (e.g., AI Engineering, LLMs, NLP, Computer Vision).
  - **Writing Style**: Tone of a real IT student; human, educational, valuable, factual, avoiding AI hype or fake anecdotes.
  - **Formatting Rules**:
    - Length: **120–170 words**.
    - Structure: Strong opening line, short readable paragraphs, ending with an engaging question.
    - Hashtags: Maximum 5 relevant hashtags.
    - Exclusions: No emojis, no markdown formatting, no titles, no labels, no meta-explanations.

### 5. 📢 Telegram Delivery
- **Type**: `n8n-nodes-base.telegram`
- **Purpose**: Pushes the generated LinkedIn post as a text message directly to Telegram.
- **Configuration**: Uses custom Telegram Bot API Credentials and sends the output to a specified Chat ID.

---

## 🚀 Setup & Deployment

### 📋 Prerequisites
- **n8n** instance (Self-hosted or n8n Cloud)
- **Google Gemini API Key** (via Google AI Studio)
- **Telegram Bot Token** and your personal **Telegram Chat ID**

### 📥 Importing the Workflow
1. Download the [My workflow.json](file:///d:/Personal%20AI%20Content%20Strategist/My%20workflow.json) file.
2. Open your n8n dashboard.
3. Click on the top-right menu icon and select **Import from File**.
4. Upload the `My workflow.json` file.

### ⚙️ Credential Configuration
You need to configure two credentials within n8n:
1. **Google Gemini (PaLM) API**:
   - Double-click the **Google Gemini Chat Model** node.
   - Select or add a new credential named `Google Gemini(PaLM) Api account`.
   - Provide your API key from Google AI Studio.
2. **Telegram API**:
   - Double-click the **Send a text message** node.
   - Select or add your `Telegram account` credential.
   - Input your Bot Token.

### 🔧 Customizing for Your Profile
To update the content generator for your own identity:
1. Open the **Profile Context** node.
2. Edit the values (role, skills, projects, goal, etc.) to match your credentials and projects.
3. Save the workflow.

---

## 🔒 GitHub Readiness & Security

### 🛡️ Credential Safety
> [!IMPORTANT]
> **Never commit your credentials directly to GitHub.** The `.json` export of n8n does **not** contain your API keys or passwords. However, keep the `.gitignore` active to prevent local `.env` or system configurations from being tracked.

To initialize this project on GitHub as a private repository:

```bash
# 1. Initialize git in your local directory
git init

# 2. Add files
git add .

# 3. Create initial commit
git commit -m "feat: initial release of personal AI content strategist workflow"

# 4. Link to your private GitHub repository and push
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_PRIVATE_REPO.git
git push -u origin main
```

---

## 🔒 License & Usage
This is a **private automation repository**. 
- **Non-Open-Source**: Unauthorized distribution, public mirroring, or commercial utilization of this specific workflow configuration is prohibited.
- Designed purely for personal brand automation.


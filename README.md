# 🧠 AI-Powered Document Orchestrator

> Upload any document → Extract structured insights with AI → Send automated risk alert emails via n8n


## 📌 Overview

The **AI-Powered Document Orchestrator** is a production-ready Streamlit application that combines **AI-powered structured extraction**, **dynamic document analysis**, and **automated email alerting** via n8n into a single seamless 4-stage workflow.

Upload an invoice, contract, or any business document — ask a specific question — and the app will:

- ✅ Extract 5–8 structured key-value insights using GPT-4.1 Mini
- ✅ Classify document risk level (High / Medium / Low) automatically
- ✅ Generate a professional analytical answer to your question
- ✅ Draft a formal HIGH RISK alert email body
- ✅ Trigger n8n to send the email via Gmail (only when risk is **High**)

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        User (Browser)                               │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────────┐
│                    Streamlit App (app.py)                           │
│                                                                     │
│  STAGE 1 ── Upload PDF/TXT  +  Enter Question                       │
│      ↓                                                              │
│  STAGE 2 ── GPT-4.1 Mini extracts 5-8 JSON key-value pairs         │
│      ↓                                                              │
│  STAGE 3 ── GPT-4.1 Mini generates Final Answer + Email Body        │
│             → POST payload to n8n webhook                           │
│      ↓                                                              │
│  STAGE 4 ── Display all 4 outputs                                   │
└──────────────────────────┬──────────────────────────────────────────┘
                           │  HTTP POST
                           │  { document_text, user_question,
                           │    extracted_data, recipient_email }
┌──────────────────────────▼──────────────────────────────────────────┐
│                    n8n Workflow (email only)                        │
│                                                                     │
│   Webhook Trigger (POST /ai-doc-orchestrator)                       │
│          ↓                                                          │
│   IF Node → extracted_data.risk_level == "High"                     │
│          ↓ TRUE                    ↓ FALSE                          │
│   Send Gmail               Respond "Condition Not Met"              │
│   (alert email)                                                     │
│          ↓                                                          │
│   Respond "SENT"                                                    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

| Feature | Details |
|---|---|
| 📄 **Document Upload** | Accepts `.pdf` and `.txt` files |
| 🤖 **AI Extraction** | GPT-4.1 Mini extracts 5–8 dynamic key-value pairs |
| 🎯 **Risk Classification** | Auto-classifies High / Medium / Low based on keywords |
| 💬 **Analytical Answer** | Professional AI-generated answer to your question |
| ✉️ **Email Drafting** | AI-written formal HIGH RISK alert email body |
| ⚡ **n8n Automation** | Sends Gmail alert only when risk level is High |
| 🎨 **Dark UI** | Cyber-minimal design — JetBrains Mono + Outfit fonts |
| 🔐 **Secure Secrets** | All credentials via `st.secrets`, never hardcoded |

---

## 🖥️ App Flow — 4 Stages

### Stage 01 — Document Upload & Query
Upload a `.pdf` or `.txt` file and enter your analytical question.
Click **⚡ Extract & Analyse** to begin.

### Stage 02 — Structured Data Extracted
GPT-4.1 Mini reads the document and extracts **5–8 relevant key-value pairs** as a JSON table.
Includes an auto-assessed `risk_level` field: **High / Medium / Low**.

### Stage 03 — Email Alert Automation
Risk level badge is shown. Enter recipient email and click **📨 Send Alert Mail**.
- GPT-4.1 Mini generates the Final Answer and Email Body in Streamlit
- n8n webhook is triggered to send the Gmail alert (only if `risk_level == "High"`)

### Stage 04 — Four Final Outputs

| Output | Source |
|---|---|
| ① **Structured Data Extracted** | GPT-4.1 Mini (Stage 02) |
| ② **Final Analytical Answer** | GPT-4.1 Mini (Stage 03) |
| ③ **Generated Email Body** | GPT-4.1 Mini (Stage 03) |
| ④ **Email Automation Status** | n8n webhook response |

---

## ⚙️ n8n Workflow — Email Only

The n8n workflow is intentionally **lightweight** — all AI processing happens in Streamlit. n8n only handles the email delivery.

```
Webhook Trigger  →  POST /ai-doc-orchestrator
        ↓
IF Node  →  body.extracted_data.risk_level == "High"
        ↓ TRUE                        ↓ FALSE
  Send Gmail                   Respond to Webhook
  (to recipient_email)         { status: "Condition Not Met" }
        ↓
  Respond to Webhook
  { status: "SENT" }
```

### Payload Streamlit sends to n8n

```json
{
  "document_text":  "first 3000 characters of document...",
  "user_question":  "What are the overdue payment risks?",
  "extracted_data": {
    "invoice_no":    "TSP/2025-26/1847",
    "overdue_days":  "31",
    "penalty_rate":  "2% per month",
    "total_due":     "6,72,008 INR",
    "legal_action":  "Yes",
    "risk_level":    "High"
  },
  "recipient_email": "recipient@example.com"
}
```

### n8n Response

```json
{ "status": "SENT" }
```
or
```json
{ "status": "Condition Not Met" }
```

---

## 🚀 Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/ai-document-orchestrator.git
cd ai-document-orchestrator
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure secrets
Create `.streamlit/secrets.toml`:
```toml
OPENROUTER_API_KEY = "sk-or-v1-your-openrouter-key"
N8N_WEBHOOK_URL    = "https://your-instance.app.n8n.cloud/webhook/ai-doc-orchestrator"
```

> ⚠️ Never commit `secrets.toml` to GitHub — add it to `.gitignore`

### 4. Run the app
```bash
streamlit run app.py
```
Open [http://localhost:8501](http://localhost:8501)

---

## ☁️ Streamlit Cloud Deployment

1. Push your code to a **GitHub repository**
2. Go to [share.streamlit.io](https://share.streamlit.io) → **New app**
3. Select your repo → set main file as `app.py`
4. Go to **Advanced settings → Secrets** and paste:
```toml
OPENROUTER_API_KEY = "sk-or-v1-your-key"
N8N_WEBHOOK_URL    = "https://your-instance.app.n8n.cloud/webhook/ai-doc-orchestrator"
```
5. Click **Deploy** 🚀

---

## 🔧 n8n Workflow Setup

1. Log in to [n8n.io](https://n8n.io) or your n8n cloud instance
2. Create a new workflow → click `⋯` → **Import from file**
3. Upload `n8n_email_only.json`
4. Click **Send Gmail** node → connect your **Gmail credential**
5. Click the **Activate** toggle (must be green ✅)
6. Copy the **Production URL** from the Webhook node:
   ```
   https://your-instance.app.n8n.cloud/webhook/ai-doc-orchestrator
   ```
7. Paste it as `N8N_WEBHOOK_URL` in your secrets

> ⚠️ Always use the **Production URL** (`/webhook/`) — NOT the Test URL (`/webhook-test/`)

---

## 📁 Project Structure

```
ai-document-orchestrator/
│
├── app.py                    # Main Streamlit application
├── requirements.txt          # Python dependencies
├── n8n_email_only.json       # n8n workflow — import this
├── README.md                 # This file
│
├── .streamlit/
│   └── secrets.toml          # API keys (DO NOT commit!)
│
└── sample_docs/
    └── overdue_invoice.pdf   # Sample invoice for testing
```

---

## 📦 Requirements

```
streamlit
openai
requests
pdfplumber
```

```bash
pip install streamlit openai requests pdfplumber
```

---

## 🔑 API Keys Required

| Key | Used For | Where to Get |
|---|---|---|
| `OPENROUTER_API_KEY` | GPT-4.1 Mini via OpenRouter | [openrouter.ai/keys](https://openrouter.ai/keys) |
| `N8N_WEBHOOK_URL` | Trigger n8n email workflow | n8n → Webhook node → Production URL |

---

## 🧪 Testing the App

Use the included `overdue_invoice.pdf` for guaranteed High risk detection.

**Best question to use:**
```
What are the overdue payment risks and legal consequences mentioned in this invoice?
```

**Expected result:**
```
risk_level → "High"   ✅ triggers email
status     → "SENT"   ✅ email arrives in inbox
```

---

## 🔍 Risk Level Classification

GPT-4.1 Mini classifies `risk_level` based on document keywords:

| Level | Keywords Detected |
|---|---|
| 🔴 **High** | overdue, penalty, breach, lawsuit, termination, legal action, default, unpaid |
| 🟡 **Medium** | delayed, dispute, warning, partial payment |
| 🟢 **Low** | None of the above |

> Only **High** risk triggers the n8n email automation.

---

## 💰 Token Usage & Cost

| Operation | Model | Max Tokens | Est. Cost |
|---|---|---|---|
| JSON Extraction | GPT-4.1 Mini | 500 | ~$0.0003 |
| Final Answer | GPT-4.1 Mini | 400 | ~$0.0002 |
| Email Body | GPT-4.1 Mini | 400 | ~$0.0002 |
| **Total per run** | | **~1300** | **~$0.0007** |

---

## 🛡️ Security

- All API keys stored via `st.secrets` — never hardcoded in source code
- `.streamlit/secrets.toml` must be in `.gitignore`
- Streamlit Cloud secrets added via the dashboard (not uploaded to GitHub)
- n8n webhook uses HTTPS only

---

## 🤝 Tech Stack

| Tool | Version | Role |
|---|---|---|
| **Streamlit** | 1.x | Frontend UI + Deployment |
| **OpenRouter** | — | AI API Gateway |
| **GPT-4.1 Mini** | openai/gpt-4.1-mini | Extraction, Analysis, Email Draft |
| **n8n** | Cloud | No-code Email Automation |
| **Gmail** | via n8n | Email Delivery |
| **pdfplumber** | — | PDF Text Extraction |
| **requests** | — | HTTP POST to n8n |

---

## 📄 License

Built as part of an AI & Business Process Automation course assignment.

---

<p align="center">
  <b>AI-Powered Document Orchestrator</b><br>
  Streamlit · OpenRouter · GPT-4.1 Mini · n8n
</p>
🤖 AI-Powered CRM Query Assistant for Sales Reps (n8n Workflow)

An intelligent chatbot built with **n8n**, designed to let sales representatives query CRM data (stored in Google Sheets) using natural language through Telegram. The bot leverages OpenAI to understand questions, retrieve relevant information, and deliver responses instantly in chat.

---

## 🧠 How It Works

### 🔄 Workflow Overview

1. **💬 Telegram Trigger**
   Detects incoming user queries such as:

   * *"Show today’s hot leads"*
   * *"How many leads were added last week?"*

2. **🧠 AI Chat Processor (OpenAI)**
   Interprets the query and transforms it into a structured JSON format (e.g., date range, lead status)

3. **📦 Structured Output Parser**
   Extracts actionable JSON data from the AI’s response (e.g., `"date_range": "last 7 days"`)

4. **📊 Google Sheets Lookup**
   Fetches all leads from the CRM sheet
   Filters the data according to the logic defined by the AI output

5. **📨 Telegram Response Node**
   Sends the final summary or filtered list back to the sales rep in Telegram

---

## 🛠 Tools Utilized

| Tool/Service             | Purpose                               |
| ------------------------ | ------------------------------------- |
| Telegram Bot             | Chat interface for sales reps         |
| n8n                      | Workflow automation framework         |
| OpenAI (via AI Agent)    | Natural language query interpretation |
| Structured Output Parser | Converts AI output into JSON format   |
| Google Sheets            | CRM / Lead data repository            |
| Telegram (Send Node)     | Returns results directly in chat      |

---

## 🧾 Example Query

**User Message (via Telegram):**

> *“Show me all leads from this week.”*


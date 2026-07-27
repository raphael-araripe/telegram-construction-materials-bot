# 🏗️ Smart Materials Manager — Telegram & AI Agent Automation

An *Event-Driven* and *Time-Driven* solution developed to automate construction materials management and inventory tracking via Telegram, integrating Artificial Intelligence with Google Sheets.

![Project Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Tech Stack](https://img.shields.io/badge/Stack-n8n%20%7C%20Groq%20%7C%20Telegram%20%7C%20Google%20Sheets-blue)

---

## 📌 Overview

The objective of this project is to solve supply management challenges on construction sites, allowing users to register purchases and check pending items using natural language directly through Telegram.

### **Key Features:**
* **Natural Language Processing (NLP):** Intent extraction and interpretation via `AI Agent` (Groq API).
* **Multi-intent Processing:** Automated extraction and splitting of multiple items sent within a single message (*Batch Processing*).
* **Conversational Repair:** Post-AI validation layer (`If Node`) to intercept inputs missing the item name and prevent parsing failures.
* **Materials CRUD:** Support for registering new items (*Append*) and updating status (*Update* from "Pendente" to "Comprado").
* **Automated Scheduling (*Cron*):** Periodic daily reminders containing a sanitized list of pending items.

---

## 🛠️ Tech Stack

* **Workflow Automation Engine:** `n8n`
* **LLM / AI Processing:** `Groq API` (Llama 3 Model)
* **User Interface:** `Telegram Bot API`
* **Database:** `Google Sheets API`
* **Scripting Language:** `JavaScript (Node.js)` for sanitization rules, *Type Casting*, and dynamic pluralization.

---

## 📐 System Architecture

1. **Flow 1 (Event-Driven / Webhook):**
   `Telegram Trigger` ➡️ `Switch (Routing)` ➡️ `AI Agent (Groq)` ➡️ `Validation (If)` ➡️ `Google Sheets (Append/Update)` ➡️ `Telegram Response`

2. **Flow 2 (Time-Driven / Schedule):**
   `Schedule Trigger (Cron)` ➡️ `Google Sheets (Get Rows)` ➡️ `JavaScript Code Node (Sanitization)` ➡️ `Telegram Notification`

---

## 🛡️ Software Engineering & Resilience (Technical Highlights)

Throughout development, engineering best practices were applied to ensure fault tolerance:

1. **Ghost Data Handling:** Implementation of `.trim()`, `.toLowerCase()`, and `parseFloat()` in the *Code Node* for string sanitization and proper pluralization rules.
2. **Empty List Fallback:** Activation of the *Always Output Data* parameter on the database query node to prevent silent workflow crashes when no pending items exist.
3. **Security against Incomplete Data:** Filtering and validation barriers to stop messages lacking the "Item" entity from reaching the database.

---

## 🧪 Testing Suite (QA Report)

The project underwent rigorous *Edge Cases* testing. The detailed scenario report and observed behaviors can be found in [docs/qa-test-report.md](./docs/qa-test-report.md).

---

## 🚀 How to Run This Project

1. Clone this repository.
2. Import the `.json` files located in the `workflows/` folder into your `n8n` environment.
3. Configure your credentials for:
   * Groq API Key
   * Telegram Bot Token
   * Google Sheets OAuth2 / Service Account
4. Activate the workflows and connect your webhook.

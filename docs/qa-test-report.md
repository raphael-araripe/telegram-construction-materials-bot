# 🧪 QA Test Report — Smart Materials Manager Bot

This document details the test scenarios performed to ensure system resilience, edge-case handling, and error-recovery behaviors across the workflow.

---

## 📊 Test Cases Matrix

| Input | Expected Behavior | Actual Result |
| :--- | :--- | :--- |
| `"Preciso de 5 sacos de cimento e 10 caixas de porcelanato"` | Extract multiple items (*Multi-intent*) and register both independently in the database. | **Success:** Multi-intent handled via Groq API; two separate rows inserted into Google Sheets. |
| `/lista` *(with pending items)* | Retrieve active pending items from database and return a formatted list in Telegram. | **Success:** Formatted output returned with dynamic pluralization and data sanitization. |
| `"Comprei 5 sacos de cimento"` | Identify purchase intent and update item status in Google Sheets to "Comprado". | **Success:** Status updated successfully without duplicating rows. |
| **Trigger Flow 2** *(Scheduled Cron)* | Execute background job, fetch pending items, and dispatch active alert. | **Success:** Automated notification sent via Telegram without requiring user trigger. |
| `"Comprar 10 unidades de tijolo e 5 areia"` | Handle missing unit for second item gracefully without failing parsing. | **Success:** Resilient data parsing; both items registered safely. |
| `"Preciso de adubo"` followed by `"6 de adubo"` | Leverage conversational context to complete missing entity fields. | **Success:** `Window Buffer Memory` maintained context and structured payload correctly. |
| `/lista` or **Flow 2** *(Zero pending items)* | Handle empty response without workflow crashing (*Fallback handling*). | **Success:** `Always Output Data` caught empty array and returned positive "All items purchased" message. |
| `"Oi"` / `"Tudo bem?"` | Handle off-topic chatter without writing junk entries to the database. | **Success:** Ignored non-actionable intents without calling output operations. |
| `"Preciso de 15"` *(Missing item entity)* | Intercept payload via post-AI validation layer (`If Node`) and request missing data. | **Success:** *Conversational Repair* triggered; bot prompted user for item name. |

---

## 🏗️ Architectural Decisions & Resilience Features

1. **Empty Query Resilience:** Configured `Always Output Data` on Google Sheets retrieval nodes to prevent workflow execution termination when querying empty sheets.
2. **String Sanitization:** Implemented `.trim()`, `.toLowerCase()`, and `parseFloat()` logic in custom JavaScript `Code Nodes` to strip whitespace and normalize data types before rendering output.
3. **Conversational Repair Routing:** Implemented an inline validation branch to filter out inputs missing primary entities, protecting database integrity.

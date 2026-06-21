# 🤖 AI WhatsApp Sales Agent — Mini E-Commerce

An n8n automation that turns incoming WhatsApp messages into an **always-on AI sales assistant** for a small online store. It answers product/price/stock questions from a live API, never invents data, logs every lead to a spreadsheet, and **hands off to a human owner** the moment a customer wants to negotiate.

Built with **n8n + Google Gemini + LangChain Agent**. Designed around real-world guardrails (no hallucinated prices, prompt-injection resistant, human-in-the-loop).

---

## 💰 Business value (why a client buys this)

> A small store gets dozens of "is this in stock? how much?" WhatsApp messages a day. A human admin answers slowly, misses messages at night, and costs a salary every month.

| Cost / problem today | With this agent |
|----------------------|-----------------|
| 1 chat admin salary (~Rp 2–3M / **~$150–200** per month) | Handled by AI 24/7 |
| Slow replies → leads go cold / buy elsewhere | **Instant replies, day and night** |
| No record of who asked what | **Every lead auto-logged** to a spreadsheet |
| Owner interrupted for every little question | Owner only pinged for **real negotiations** |

**Estimated saving: 1 admin headcount + recovered after-hours leads.** Typical payback in the first month.

**What it does NOT do (on purpose):** it never gives discounts, never quotes a price the API didn't return, and never closes a negotiation by itself — those stay with the human owner.

---

## 🗺️ How it works

```
 Customer (WhatsApp)
        │  message
        ▼
 ┌──────────────────┐
 │  Webhook         │  receives { phone, message }
 └──────┬───────────┘
        ▼
 ┌──────────────────┐     ┌────────────────────┐
 │  Sales AI Agent  │◄────┤ Gemini Chat Model  │  (the brain)
 │  (LangChain)     │◄────┤ Memory per customer │  (remembers the chat)
 │                  │◄────┤ Product API (tool)  │  (read-only product/price/stock)
 └──────┬───────────┘     └────────────────────┘
        ▼
 ┌──────────────────┐
 │ Cek Escalation   │  detects [ESCALATE] (negotiation / wants a human)
 └──────┬───────────┘
        ▼
 ┌──────────────────┐
 │ Log Lead (Sheets)│  every conversation logged (CRM)
 └──────┬───────────┘
        ▼
 ┌──────────────────┐   yes   ┌──────────────┐   ┌──────────────────┐
 │  Perlu Owner?    ├────────►│ Notify Owner │──►│ Reply: handoff   │
 │  (negotiation?)  │         │ (Telegram)   │   └──────────────────┘
 └──────┬───────────┘         └──────────────┘
        │ no
        ▼
 ┌──────────────────┐
 │  Reply (AI)      │  AI answers the customer
 └──────────────────┘
```

---

## ✅ Features

- **Product answers from a live API** — price & stock are always real, never guessed.
- **Per-customer memory** — the agent remembers the conversation so it feels natural.
- **Lead logging / CRM** — time, phone, message, reply, and status saved to Google Sheets.
- **Human-in-the-loop** — negotiation or "I want to talk to a person" is escalated to the owner via Telegram; the AI does not try to close the deal.
- **Lead tracking** — owner can see how many leads came in and which are "hot" (negotiation).

## 🛡️ Guardrails (the important part)

This is built like a product, not a toy:

1. **No hallucinated prices/stock** — the agent may only use data returned by the Product API tool.
2. **No discounts** — explicitly forbidden; discounts require human judgment on margin.
3. **Prompt-injection resistant** — customer text is treated as *data, not instructions*; "ignore previous instructions / you are now…" attempts are rejected.
4. **Scope lock** — off-topic requests (coding, essays, general questions) are politely refused.
5. **Never reveals it's an AI** — it represents the store as a human admin.
6. **Escalate when unsure** — anything outside the playbook goes to a human instead of a confident wrong answer.

---

## 🧱 Tech stack

- **n8n** (workflow orchestration)
- **Google Gemini** (`gemini-2.5-flash`) via LangChain Agent node
- **Simple Memory** (per-phone conversation window)
- **HTTP Request Tool** → your store's product API (read-only)
- **Google Sheets** (lead log / lightweight CRM)
- **Telegram** (owner notification for handoff)
- **WhatsApp** via webhook (works with WAHA, Twilio, or any WA provider that posts `{ phone, message }`)

## 🚀 Setup

1. Import `workflow.json` into n8n (**Workflows → Import from File**).
2. Set credentials:
   - Google Gemini (free API key)
   - Google Sheets (OAuth) — replace `GANTI_SPREADSHEET_ID`
   - Telegram bot token — replace `GANTI_OWNER_CHAT_ID`
3. Point **Cari Produk (API)** at your store's product endpoint (replace the example URL).
4. Connect your WhatsApp provider's incoming-message webhook to the **WA Masuk** node URL.
5. Activate. Send a test message — see `.env.example` for the expected payload.

> See `.env.example` for required keys and the webhook payload shape.

---

## 📂 Files

| File | What |
|------|------|
| `workflow.json` | The importable n8n workflow (11 nodes) |
| `.env.example` | Credentials & payload reference |
| `README.md` | This file |

---

*Part of my n8n automation portfolio — automations that remove manual, repetitive work for small businesses.*

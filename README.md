---
title: "🚨 AI Customer Churn Risk Savior"
emoji: "🚀"
colorFrom: "red"
colorTo: "yellow"
sdk: "docker"
app_file: "app_simple.py"
pinned: false
python_version: "3.9"
---

# AI Customer Churn Risk Savior

Scores support tickets for churn risk with GPT 4o mini and escalates high risk cases to Slack and Jira.

**Status:** Working prototype | **Stack:** Python, n8n, GPT 4o mini | **Run:** `python app_simple.py`

[What It Does](#what-it-does) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

## What It Does

* **Risk scoring:** Rates an incoming support ticket on a 0 to 100 churn risk scale with structured output from GPT 4o mini in the n8n workflow design.
* **Routing:** Sends high, medium, and low risk cases down separate action paths, with high risk cases escalated to Slack and Jira.
* **Demo interface:** Serves a static demo page through `app_simple.py`, a small Python HTTP server with no extra dependencies.
* **Streamlit variant:** Presents the same triage flow in `app.py` for local exploration.

The repo holds the demo interfaces and setup documentation. The live n8n workflow and its Slack, Jira, and OpenAI credentials live outside this repo, so response time and revenue claims from earlier drafts are not repeated here.

## Quickstart

```bash
python app_simple.py
```

Open the local address printed at startup to view the demo page. Setup notes for the n8n path sit in `docs/SETUP.md`, and the API shape is documented in `docs/API.md`.

## Project Structure

```text
app_simple.py       Static demo server with no extra dependencies
app.py              Streamlit variant of the triage interface
index.html          Demo page markup
docs/API.md         Request and response shape
docs/SETUP.md       Workflow setup notes
requirements.txt    Dependency notes
LICENSE             MIT License text
```

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.

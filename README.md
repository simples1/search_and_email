# Deep Research Agent with Email Summaries

An end-to-end deep research system that plans web searches, executes them concurrently, synthesizes findings into a structured report, and emails the results using SendGrid. Progress and results are streamed live through a Gradio UI.

---

## Features

- Multi-step research planning using an LLM planner
- Parallel web searches for speed and depth
- Automated report synthesis in Markdown
- Email delivery via SendGrid
- Full execution tracing with OpenAI Traces
- Live progress streaming UI (Gradio)
- Fully asynchronous architecture

---


## Core Components

### ResearchManager

Orchestrates the full research lifecycle:
- Creates execution traces
- Plans searches
- Executes searches concurrently
- Writes the final report
- Sends the report via email
- Streams progress updates

---

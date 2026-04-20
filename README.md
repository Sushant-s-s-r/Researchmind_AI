# Researchmind_AI
Research Mind_AI is an intelligent research assistant that uses AI and data analytics to simplify information discovery, automate analysis, and generate meaningful insights. It aims to bridge the gap between raw data and actionable knowledge through smart algorithms and intuitive design.
# ResearchMind AI 🧠
### Autonomous Multi-Agent Research System — Agentic AI Capstone Project

---

## Overview

ResearchMind AI is a browser-based agentic application that deploys a **five-stage autonomous agent pipeline** powered by the Anthropic Claude API. Enter any research topic, and the agent network plans, searches the web, analyzes findings, synthesizes them, and produces a complete structured report — all autonomously.

---

## How to Run

1. Open `index.html` in any modern browser (Chrome, Firefox, Edge)
2. The app runs entirely client-side — no server or build step needed
3. The Claude API key is handled server-side via `api.anthropic.com`

> **Note:** For the web search tool to work, your deployment must support the Anthropic API proxy (as in the claude.ai environment). For local testing, you can swap in your own API key in the fetch headers.

---

## Agent Pipeline

```
User Query
    │
    ▼
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌───────────────┐     ┌────────────┐
│  Planning   │────▶│   Search     │────▶│   Analysis   │────▶│  Synthesis    │────▶│   Report   │
│   Agent     │     │   Agent      │     │   Agent      │     │   Agent       │     │  Renderer  │
│             │     │ (web search) │     │              │     │               │     │            │
└─────────────┘     └──────────────┘     └──────────────┘     └───────────────┘     └────────────┘
```

---

## Features

- ✅ Five-stage autonomous agent pipeline
- ✅ Real-time web search via Anthropic's `web_search` tool
- ✅ Live animated pipeline status tracker
- ✅ Terminal-style agent activity log
- ✅ Configurable modes: Deep Analysis, Cite Sources, Confidence Score
- ✅ Animated confidence bar charts
- ✅ One-click copy & new research session
- ✅ Zero-dependency single HTML file

---

## Tech Stack

| Layer | Technology |
|---|---|
| AI Engine | Anthropic Claude API (claude-sonnet-4) |
| Web Search | web_search_20250305 tool |
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Fonts | Google Fonts (Fraunces, Syne, DM Mono) |
| Deployment | Static HTML |

---

## File Structure

```
researchmind/
├── index.html              ← Main application
├── README.md               ← This file
├── docs/
│   └── ResearchMind_AI_Documentation.pdf  ← Project documentation
└── generate_pdf.py         ← Script used to generate the PDF
```

---

## Project Details

- **Program:** Agentic AI Capstone
- **Submission Date:** April 21, 2026
- **Student:** [Sushant singh] | Roll: [2330437]

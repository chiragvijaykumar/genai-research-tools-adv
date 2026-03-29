---
layout: default
title: Pre-Workshop Activities
nav_order: 2
---

# Pre-Workshop Activities

## What you'll do in the workshop

During the live session, you will:

* Install and run a **local large language model** on your own laptop using GPT4All
* Query **your own documents** privately using GPT4All's LocalDocs plugin
* Analyze a **spreadsheet** with local AI and evaluate the results
* Run a **sentiment analysis script** on free-text survey responses using Python
* Use **NotebookLM** to identify themes and synthesize findings across research sources

By the end, you'll have a working local AI setup on your laptop and a clear sense of when to use local vs. cloud-based tools for research.

---

## What to bring

* A **laptop** with at least 8GB of RAM — required for running local language models at a usable speed
* Your **Google account** credentials for NotebookLM (Activity 5)
* **2–3 of your own documents** you're comfortable using for practice (PDFs or plain text files work best)
* (Optional) A **spreadsheet** of your own data to try in Activity 3
* (Optional) A set of **free-text survey responses** to use in Activity 4 instead of the sample data

> **Not sure if your laptop meets the requirements?** GPT4All requires at least 8GB of RAM. If your machine has less, the model will still run but may be very slow. Contact the instructor before the workshop if you're unsure.

---

## Pre-workshop checklist

Complete these steps before the session:

1. Review UVic's guidance on generative AI in research — this is especially important for this workshop since you'll be working with research data:
   * [Generative AI in research at UVic](https://www.uvic.ca/research-innovation/strategic-initiatives/gen-ai-in-research/index.php)
   * [Tri-Agency guidance on AI use in research development and review](https://science.gc.ca/site/science/en/interagency-research-funding/policies-and-guidelines/use-generative-artificial-intelligence-development-and-review-research-proposals/guidance-use-artificial-intelligence-development-and-review-research-grant-proposals)

2. Watch this short overview of GPT4All (3 min):
   * [Here's Why GPT4All Could Be A Real Game-Changer](https://www.youtube.com/watch?v=XNRcjdfkADI)

3. (Optional but recommended) Download GPT4All before the session so you're not waiting for a large install during workshop time:
   * [Mac download](https://gpt4all.io/installers/gpt4all-installer-darwin.dmg)
   * [Windows download](https://gpt4all.io/installers/gpt4all-installer-win64.exe)

---

## Data safety — read this before the workshop

This workshop involves working with your own documents and data. Before you bring anything:

| Data type | Can you use it in this workshop? | Notes |
|---|---|---|
| **Your own published research** | Yes | Safe for both local and cloud tools |
| **Draft papers or reports** | Yes, with care | Local tools only if not ready to share |
| **Interview transcripts (anonymized)** | Local tools: yes. NotebookLM: check your ethics approval | NotebookLM processes data on US servers — disclose in ethics application |
| **Raw survey responses with names/IDs** | **Redact first** | Replace names with `[Person_A]`, IDs with `[ID_###]` before uploading |
| **Confidential or sensitive research data** | **Local tools only** | Never upload to cloud-based tools without explicit ethics approval |

**Key rule:** If your research ethics approval does not mention cloud-based AI tools, use GPT4All (local) only for that data. NotebookLM processes data on servers in the United States — this must be disclosed to participants and noted in your ethics application.

---

## When to use local vs. cloud tools

This is the central question of this workshop. Here is a quick reference:

* **Use GPT4All (local)** when: data is sensitive, confidential, or not yet approved for cloud processing; you need to work offline; your ethics application doesn't cover cloud AI.
* **Use NotebookLM (cloud)** when: data is already public or ethics-approved for cloud use; you need higher accuracy and source-grounded citations; you're synthesizing across multiple documents.
* **Use general-purpose cloud tools (ChatGPT, Copilot, Gemini)** when: the task doesn't involve sensitive data; you need maximum capability for general research tasks.

---

## Tools used in this workshop

| Tool | Purpose | Requires internet? | Free? |
|---|---|---|---|
| [GPT4All](https://gpt4all.io/) | Local LLM — runs entirely on your laptop | No | Yes |
| [NotebookLM](https://notebooklm.google/) | Source-grounded document analysis | Yes | Yes |
| Python | Sentiment analysis scripting | No (after setup) | Yes |

[NEXT STEP: Introduction to Hands-On Activities](activities-intro.html)

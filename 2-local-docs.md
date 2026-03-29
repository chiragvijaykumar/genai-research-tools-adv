---
layout: default
title: 2 - GenAI for Local Docs
nav_order: 4
parent: Workshop Activities
---

# Query Your Own Documents Privately with GPT4All

![LocalDocs plugin install](images/2-local-docs.gif)

In this activity you'll use GPT4All's **LocalDocs plugin** to ask questions about a folder of documents on your own laptop. The documents never leave your machine — making this one of the few ways to use AI on sensitive or unpublished research data without cloud exposure.

> **Why this matters for research:** Most GenAI tools send your data to remote servers. If you're working with interview transcripts, unpublished findings, confidential reports, or data not yet covered by your ethics approval, LocalDocs lets you get AI assistance without that disclosure burden.

If you get stuck at any point, ask the instructor.

---

## Learning goals

By the end of this activity, you will be able to:

* Set up a **LocalDocs collection** pointing to a folder of your own documents.
* Write **effective prompts** for querying a local document repository.
* **Evaluate responses** for accuracy, omissions, and hallucinations against the source documents.
* Identify the **limitations of LocalDocs** and know when a different tool would serve you better.

---

## How LocalDocs works

LocalDocs uses a technique called **Retrieval Augmented Generation (RAG)**. When you ask a question, GPT4All:

1. Searches your document folder for the most relevant text chunks.
2. Inserts those chunks into the context of your prompt.
3. Uses the language model to generate a response based on that context.

**What LocalDocs can do:**
* Answer questions about the content of documents in your specified folder.
* Query across multiple documents at once.
* Work with `.txt`, `.md`, `.rst`, and `.pdf` files.

**What LocalDocs cannot do:**
* Answer general metadata questions (e.g., "What documents do you have?").
* Reliably summarize a single full document end-to-end.
* Access documents outside the folder you specify.
* Work with Word `.docx` files — convert these to PDF or `.txt` first.

---

## 1) Prepare your document folder

Before setting up LocalDocs, prepare a folder of documents to query.

**Option A — Use your own documents (recommended):**
* Create a folder on your Desktop called `local-docs-workshop`.
* Copy 3–5 PDFs or plain text files into it — course readings, research papers, reports, or any documents you're working with.
* Make sure none of the documents contain data you're not comfortable having processed locally by your own machine.

**Option B — Use the sample documents:**
* Download these three sample journal articles and save them to a folder called `local-docs-workshop` on your Desktop:
  * [Document 1](https://uviclibraries.github.io/genai-research-tools-adv/images/badge-article.pdf)
  * [Document 2](https://uviclibraries.github.io/genai-research-tools-adv/images/badge-article-2.pdf)
  * [Document 3](https://uviclibraries.github.io/genai-research-tools-adv/images/badge-article-3.pdf)

> **File format reminder:** LocalDocs only supports `.txt`, `.md`, `.rst`, and `.pdf`. If you have Word documents, right-click → Save As → PDF before adding them to the folder.

---

## 2) Create your LocalDocs collection

1. Open GPT4All on your laptop.
2. Click the **LocalDocs** button near the bottom of the left navigation bar.
3. Click the green **+ Add Collection** button in the top right.

   ![LocalDocs buttons](images/2-local-docs-1.png)

4. Fill in the fields:
   * **Name:** Give it a descriptive name, e.g. `Workshop Research Docs` or the name of your project.
   * **Folder:** Click **Browse** and navigate to the `local-docs-workshop` folder you created in Step 1.
5. Click **Create Collection**.

GPT4All will now index all the documents in that folder. This may take 1–2 minutes depending on how many documents you added and the size of your files. You'll see a progress indicator — wait until it finishes before moving on.

> **Note:** You can create multiple LocalDocs collections for different projects. Each collection points to a different folder.

---

## 3) Connect LocalDocs to your chat

1. Click the green **Chats** button near the top of the left navigation bar.
2. Click the **LocalDocs** button on the top right of the application window.
3. Check the **checkbox** beside your collection name to activate it.
4. Confirm your model is set to **Llama 3.2 8B Instruct** (or whichever model you prefer) using the dropdown at the top.

   ![Select a LocalDocs Repository](images/2-local-repo.png)

You're now ready to query your documents.

---

## 4) Query your documents — structured practice

Work through these prompts in order. After each response, evaluate it against the source documents before moving to the next.

**Prompt 1 — Broad overview**
```
What are the main topics covered across the documents in this collection?
List them as a bullet point summary with one sentence per topic.
```

Evaluation questions:
* Does the list match what you know is in the documents?
* Are there any major topics missing?
* Did it invent any topics that aren't actually in the documents?

---

**Prompt 2 — Specific factual question**

Write a question about something specific you know is covered in one of your documents. For example, if using the sample articles:
```
What evidence do the documents provide about the relationship between
digital badges and student employment outcomes?
```

Or write your own based on your actual documents:
```
[Your specific question about content you know is in your documents]
```

Evaluation questions:
* Is the answer accurate based on what the documents actually say?
* Did GPT4All cite which document the information came from?
* Is anything missing or distorted?

---

**Prompt 3 — Cross-document synthesis**
```
What themes or ideas appear across more than one document in this
collection? Identify 2–3 shared themes and note which documents
support each one.
```

Evaluation questions:
* Are the identified themes genuinely present in multiple documents?
* Did it correctly attribute themes to the right documents?
* Did it miss any obvious connections between documents?

---

**Prompt 4 — Identifying gaps**
```
Based on the documents in this collection, what important questions
or topics are NOT addressed that you would expect to find in research
on this subject?
```

> **Reflection:** This is a harder task for a local model. How well did it identify genuine gaps vs. just generating plausible-sounding gaps that may not be real?

---

## 5) Evaluate accuracy — verification workflow

For any response you plan to use in real work, run this quick verification:

**Step 1 — Ask for the source**
```
Which specific document and section did you draw that last answer from?
Quote the relevant passage directly.
```

**Step 2 — Check it yourself**
* Open the document GPT4All cited.
* Find the passage it quoted.
* Ask: does the passage actually support the claim? Is the quote accurate?

**Step 3 — Note any errors**
Keep a running log:

| Prompt | Claim made | Source cited | Verified? | Error / omission |
|---|---|---|---|---|
| | | | | |

**Step 4 — Ask for a correction**
```
The passage you cited does not actually support that claim. Please
re-read the documents and provide a corrected answer, or say
"NOT FOUND IN DOCUMENTS" if the information is not there.
```

> **Important habit:** LocalDocs reduces hallucinations compared to general prompting, but does not eliminate them. A local model can still misread, misattribute, or confabulate. Always verify before using output in research.

---

## 6) Know the limits — when to use a different tool

After working with LocalDocs, you should have a clear sense of where it works well and where it doesn't. Use this decision framework:

| Situation | Best tool |
|---|---|
| Sensitive data, no cloud ethics approval | GPT4All + LocalDocs ✓ |
| Need accurate inline citations you can click | NotebookLM |
| Large collection of PDFs, fast synthesis needed | NotebookLM |
| Working offline with no internet | GPT4All + LocalDocs ✓ |
| Need to summarize a single full document | NotebookLM (LocalDocs struggles with this) |
| Data is public, accuracy is critical | Cloud tool (Copilot, ChatGPT, Claude) |

---

## Self-check (2 min)

* Did you create a LocalDocs collection and successfully connect it to a chat?
* Did you run at least **three prompts** and evaluate each response against the source documents?
* Did you find at least **one error or omission** in GPT4All's responses?
* Can you explain in one sentence when you would use LocalDocs instead of NotebookLM?

---

## Badge evidence

Save a screenshot of:
1. Your completed verification log table from Section 5 showing at least one verified and one flagged claim.
2. Your answer to: "When would I use LocalDocs instead of NotebookLM?" — written in your own words.

---

[NEXT STEP: Local Excel Chat](3-local-excel-chat.html)

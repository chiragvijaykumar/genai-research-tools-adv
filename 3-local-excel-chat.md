---
layout: default
title: 3 - Local Excel Chat
nav_order: 5
parent: Workshop Activities
---

# Analyze Spreadsheets Privately with GPT4All

![GPT4All Excel chat](images/3-excel-chat.gif)

In this activity you'll attach a Microsoft Excel spreadsheet directly to a GPT4All conversation and use a local language model to summarize, query, and generate insights from the data — all without sending your data to a cloud server.

> **Why this matters for research:** Spreadsheets often contain unpublished data, participant responses, or financial information that shouldn't go to a cloud tool. GPT4All lets you get AI-assisted analysis of that data while keeping it entirely on your machine. The trade-off is capability — local models are less powerful than cloud tools, so knowing their limits is as important as knowing their strengths.

If you get stuck at any point, ask the instructor.

---

## Learning goals

By the end of this activity, you will be able to:

* Attach a spreadsheet to a GPT4All conversation and generate an initial summary.
* Write **structured prompts** that produce useful analytical output from tabular data.
* **Evaluate the accuracy** of GPT4All's numerical and statistical claims against the raw data.
* Identify the **limits of local models** for quantitative data analysis and know when to use a different tool.

---

## 1) Get your spreadsheet ready

**Option A — Use the sample spreadsheet (recommended for first run):**
* Download the [example spreadsheet](images/workshop-stats.xlsx) and save it somewhere easy to find (e.g., your Desktop).

**Option B — Use your own spreadsheet:**
* Use any `.xlsx` file you're comfortable working with.
* If it contains sensitive data, confirm you're comfortable with it being processed locally by your own machine.
* Keep it under ~500 rows for best results — very large spreadsheets can overwhelm a local model.

> **Format note:** GPT4All works best with `.xlsx` files. If your data is in Google Sheets, download it as Excel first (File → Download → Microsoft Excel).

---

## 2) Attach the spreadsheet and get an overview

1. Open GPT4All and make sure you're in the **Chats** view.
2. Confirm your model is set to **Llama 3.2 8B Instruct** using the dropdown at the top.

   ![Chat window](images/3-chat-window2.png)

3. Click the **paperclip / attach** icon in the chat input area and select your spreadsheet.

   ![Attach spreadsheet](images/3-attach_spreadsheet.png)

4. Run this opening prompt:
```
I have attached a spreadsheet. Before analyzing it, please:
1. Describe the structure of the data (number of rows, columns, and what each column appears to contain).
2. Identify any obvious data quality issues (missing values, inconsistent formats, outliers).
3. List 3 questions this dataset could help answer.
Do not perform any calculations yet.
```

   ![Spreadsheet summary](images/3-spreadsheet_summary.png)

**Evaluate the response:**
* Open your spreadsheet and compare GPT4All's description to what you actually see.
* Did it correctly identify the number of columns? The data types?
* Did it flag any real data quality issues, or invent ones that don't exist?

> **Key insight:** Always verify the structural description first. If a local model misreads the structure of your data, every subsequent analysis will be built on a wrong foundation.

---

## 3) Generate a summary and insights

Now ask for an actual analysis. Run these prompts one at a time and evaluate each before moving to the next.

**Prompt 1 — Overall summary**
```
Summarize the key findings from this spreadsheet in 150–200 words.
Identify the 3 most important patterns or trends in the data.
Use plain language suitable for a non-technical audience.
```

Evaluation:
* Do the patterns it identified actually exist in the data?
* Are the numbers it mentions accurate? Open the spreadsheet and check.
* Is anything important missing from the summary?

---

**Prompt 2 — Specific analytical question**

Write a question about something specific in your data that you can verify. For example, using the sample spreadsheet:
```
Which workshop had the highest average attendance across all sessions?
Show your reasoning step by step before giving the final answer.
```

Or write your own based on your actual data:
```
[Your specific analytical question about your spreadsheet data]
```

Evaluation:
* Did it get the right answer?
* Did asking it to "show reasoning step by step" help catch any errors?
* If it got it wrong, where did the reasoning break down?

---

**Prompt 3 — Comparison**
```
Compare the top and bottom performing entries in this dataset.
What factors might explain the difference? Note any assumptions
you are making that are not directly supported by the data.
```

Evaluation:
* Are the top and bottom entries it identified actually correct?
* Did it clearly flag its assumptions vs. what the data actually shows?
* Did it speculate beyond what the data supports?

---

**Prompt 4 — Recommendations**
```
Based on this data, suggest 2–3 actionable recommendations.
For each recommendation, cite the specific data point or trend
that supports it. If the data is insufficient to support a
recommendation, say so explicitly.
```

> **Reflection:** This is the highest-risk prompt for a local model. It requires the model to make judgments, not just describe data. How well did it distinguish between what the data supports and what it was speculating about?

---

## 4) Stress-test the model — find its limits

Local models with ~8 billion parameters handle descriptive tasks reasonably well but struggle with precise calculations. This section helps you find where your model breaks down.

**Numerical accuracy test**
```
What is the sum of the [column name] column? Show each value
you are adding together and the running total.
```

Open your spreadsheet and use a SUM formula to verify the answer. Note whether GPT4All:
* Got the right answer
* Got close but slightly wrong
* Got completely wrong
* Refused to calculate and suggested you use a formula instead

**Multi-step calculation test**
```
Calculate the percentage change between the highest and lowest
values in the [column name] column. Show your working.
```

> **Key lesson:** Local models are not calculators. For any task requiring precise arithmetic, always verify with the spreadsheet's own formulas. Use GPT4All for pattern recognition, summarization, and interpretation — not for arithmetic you'll stake research conclusions on.

---

## 5) When to use GPT4All vs. other tools for spreadsheet analysis

| Task | GPT4All (local) | Microsoft Copilot | Python / R |
|---|---|---|---|
| Summarize data in plain language | Good | Excellent | Requires coding |
| Identify patterns and trends | Moderate | Excellent | Excellent |
| Precise calculations and statistics | Poor — verify everything | Good | Excellent |
| Sensitive / unpublished data | Safe ✓ | Sends to cloud | Safe (local) ✓ |
| Large datasets (1000+ rows) | Slow / unreliable | Good | Excellent |
| Needs citations back to source | No | Partial | No |

> **Reflection:** Given this comparison, what is the most appropriate use case for GPT4All spreadsheet analysis in your own research workflow?

---

## 6) Try with your own spreadsheet

If you used the sample data above, now try the same workflow with a spreadsheet of your own:

1. Attach your own `.xlsx` file.
2. Run the structural description prompt from Section 2 first.
3. Verify the structure, then run one specific analytical question you actually need answered.
4. Verify the answer manually using spreadsheet formulas.

> **If you don't have a spreadsheet handy:** Think of a dataset you regularly work with — workshop attendance, survey results, budget data, lab measurements. What would you most want to ask it if you could do so privately?

---

## Self-check (2 min)

* Did you verify GPT4All's **structural description** of your spreadsheet against the actual file?
* Did you find at least **one numerical error** or limitation in its analysis?
* Can you clearly explain when you would use GPT4All for spreadsheet analysis vs. when you would use a different tool?
* Did you try the **stress-test prompts** in Section 4?

---

## Badge evidence

Save a screenshot of:
1. A response where GPT4All made a **numerical error** — with your correction noted beside it.
2. Your completed **tool comparison decision** from Section 5 — which tool would you use for your own spreadsheet data, and why?

---

[NEXT STEP: Local Sentiment Analysis](4-local-sentiment-analysis.html)

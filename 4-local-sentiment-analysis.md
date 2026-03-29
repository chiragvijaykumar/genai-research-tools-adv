---
layout: default
title: 4 - Local Sentiment Analysis
nav_order: 6
parent: Workshop Activities
---

# Sentiment Analysis with GPT4All and Python

![Sentiment Analysis Visualization](images/4-sentiment-analysis-visual.jpg)

Manually coding the sentiment of hundreds or thousands of free-text responses — survey comments, social media posts, interview excerpts — is one of the most time-consuming tasks in qualitative research. In this activity you'll use GPT4All combined with a short Python script to automate that process entirely on your own laptop, with no data leaving your machine.

> **Why this matters for research ethics:** When participant responses contain identifying information or sensitive opinions, sending them to a cloud tool may require explicit disclosure in your ethics application. Running the analysis locally with GPT4All eliminates that requirement in most cases — check with your ethics board to confirm.

If you get stuck at any point, ask the instructor.

---

## Learning goals

By the end of this activity, you will be able to:

* Run a **manual sentiment analysis test** in GPT4All and evaluate the result critically.
* Install **Python** and the GPT4All Python library on your laptop.
* Create and run a **Python script** that performs sentiment analysis on a list of survey responses.
* Extend the script to read from a **CSV file** — the format most survey tools export to.
* Identify the **limitations** of automated sentiment analysis and explain when human review is still required.

---

## Why sentiment analysis? A research context

Sentiment analysis classifies text into categories — typically Positive, Neutral, or Negative — to help researchers identify patterns across large volumes of qualitative data. Common use cases include:

* Workshop or course evaluation feedback
* Social media posts about a research topic or event
* Open-ended survey responses
* Interview transcript excerpts

**Pros of using local GenAI for sentiment analysis:**
* Processes large volumes of text far faster than manual coding
* Runs entirely on your laptop — no cloud disclosure needed
* Can extract themes and summaries beyond simple sentiment labels

**Cons — be honest about these with yourself and your research audience:**
* Struggles with sarcasm, irony, and culturally specific expressions
* Inherits biases from training data — may misclassify responses from underrepresented groups
* Results are probabilistic, not definitive — always validate a sample manually
* ~8B parameter local models are less accurate than larger cloud models

---

## 1) Manual sentiment analysis test in GPT4All

Before writing any code, test GPT4All's sentiment analysis capability manually so you know what to expect from the automated script.

1. Open GPT4All and start a new chat.
2. Confirm the model is set to **Llama 3.2 8B Instruct**.
3. Copy and paste this prompt:
```
Analyze the following survey response to determine the overall sentiment
of the participant feedback. Use only these categories: Positive, Neutral,
or Negative. Then provide a bullet list of specific reasons for your
classification.

Here is the survey response: "I appreciated the reminders that everyone
is working at their own pace. I would have preferred an introduction that
addressed simple questions for beginners - while more advanced students
could continue on with the workbook. I spent some time waiting for my
turn to ask yet another simple question."
```

![GPT4All manual sentiment analysis example](images/4-gpt4all-manual-2.png)

**Evaluate the response:**

| Question | Your observation |
|---|---|
| What sentiment did it assign? | |
| Do the stated reasons support that classification? | |
| How would you have classified it? | |
| Did it miss any nuance in the response? | |

> **Reflection:** This response contains both positive and negative elements — which makes it genuinely ambiguous. Does GPT4All handle that ambiguity well, or does it force a clean classification that oversimplifies the feedback?

---

## 2) Install Python

Python is the programming language we'll use to automate sentiment analysis across many responses at once.

> **UVic employees:** You may need to use a personal computer for this activity if your work laptop restricts software installation. Check with IT or ask the instructor.

**Mac:**
1. Go to [python.org/downloads/macos](https://www.python.org/downloads/macos/) and download the latest version.
2. Open the downloaded file and follow the installation prompts.

**Windows:**
1. Click the Windows logo (Start menu) or press the Windows key.
2. Type **Microsoft Store** and open it.
3. Search for **Python** and click **Get** beside the latest version.

**Verify the installation worked:**
* Mac: Open Terminal (Command + Space → type "terminal" → Enter) and type `python3 --version` then press Enter. You should see a version number.
* Windows: Open Command Prompt (Start → type "cmd" → Enter) and type `python --version` then press Enter. You should see a version number.

> **If you see an error instead of a version number**, ask the instructor before moving on — everything else in this activity depends on Python working correctly.

---

## 3) Install the GPT4All Python library

This library lets Python scripts talk directly to the GPT4All models on your laptop.

**Mac — open Terminal and run these two commands one at a time:**
```
python3 -m pip install --upgrade pip
pip install gpt4all
```

**Windows — open Command Prompt and run:**
```
python3.exe -m pip install gpt4all
```

> **If you see a "permission denied" error on Mac**, try adding `--user` to the end of the pip install command:
> `pip install gpt4all --user`

> **If you see "pip not found" on Windows**, try `py -m pip install gpt4all` instead.

Wait until the installation finishes (you'll see "Successfully installed gpt4all" or similar) before moving on.

---

## 4) Install a code editor

You need a text editor that understands Python. If you already have one you prefer (VS Code, PyCharm, etc.), use it and skip to Section 5.

If not:
1. Download [Visual Studio Code](https://code.visualstudio.com/download) for your operating system.
2. Open the installer and follow the prompts.
3. Open VS Code once installed — you should see a welcome screen.

---

## 5) Create your first sentiment analysis script

This script runs sentiment analysis on four sample survey responses hardcoded directly in the Python file — the simplest possible setup to confirm everything is working.

**Step 1 — Create a project folder**

* Mac: Open Finder → Documents → New Folder → name it `sentiment-analysis`
* Windows: Open File Explorer → navigate to `C:\` → New Folder → name it `sentiment-analysis`

**Step 2 — Create the script file**

1. In VS Code, click **Open Folder** and select your `sentiment-analysis` folder.
2. Go to **File → New Text File**.
3. Click **Select a language** and choose **Python**.
4. Go to **File → Save As** and name the file `analysis.py`.

**Step 3 — Paste this code into analysis.py**
```python
from gpt4all import GPT4All
import csv

# Load the language model — downloads 4.66GB on first run, cached after that
model = GPT4All("Meta-Llama-3-8B-Instruct.Q4_0.gguf")

# The sentiment analysis prompt — adjust categories or instructions here
prompt = (
    "Analyze the following survey response to determine the overall sentiment "
    "of the instructor feedback. Use only these categories: Positive, Neutral, "
    "or Negative. Provide a bullet list of reasons for your classification. "
    "Here is the survey response: "
)

# Sample feedback — replace with your own responses for real research
feedback = [
    "After the workshop, I understand how the digital dashboard works. "
    "Thank you for offering this workshop.",

    "I arrived late after the intro and demo, and my experience was great. "
    "I would be better equipped had I came on time. Rich was very helpful "
    "and we were encouraged to reach out if we need additional support.",

    "I appreciated the reminders that everyone is working at their own pace. "
    "I would have preferred an introduction that addressed simple questions "
    "for beginners - while more advanced students could continue on with the "
    "workbook. I spent some time waiting for my turn to ask yet another "
    "simple question.",

    "I find when the instructors in your courses talk, that it interrupts my "
    "concentration when I am learning. Once the self-paced activity begins, "
    "could they speak once and tell us that they will put comments in the "
    "chat instead?"
]

# Run sentiment analysis on each response
with model.chat_session():
    for response in feedback:
        print("\nFeedback: " + response)
        print("Sentiment: " + model.generate(prompt + response, max_tokens=1024))
        print("_" * 60)
```

5. Save the file (**File → Save**).

**Step 4 — Run the script**

**Mac:**
```
cd ~/Documents/sentiment-analysis
python3 analysis.py
```

**Windows:**
```
cd C:\sentiment-analysis
python3 analysis.py
```

> **First run note:** The script needs to download the Llama model (~4.66GB) the first time it runs. This can take several minutes. After the first run, the model is cached and loads in seconds.

**Expected output:** After the model loads, you should see each piece of feedback followed by a sentiment classification and bullet-point reasoning. The whole run takes 30–90 seconds depending on your laptop's speed.

> **If you see an error about the model not found**, check that you downloaded **Llama 3.2 8B Instruct** in Activity 1. The model filename in the script must exactly match what GPT4All downloaded.

---

## 6) Evaluate the script's output

Once the script finishes, work through this evaluation:

| Response | GPT4All classification | Your classification | Match? | Notes on any discrepancy |
|---|---|---|---|---|
| Response 1 | | | | |
| Response 2 | | | | |
| Response 3 | | | | |
| Response 4 | | | | |

**Questions to consider:**
* Which responses were easy for the model to classify? Which were borderline?
* Did it handle the mixed-sentiment responses better or worse than the clearly positive/negative ones?
* What would happen if a response contained sarcasm? (Try adding one and re-running.)

---

## 7) Scale up — read feedback from a CSV file

Most survey tools (Google Forms, Qualtrics, SurveyMonkey) export data as CSV files. This script reads responses from a CSV instead of having them hardcoded.

**Step 1 — Download the sample data**

Download [feedback.csv](images/feedback.csv) and save it in your `sentiment-analysis` folder alongside `analysis.py`.

**Step 2 — Create a new script file**

1. In VS Code, go to **File → New Text File → Select language → Python**.
2. Save it as `analysis-csv.py` in the same `sentiment-analysis` folder.

**Step 3 — Paste this code**
```python
from gpt4all import GPT4All
import csv

# Load the language model
model = GPT4All("Meta-Llama-3-8B-Instruct.Q4_0.gguf")

# Prompt — asking for a single word to make batch output easier to parse
prompt = (
    "Analyze this survey response to determine the overall sentiment. "
    "Use only one of these categories: Positive, Neutral, or Negative. "
    "Respond with a single word only — no explanation. "
    "Here is the survey response: "
)

# Read responses from feedback.csv
feedback = []
with open('feedback.csv') as csvDataFile:
    csvReader = csv.reader(csvDataFile)
    for row in csvReader:
        feedback.append(row[0])

print("\n")

# Run sentiment analysis on each row
with model.chat_session():
    for response in feedback:
        print("Feedback: " + response)
        print("Sentiment: " + model.generate(prompt + response, max_tokens=1024) + "\n")
```

**Step 4 — Run the CSV script**

**Mac:**
```
cd ~/Documents/sentiment-analysis
python3 analysis-csv.py
```

**Windows:**
```
cd C:\sentiment-analysis
python3 analysis-csv.py
```

> **Reflection:** The CSV version asks for a single-word output instead of bullet-point reasoning. When would you want the verbose version (analysis.py) vs. the single-word version (analysis-csv.py) in a real research workflow?

---

## 8) Adapt for your own research data

If you have your own free-text survey responses or qualitative data, try running the analysis on them:

1. Export your data as a CSV with one response per row.
2. Save the CSV in your `sentiment-analysis` folder.
3. Update the filename in `analysis-csv.py` to match your file.
4. Change the sentiment categories in the prompt if your research uses different ones (e.g., Supportive / Opposed / Undecided).
5. Run the script and evaluate the results against your own knowledge of the data.

> **Ethics reminder:** Confirm your data is approved for local processing. If responses contain identifying information, redact them before running (replace names with `[Person_A]`, etc.).

---

## Self-check (2 min)

* Did Python install correctly and show a version number when you tested it?
* Did `analysis.py` run successfully and produce output for all four responses?
* Did `analysis-csv.py` run successfully and read from the CSV file?
* Did you complete the **evaluation table** in Section 6?
* Can you explain in one sentence why running this locally matters for research ethics?

---

## Badge evidence

Save a screenshot of:
1. Your terminal showing the output of `analysis.py` with all four responses classified.
2. Your completed **evaluation table** from Section 6 with at least one discrepancy noted between GPT4All's classification and your own.

---

[NEXT STEP: Qualitative Coding with NotebookLM](5-qual-coding.html)

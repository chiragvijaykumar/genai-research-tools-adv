---
layout: default
title: 1 - Local GenAI - Getting Started
nav_order: 3
parent: Workshop Activities
---

# Install GPT4All and Test a Local Language Model

![GPT4All in action](images/1-gpt4all-animation.gif)

In this activity you'll install GPT4All on your laptop, download a large language model, and run your first tests — comparing the results against what you already know to evaluate accuracy. You'll also install a second model and compare how the two handle the same prompts.

> **Why run AI locally?** A local model means your data, prompts, and outputs never leave your machine. No cloud server sees them. For researchers working with sensitive data, this changes what you can ethically do with AI — and what you need to disclose in an ethics application.

If you get stuck at any point, ask the instructor.

---

## Learning goals

By the end of this activity, you will be able to:

* Install GPT4All and at least one large language model on your laptop.
* Run a prompt and evaluate the response for **accuracy, omissions, and bias**.
* Compare two different local models on the same prompt and explain the differences.
* Describe the core **trade-off between local and cloud-based GenAI** for research purposes.

---

## 1) Install GPT4All

1. Download GPT4All for your operating system:
   * [Mac download](https://gpt4all.io/installers/gpt4all-installer-darwin.dmg)
   * [Windows download](https://gpt4all.io/installers/gpt4all-installer-win64.exe)

2. Install it:
   * **Mac:** Double-click the downloaded `.dmg` file, then double-click `gpt4all-installer-darwin` and follow the prompts.
   * **Windows:** Double-click the downloaded `.exe` file and follow the installation prompts.

> If you run into any problems during installation, ask the instructor before moving on.

---

## 2) Download your first language model

Now that GPT4All is installed, you need to download a language model before you can start prompting.

1. Open GPT4All.
2. Click the green **Find models** button on the right side of the window.
3. Browse the available models. For this workshop we'll start with **Llama 3.2 8B Instruct** — one of the strongest models available at this size.
4. Click the green **Install** button beside it.

   ![Find Models button](images/1-find-models.png)

> **Note:** The download is approximately 4.3GB and may take several minutes depending on your connection speed. GPT4All recommends at least 8GB of RAM to run this model at a usable speed. Ask the instructor if you have questions about your hardware.

5. Once the download finishes, click the green **Chats** button in the left navigation bar.

---

## 3) Test the model's accuracy

Before trusting any AI tool with your research, you need to understand where it succeeds and where it fails. The best way to do this is to ask questions you already know the answers to.

**Step 1 — A general knowledge test**

1. Click the **Choose a model…** dropdown at the top of the window and select **Llama 3.2 8B Instruct**. Wait 10–60 seconds for it to load.

   ![Select the large language model](images/1-select-model.png)

2. Paste this prompt and review the response:
```
Why would someone want to attend the University of Victoria in Canada?
Why might the university not be a good fit for someone?
Provide citations for your claims.
```

   ![First prompt](images/1-first-prompt2.png)

3. Evaluate the response using this checklist:

   | Question | Your observation |
   |---|---|
   | Are the stated benefits accurate? | |
   | Does the "not a good fit" section mention housing costs and availability? | |
   | Are any of the citations real and verifiable? | |
   | What is missing that you would expect to see? | |

> **Key insight:** Local models often struggle with citations — they may invent plausible-sounding references that don't exist. This is a hallucination. Note how often it happens here.

**Step 2 — A topic you know well**

Ask a question about your own research area, home town, or a project you've completed. Pick something where you can personally evaluate the accuracy of the answer.
```
[Write your own question here about a topic you know well]
```

After reading the response, ask yourself:
* What did it get right?
* What did it get wrong or miss entirely?
* Would you have caught those errors if you didn't already know the topic?

> **Badge evidence:** Save a screenshot of this response with your written evaluation notes beside it.

---

## 4) Install and compare a second model

Different models have different strengths. Installing a second model lets you compare outputs side by side — a habit worth building before relying on any single model for research.

1. Click the green **Models** button in the left navigation bar.
2. Click **Add Model** in the top right.

   ![Download new Models](images/1-other-models.png)

3. Find **Nous Hermes 2 Mistral DPO** and click **Download**.

> **Note:** This is another 4.3GB download. While it downloads, continue reading the comparison framework below.

4. Once downloaded, close the model discovery window.
5. Switch to the **Nous Hermes 2 Mistral DPO** model using the dropdown at the top.
6. Run the **exact same University of Victoria prompt** from Step 1 again.

**Compare the two responses:**

| Criterion | Llama 3.2 8B Instruct | Nous Hermes 2 Mistral DPO |
|---|---|---|
| Accuracy of benefits listed | | |
| Mentions housing / cost of living? | | |
| Citation quality | | |
| Tone and detail level | | |
| Speed on your machine | | |

> **Reflection:** Which model performed better for this task? Is "better" always the same thing, or does it depend on what you're trying to do?

---

## 5) Understand the local vs. cloud trade-off

Now that you've seen what a local model can do, it's worth being clear-eyed about what it can't do.

**Run this prompt on GPT4All:**
```
What are the most significant limitations of running a large language
model locally on a consumer laptop compared to using a cloud-based
model like GPT-4 or Claude? Be specific about memory, speed,
knowledge cutoff, and accuracy.
```

Then ask the same question in a cloud tool (Copilot, ChatGPT, or Claude) and compare the answers.

> **Reflection:** Does the local model give an honest assessment of its own limitations? What does that tell you about using it for self-evaluation tasks in research?

---

## Self-check (2 min)

* Can you explain in one sentence why a researcher might prefer GPT4All over ChatGPT for a specific task?
* Did you find at least **one factual error or hallucination** in the model's output?
* Did you compare **two models** on the same prompt?
* Do you know how to switch between models in GPT4All?

---

## Badge evidence

Save a screenshot of:
1. Your "topic you know well" prompt and response, with a note identifying at least one error or omission.
2. Your completed comparison table from Section 4.

---

[NEXT STEP: GenAI for Local Documents](2-local-docs.html)

---
layout: default
title: 5 - NotebookLM Qualitative Coding
nav_order: 7
parent: Workshop Activities
---

# Qualitative Coding with NotebookLM

![Qualitative Coding Visualization](images/1-qualitative-coding.jpeg)

In this final activity you'll use NotebookLM to perform qualitative coding on interview transcripts and other research sources. Unlike the local tools in Activities 1–4, NotebookLM is cloud-based — which means it's more powerful and produces better results, but also means your data is processed on Google's servers in the United States. Choose your sources accordingly.

> **Ethics reminder:** If you are uploading interview transcripts or other participant data, confirm that your research ethics approval covers cloud-based AI processing. If it doesn't, use anonymized or publicly available sources for this activity, or use GPT4All locally instead.

If you get stuck at any point, ask the instructor.

---

## Learning goals

By the end of this activity, you will be able to:

* Import research sources into NotebookLM and generate an **initial thematic overview**.
* Use targeted prompts to **identify themes, patterns, and contradictions** across sources.
* **Synthesize findings** from multiple interviews or documents into a coherent summary.
* Use NotebookLM's **citation tools** to verify that identified themes are grounded in the source text.
* Save and organize verified insights as **reusable notes** within your notebook.
* Explain the **limitations** of AI-assisted qualitative coding and where human judgment remains essential.

---

## What is qualitative coding and why does it matter?

Qualitative coding is the process of systematically identifying and labeling themes, patterns, and ideas within unstructured text data — interviews, focus group transcripts, open-ended survey responses, fieldnotes, and so on. It is a core method in qualitative research.

Traditionally this is done manually, often using software like NVivo or Atlas.ti. It is rigorous but time-consuming. NotebookLM can accelerate the early stages — surfacing candidate themes, finding connections across sources, and flagging contradictions — but it cannot replace the interpretive judgment a researcher brings.

**Where NotebookLM helps:**
* Quickly generating a first pass of potential themes to react to
* Identifying which sources speak to the same idea
* Spotting contradictions between participants that you might miss on a first read
* Synthesizing across many sources faster than manual reading

**Where human judgment is still essential:**
* Deciding which themes are analytically meaningful vs. superficially common
* Interpreting ambiguous or culturally specific language
* Resolving contradictions — NotebookLM can find them, but you decide what they mean
* Ensuring the final codebook reflects your research questions, not just frequency of mention

---

## 1) Set up your notebook

1. Go to [notebooklm.google](https://notebooklm.google/) and sign in with your Google account.
2. Click **Create new** to start a fresh notebook.

   ![Create new notebook](images/5-NotebookLM1.png)

3. Name your notebook something descriptive — e.g., "Artist Interviews — Qualitative Coding" or the name of your own research project.

4. Add your first source. Click **Add source** and select **Website**, then paste this URL:

   `https://www.sadmag.ca/blog/2024/8/28/sell-out-a-series-5-questions-with-ziggy-mimloid`

   ![Add source](images/5-NotebookLM2.png)

5. Wait for NotebookLM to process the source. You'll see it appear in the Sources panel on the left when it's ready.

> **Using your own data instead:** If you have interview transcripts, upload them as PDF or plain text files using the **Upload** option instead of the website link. If they contain participant names or identifying details, either redact them first or confirm your ethics approval covers cloud processing.

---

## 2) Generate an initial overview

Before diving into themes, get a high-level sense of what the source contains.

1. Click the **Briefing doc** button in the Studio panel on the right (or in the chat window).

   ![NotebookLM interface](images/5-NotebookLM3.png)

2. Read the briefing doc that appears. Click its title to rename it something meaningful (e.g., "Overview — Ziggy Mimloid interview").

   ![Rename note](images/5-NotebookLM4.png)

3. Evaluate the briefing doc:
   * Does it capture the main topics of the interview?
   * What has it missed or oversimplified?
   * Are there any claims in the briefing doc you'd want to verify against the original?

> **Key habit:** Never use a briefing doc as your final output. Use it as a map that helps you ask better questions.

---

## 3) Explore themes with targeted prompts

Now use the chat to probe specific themes. Work through these prompts one at a time, evaluating each response before moving to the next.

**Prompt 1 — Initial theme identification**
```
What are the 3–5 most significant themes in this interview?
For each theme, provide:
- A one-sentence label
- 2–3 specific quotes or examples from the interview that support it
- A note on how central this theme is to the participant's overall perspective
```

Click the numbered citation markers in the response to verify each quote against the source text.

![Citation check](images/5-NotebookLM6.png)

**Prompt 2 — Participant's core tension or contradiction**
```
Does this participant express any internal tensions, contradictions,
or unresolved questions in their responses? Identify the most
significant one and quote the specific passages that reveal it.
```

> **Reflection:** Contradictions in qualitative data are often analytically rich — they reveal where a participant is navigating competing pressures or values. Did NotebookLM surface a genuine tension, or did it force one that isn't really there?

**Prompt 3 — Researcher-defined theme check**
```
I am researching how independent artists balance financial sustainability
with creative integrity. What evidence in this interview speaks to that
tension? Quote specific passages and note whether the participant frames
this as a problem, a resolved issue, or an ongoing negotiation.
```

Replace the research focus with your own if you're using different sources.

> **Key principle:** This prompt shows the right way to use NotebookLM for qualitative coding — you bring the research question, the tool finds the evidence. The theme comes from your framework, not from frequency of mention.

**Prompt 4 — What is NOT said**
```
Based on this interview, what topics or perspectives are notably absent
that you would expect to find in a discussion of this subject?
What might explain those absences?
```

> **Reflection:** This is a high-risk prompt for any AI tool. How well did NotebookLM distinguish between genuine analytical absences vs. simply topics that weren't raised in this particular interview?

---

## 4) Add a second source and synthesize

1. Click **Add source** and add this second interview:

   `https://www.sadmag.ca/blog/2024/8/28/sell-out-a-series-5-questions-with-anne-sueyeun-seol`

   ![Add second source](images/5-NotebookLM9.png)

2. Confirm both sources are selected in the Sources panel (both checkboxes ticked).

   ![Both sources selected](images/5-NotebookLM10.png)

3. Run these cross-source prompts:

**Prompt 5 — Shared themes**
```
What themes appear in both interviews? For each shared theme:
- Quote one passage from each interview that illustrates it
- Note whether the two participants approach the theme similarly or differently
```

**Prompt 6 — Contradictions across sources**
```
Where do these two interviews contradict or tension each other?
Identify the most significant point of difference and quote
the relevant passages from each source.
```

**Prompt 7 — Researcher synthesis**
```
Both participants are independent artists navigating commercial
pressures. How do their strategies for maintaining creative
integrity compare? What does the difference between their
approaches suggest about the factors that shape those strategies?
```

---

## 5) Verify and save your insights

Before saving anything as a usable research note, verify it.

**Verification workflow:**

1. For every theme or claim you want to keep, click its citation number.
2. Read the highlighted passage in the source panel.
3. Ask: does the passage actually support the claim as stated, or is NotebookLM overstating it?
```
   The passage you cited for [theme] does not fully support the claim
   as you stated it. Please restate the finding more precisely, staying
   closer to what the participant actually said.
```

4. Once verified, click **Save to note** on the corrected response.
5. Click the note title and rename it clearly — e.g., "Theme: financial sustainability — both sources — verified."

   ![Save to note](images/5-NotebookLM7.png)

---

## 6) Build a preliminary codebook

A codebook is a structured record of the themes you've identified, with definitions and evidence. Use NotebookLM to generate a first draft — then edit it critically.
```
Based on our analysis of both interviews, generate a preliminary
qualitative codebook with 4–6 codes. For each code provide:
- Code name (2–4 words)
- Definition (1–2 sentences describing what belongs in this code)
- Inclusion criteria (what should be coded here)
- Exclusion criteria (what should NOT be coded here, even if similar)
- 1–2 anchor quotes from the sources that exemplify this code

Format as a table.
```

**After generating the codebook:**
* Read every definition — are they specific enough to apply consistently?
* Check the anchor quotes — do they actually exemplify the code, or are they just vaguely related?
* Edit any definition that is too broad, too narrow, or unclear.
* Save the revised codebook as a note.

> **Reflection:** Would you feel confident handing this codebook to a research assistant and having them apply it consistently to new data? If not, what needs to be more precise?

---

## 7) Critical evaluation — what NotebookLM got right and wrong

Before ending this activity, take 5 minutes to critically assess the tool's performance on your specific data.
```
Reflect on the qualitative coding analysis we just completed.
Where do you think the AI-generated themes and synthesis were
most reliable? Where were they weakest or most likely to mislead
a researcher who accepted them uncritically?
```

Read the response and then write your own answer to the same question — based on what you actually observed during this activity. Compare the two.

---

## When to use NotebookLM vs. dedicated qualitative software

| Need | NotebookLM | NVivo / Atlas.ti |
|---|---|---|
| Quick first-pass theme identification | Excellent | Requires manual setup |
| Rigorous, auditable codebook | Starting point only | Purpose-built for this |
| Cross-source synthesis | Excellent | Good with setup |
| Longitudinal coding across 50+ sources | Limited | Excellent |
| Data stays on your machine | No (US servers) | Yes (local install) |
| Ethics disclosure required | Yes | Check with vendor |
| Cost | Free | Licensed software |

---

## Self-check (2 min)

* Did you **verify at least three citations** by clicking them and reading the source passage?
* Did you produce themes using **your own research question** as the frame (Prompt 3), not just accepting what the model surfaced automatically?
* Did you generate and critically edit a **preliminary codebook**?
* Can you identify at least **one place where NotebookLM oversimplified** or missed something important?
* Do you have a clear sense of **when you would use NotebookLM** vs. manual coding or dedicated qualitative software?

---

## Badge evidence

Save a screenshot of:
1. Your **preliminary codebook table** with at least one definition you edited after the initial generation.
2. Your answer to the critical evaluation question in Section 7 — written in your own words, not copied from NotebookLM's response.

---

[NEXT STEP: Earn a Workshop Badge](informal-credentials.html)

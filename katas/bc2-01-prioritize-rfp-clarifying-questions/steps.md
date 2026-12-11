# 🧭 BC2-01 · Prioritize RFP clarifying questions with DIAL

📊 **Level:** Intermediate  
⏱️ **Time:** ~15 min  
🛠️ **Tools:** EPAM DIAL, <https://chat.lab.epam.com/> (fictional data only in this kata)  
👥 **Context:** Presales scoping for consultants, senior consultants and managers  
🔗 **Builds on:** Kata 6 (reusable prompts), Kata 4 (presales agent)

## ⚡ Challenge

You have two days to answer an RFP and your draft list has 10 questions. Some are already answered in the RFP, some are better written as assumptions, and some ask two things at once. A long list spends the client's goodwill and still leaves open the ambiguity that changes your estimate.

## 📥 Input

RFP excerpt and draft questions (fictional).

```text
RFP EXCERPT
[CLIENT] is a [INDUSTRY] company operating in 3 regions.
2.1 The assessment covers all business units.
2.2 Scope summary: AI-readiness assessment of 5 business units and a 3-year roadmap.
4.3 Interviews are held with up to 12 senior stakeholders.
5.1 Deliverables are due within 8 weeks of contract signature.
6.2 The vendor shall recommend a target operating model.
7.4 All deliverables and workshops are in English.
8.1 Proposals are due on [DATE].
```

```text
DRAFT QUESTIONS
Q1 Does the assessment cover all business units (2.1) or the 5 named in the scope summary (2.2)?
Q2 Does "recommend a target operating model" (6.2) include governance and role design, or only a high-level model?
Q3 Will stakeholders be available for interviews in the first 3 weeks?
Q4 What is the proposal submission date?
Q5 Should deliverables be in English?
Q6 Does the 8-week timeline include client review time, and is a working prototype expected as a deliverable?
Q7 What are your AI goals?
Q8 Can interviews be held remotely?
Q9 Should the roadmap cover the 3 regions separately or as one?
Q10 Can you share existing AI policy documents before kickoff?
```

## 🎯 Goal

A ranked list of at most 5 clarifying questions, each with a one-line reason, plus assumption wording for the rest, and a saved prompt template.

## 🧠 MicroSkill

Using AI to challenge and prioritize a question list by its effect on scope and effort, instead of generating more questions.

## 📋 Prompt to paste

```text
You are reviewing draft clarifying questions for an RFP. Use ONLY the RFP excerpt below as the source. Do not use general knowledge.
Classify each draft question as exactly one of the classes below. Check them in this order and stop at the first one that applies:
1. REMOVE: the RFP already answers it (cite the section number), or the question is too broad to change scope or effort because it names no scope item, deliverable or constraint.
2. ASSUMPTION: the answer would not change scope, deliverables or the effort estimate, and the proposal can state a reasonable default. Write it as an assumption for the proposal.
3. MUST ASK: the RFP is silent or contradicts itself, and the answer changes scope, approach, risk or effort.
If a question asks more than one thing, split it, label the parts (for example Qxa and Qxb) and classify each part.
For every MUST ASK add one line: "Why the answer matters" (scope, approach, risk or effort).
In the column "RFP section cited": for a REMOVE that is already answered, give the section that answers it; for a MUST ASK, give every section involved, and if the RFP contradicts itself give all conflicting sections; in all other cases write "None".
Do not add questions that are not in my list. If the excerpt does not contain what you need, write "Not provided".
Output a table: Question | Class | RFP section cited | Why / assumption wording.
RFP EXCERPT: [paste]
DRAFT QUESTIONS: [paste]
```

## 📝 Steps

1. Open DIAL, start a new chat and select a model.
2. Paste the prompt, then the excerpt and the 10 questions in place of the two `[paste]` markers. Send.
3. Check against the expected result: **5 MUST ASK** (Q1, Q2, Q9 and Q6 split into two), **3 ASSUMPTION** (Q3, Q8, Q10), **3 REMOVE** (Q4 citing 8.1, Q5 citing 7.4, Q7 as too broad). In the "RFP section cited" column Q1 must cite both 2.1 and 2.2. Note every mismatch.
4. Send: *"Rewrite each MUST ASK as one question that can be answered with a name, a number or yes/no. Do not combine two questions."* Check that no rewritten question contains "and" joining two asks.
5. Send: *"Which uncertainty in the excerpt is not covered by my list? Answer in one of two ways only: quote the section text, or write only 'None found'. Never do both."* Use Ctrl+F to confirm every quote exists in the excerpt; discard any that does not.
6. In DIAL choose **Create > Prompt**, name it "RFP question triage", and replace the two pasted blocks with `{{RFP_EXCERPT}}` and `{{DRAFT_QUESTIONS}}`. Save.

## 💡 Tips

- The edge case is **Q6**: AI often keeps it as one question. A compound question gets a muddled answer. Q3 and Q7 are the borderline cases: if AI classifies them differently, check which rule it applied before you accept the table.
- For a real RFP, mask `[CLIENT]`, dates and any commercial terms first, and use an environment approved for client material.
- Keep only questions that change your estimate; every extra question shows the competition how you are thinking.

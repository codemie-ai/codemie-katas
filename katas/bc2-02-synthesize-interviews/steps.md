# 🧭 BC2-02 · Synthesize interviews without erasing disagreement with M365 Copilot

📊 **Level:** Intermediate  
⏱️ **Time:** ~15 min  
🛠️ **Tools:** Microsoft 365 Copilot Chat, signed in with your EPAM account (fictional data only in this kata)  
👥 **Context:** Discovery and workshop synthesis for consultants and senior consultants  
🔗 **Builds on:** Kata 1 (compare models), Kata 6 (reusable prompts), Kata 16 (document mind map)

## ⚡ Challenge

You have notes from three stakeholder interviews and a playback in two days. A summary tool will give you one smooth story, even where stakeholders disagree or one person hedged. A false consensus in the playback is the first thing a client will notice.

## 📥 Input

Three sets of fictional interview notes.

```text
INTERVIEW A [OPERATIONS LEAD]
A1 Data quality is our biggest blocker; reports from the two plants never match.
A2 AI governance should sit in one central team.
A3 Quarterly reports take two weeks to assemble.
A4 Nobody owns the use-case backlog today.

INTERVIEW B [IT LEAD]
B1 Plant data is inconsistent, so pilots would fail today.
B2 Governance should be central, but only if business units keep a veto on use cases.
B3 Nobody owns the use-case backlog; requests arrive by email.
B4 No AI budget has been approved yet.

INTERVIEW C [BUSINESS LEAD]
C1 Business units should own governance; a central team will slow us down.
C2 Our data is good enough for a pilot.
C3 The use-case backlog has no owner.
C4 I worry about lock-in with one vendor.
```

## 🎯 Goal

An evidence matrix with supported themes, contradictions, isolated observations and unknowns, every finding tied to a note ID, plus a saved prompt.

## 🧠 MicroSkill

Resisting false consensus: keeping repeated evidence, disagreement and silence apart in an AI synthesis.

## 📋 Prompt to paste

```text
You are synthesizing stakeholder interview notes. Use ONLY the notes below. Every note has an ID (A1, B2, ...). Cite note IDs for every finding.
Classify findings as:
- SUPPORTED THEME: at least 2 different interviews say the same thing.
- CONTRADICTION: interviews give different answers to the same question. List each position with its note IDs. Do not merge or resolve.
- ISOLATED OBSERVATION: only one interview.
- UNKNOWN: something the next step needs that no note answers. Cite no note ID. Do not guess an answer.
A conditional statement is a different position from an unconditional one. Do not count it as agreement.
Do not add owners, dates, causes or recommendations.
NEXT STEP: a playback of the findings to the client in two days.
Output one table per class. Then name the most important unknown: the one the playback depends on most, with one sentence why. Then write 3 follow-up questions: one per contradiction and one for that unknown. A question asks for information and is not an answer, so the question about the unknown is required, needs no note ID and may go beyond what the notes cover.
NOTES: [paste]
```

## 📝 Steps

1. Open Microsoft 365 Copilot Chat and start a new chat.
2. Paste the prompt, then the three note sets in place of `[paste]`. Send.
3. Check against the expected result:
   - **2 SUPPORTED THEMES:** data quality (A1 and B1); no backlog owner (A4, B3 and C3).
   - **2 CONTRADICTIONS:** governance location with three positions (A2, B2, C1); data readiness (A1 and B1 against C2).
   - **3 ISOLATED OBSERVATIONS:** A3, B4, C4.
   - **B2 must stay a separate position** and must not be merged into A2.
   - **UNKNOWN:** any number is fine, but none may cite a note ID or state an answer. AI must name one unknown as the most important, give a one-sentence reason, and write 3 follow-up questions: one for each of the 2 contradictions and one for that unknown.
4. Pick three cited note IDs at random. Use Ctrl+F in your notes to confirm the finding says what the note says. Strike any finding whose ID does not support it.
5. Send: *"List every sentence in your output that is not directly traceable to a note ID, then remove it. Keep the UNKNOWN table, the choice of the most important unknown and the follow-up questions."* Check that causes you did not supply (for example "because plants use different systems") are gone.
6. Save the working prompt in your prompt library (for example as a DIAL prompt via **Create > Prompt**, as in Kata 6) so you can reuse it on your next real interview set in an approved environment.

## 💡 Tips

- The edge case is **B2**: AI often reads "central, but only if…" as agreement with A2.
- Unknowns and the question about the unknown carry no note ID. If AI cites one for an unknown, it has made the answer up.
- Real interview notes need role labels instead of names, and an approved environment.

# CPS Template

Every spec uses this structure, and the saved file holds sections 1 to 8 only. Section 3, "How Your Intake Will Run", is the heart of it: it shows phase by phase how the intake will run. The BHAI team works out how to build it on its side, so nothing internal goes in the file.

Fill rules:
- Plain clinical words throughout. "Phase" is fine; never "persona", "item" or software terms. Use the standard phase names from `conversation-plans.md`.
- Write section 3 like a description of the visit, not a form.
- Their own words for their goal, their "never miss" items, their requests and any line Hami must say, in quotes where it matters.
- **Marks, one rule each, and never more than one on a line,** placed at the end of the line:
  - No mark: their answer, or a fixed line that's the same in every spec.
  - "(suggested)": something you proposed, a whole phase included, that they haven't agreed yet.
  - "(suggested, agreed)": something you proposed that they then agreed to. Final approval turns any remaining "(suggested)" into this.
  - "(standard)": a default they were never asked about at any question, such as voice and tone, or what the booking provides. A line they were asked about is never "(standard)", even if they kept the default.
  - In a revision only: "(changed)" for a line they asked to change, and "(changed: to match the current version)" for a line the current rules changed. A line changed for both reasons gets "(changed)", with both reasons in the change list.
- Never write anything Hami can't do yet as if it will happen: it goes under "To confirm with BHAI".
- Fixed lines word for word.
- Leave out lines that don't apply, except Who It's Not For and Still Open, which say "None." when empty.
- One file per conversation. With several conversations from one chat, each file carries the shared content and a Differences box.

```
# [Organisation]: [Service] Clinical Persona Spec

Version [n], [date]. Status: [Draft for review | Approved by [name, role] on [date] | Approved, clinical sign-off pending][, emergency number to confirm]
Answered by: [name, role]. Starting point: [new | their form: [name] | existing intake: [name] | revision of version [n]]
Made with: Clinical Persona Spec HKN skill, version [skill version]

[With several conversations: "This spec covers [n] conversations: [names]. They share everything below except what's listed under Differences."]

[Revision only: "Changes from version [n]", in two parts. You asked for: [...]. To match the current version: [...].]

## 1. About This Conversation

- **Specialty or service:** [...]
- **What it's for:** [taking a history | deciding how urgent it is and where they go | filling in a form or questionnaire | checking how they're doing | before a procedure | ...]
- **When and where:** [before a visit at home | at the clinic before being seen | after a visit or discharge | not tied to a visit], by [text | voice | text or voice]
- **Patients:** [groups, with the age range for children]
- **Who answers:** [the patient | a parent or carer for patients under [age] | the patient, with staff helping]
- **Languages:** [each, with the variety where it matters]
- **Phases that depend on sex go by:** [sex recorded at birth | how the patient identifies]
- **Known before the conversation:** [age, sex and reason for visit from the booking, where available (standard)][; from your records system: [what it sends], to confirm with BHAI | ; your records system sends nothing before the chat]

## Differences
[Only with several conversations.]

| | [Conversation 1] | [Conversation 2] |
| --- | --- | --- |
| When and where | | |
| Phases that differ | | |
| In an emergency | | |
| Closing | | |

## 2. Goal

- **In your words:** "[...]"
- **Must never miss:** "[...]"
- **How thorough:** [focused, like your first few minutes | complete, a full history | exactly your form], about [time]
- **History-taking standard:** [name][ (suggested, agreed), if they accepted the standard you proposed]
- **HOPI format:** [name][ (suggested, agreed), if they accepted the standard you proposed]
- **Built from:** [your form | your protocol or guideline: title, version or date | BHAI's standard plan][; named, not checked: [title]]

## 3. How Your Intake Will Run

[One line: how many phases, in this order, and how many are for some patients only.]

**1. [Phase]** ([who it's for])
- **Goal:** [what it's for]. Ends when [...].
- **Always covers:** [asked of every patient in this phase]
- **Aims to cover:** [only for a phase that follows the patient's story: covered as the story allows, not guaranteed]
- **Covers when relevant:** [...; a question that only follows a yes, marked "(only if ...)"]

[One block like this per phase, in order.]

A phase is left out only when an answer clearly rules it out. If the answer is unknown or unclear, the phase is asked.

**Wording to keep exactly:** [form questions and answer options, published questionnaires, any line they want word for word, with the language][. In [their other languages], patients hear Hami's translation of these lines, unless you give your own; published questionnaires use only a validated translation.]

**[If any] Published questionnaires:** asked in their published wording, and answers are recorded as given. In [their other languages], only a validated translation is used, listed for BHAI to confirm. Scoring, and using a score to decide what's asked next, is listed for BHAI to confirm.

**[Triage only] Possible outcomes:**

| Outcome | What leads to it |
| --- | --- |

How patients are sent to each outcome is listed for BHAI to confirm.

## 4. In an Emergency

1. Hami checks every answer against BHAI's standard emergency protocols, all through the conversation. These protocols are never switched off.
2. If an emergency comes up, the intake stops. Nothing more is asked.
3. The patient is told Hami's standard emergency message, with your number, in every language.[ Your own wording replaces it once BHAI has set it up: "[...]", in [languages].]

- **Number:** [number], confirmed by [name] | to confirm. BHAI won't build the intake until it's confirmed.
- **Your requests:** [their own emergency criteria, or handling that depends on where the patient is, in their words]. BHAI's clinical team reviews these, and what's approved becomes part of your intake. | None: the standard protocols apply.

## 5. How It Sounds

- **Opening:** "Hi, I'm Hami, your doctor's clinical AI companion. I'm here to collect your history on behalf of your care team today."
- **Consent:** before the first question, patients are asked for their consent. If they decline, the conversation ends.
- **Voice and tone:** [a female voice; warm, plain and respectful; the formal form of address (standard) | their request]
- **How it asks:** a natural conversation, not a form, one question at a time. Answers given early are recorded and not asked again.
- **What it never does:** diagnose, treat, advise, reassure or predict outcomes for the patient. It collects information only. Notes for you are never shown to the patient.
- **Missing answers:** "none", "don't know" and declining each count as answers and are recorded as given, never as "no".
- **How patients answer:** simple yes or no questions can be tapped; questions about safety are always answered in the patient's own words; severity is asked on a 0 to 10 scale; everything else is answered in their own words. A form or an existing intake keeps its own answer options.
- **Closing:** [what Hami does at the end]
- **Pending sign-off:** "[their words]". Until then, Hami [what it does instead].

## 6. Who It's Not For

- [Who, in their words]: Hami says "[their exact line]". Ending the conversation at that point is listed for BHAI to confirm.[ In [their other languages], patients hear Hami's translation of the line, unless you give your own.]

## 7. What You Receive

- **Summary:** Hami's standard summary, on your Hami dashboard
- **Notes for you only:** [Yes: possible causes to consider, and gaps in the history. Never shown to the patient. | No]
- **At the top:** anything urgent.
- **Your requests:** [a different format, another destination, codes, records sent before the chat, or no summary, in their words]. Listed for BHAI to confirm. | None.

## 8. Still Open

- **To confirm with BHAI:** [everything Hami can't do yet, in their words: emergency requests and wording, ending early for a redirect, summary requests, sending patients to outcomes, more than five answer options, coded answers, registration details, unsupported languages, scoring]
- **For your team:** [questions they skipped]
- **Still to decide:** [anything they were unsure about]
- **Translated from the original:** [only when translating an existing intake: everything added, dropped, moved or changed, including how a phase runs and every emergency sign moved to section 4, and why]
```

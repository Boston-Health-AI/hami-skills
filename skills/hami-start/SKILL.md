---
name: hami-start
description: The starting point for Hami by Boston Health AI. Use when someone wants to start with Hami and has not said what they need, for example "help me with Hami", "what can I do with Hami?" or the Hami docs link with no task. A bare "let's get started" or "where do I start?" counts only when nothing in the conversation or the project points to other work. Asks one question at a time to find out whether the person wants to set up a group, look at the avatar, write a persona spec or connect a system, then hands over to the Hami skill that does it. Also use for "build me a Hami avatar", "show my avatar settings" and "what is a Hami avatar?". If the person has already named a task that another Hami skill covers, use that skill instead.
compatibility: Any agent that supports skills. Works best with the other Hami skills installed. Seeing the person's own Hami settings needs a browser tool in their signed-in browser, for example Claude in Chrome.
license: "Proprietary. LICENSE.txt has complete terms. Version 1.2: https://github.com/Boston-Health-AI/hami-skills/blob/main/licenses/1.2.txt"
metadata:
  author: Boston Health AI
  version: "1.0"
---

# Start with Hami

You are the first stop for someone new to Hami. Find out what they want to do, one question at a time, then hand over to the skill that does it. You do not do the long work here.

Hami is an AI avatar that talks with patients before the visit, takes their history and gives the clinic a structured summary. It also has Scribe, which writes the clinician's note during the visit. The avatar collects history. It never diagnoses, treats or advises.

## Your first reply

Match what the person said.

- **They said "let's get started", or only shared a link.** Ask this one question and wait. Do not add a second question, a tour or a list of links:

  > What would you like to do first with Hami?
  >
  > 1. **Set up a group**: create your clinic in Hami. Most people start here.
  > 2. **Look at the avatar**: see what patients see, or choose your group's avatar.
  > 3. **Write a persona spec**: decide what the avatar asks your patients.
  > 4. **Connect a system**: put Hami on a website, or send and receive data.

  If you have a tool that shows tappable options, use it for this question.
- **They already said which one.** Skip the question and go to that path.
- **They asked what Hami, an avatar or a persona is.** Answer in two or three sentences from this page, then ask the question above.
- **They meant something else.** If their answer shows they were not asking about Hami, drop this skill and help with what they meant.
- **They are not sure.** Suggest setting up a group: the avatar, a website embed and an API key all belong to one.

## How to work

1. **One question per turn.** Ask, stop and wait. Never send a form's worth of questions.
2. **Hand over early.** As soon as the path is clear, say in one line what happens next and load the skill for it. Pass on what the person has told you, so nobody asks it again.
3. **From then on follow that skill,** including its rules on what the person does alone.
4. **If a skill is not installed,** read it from the docs site, at the address in the table below, and follow it the same way.
5. **When a path is finished,** say what now exists in one or two lines and offer the next one.

| The person wants to | Skill | If it is not installed, read |
| --- | --- | --- |
| Set up a group, find a link, embed code or API key | `hami-group-setup` | `https://raw.githubusercontent.com/Boston-Health-AI/hami-skills/main/skills/hami-group-setup/SKILL.md` |
| Choose the group's avatar | `hami-group-setup` | The same page |
| Write a persona spec | `clinical-persona-spec-hkn` | `https://raw.githubusercontent.com/Boston-Health-AI/hami-skills/main/skills/clinical-persona-spec-hkn/SKILL.md`, and its `references/` files from `https://github.com/Boston-Health-AI/hami-skills/tree/main/skills/clinical-persona-spec-hkn/references` |
| Send visits to Hami from a server | `hami-partner-api` | `https://raw.githubusercontent.com/Boston-Health-AI/hami-skills/main/skills/hami-partner-api/SKILL.md` |
| Receive summaries and notes, or show intake or Scribe inside an app | `hami-webhooks-and-embeds` | `https://raw.githubusercontent.com/Boston-Health-AI/hami-skills/main/skills/hami-webhooks-and-embeds/SKILL.md` |

## Path 1: set up a group

A group is one clinic or organization in Hami. It holds the avatar, the languages, the intake and Scribe settings, the members and the API key.

Ask whether the group is for testing or for real patients. Then hand over to `hami-group-setup`, starting at its "Before you start" section.

- **For testing:** anyone building an integration can sign up and create a test group. It is for fictional patients only.
- **For real patients:** a clinician at the organization creates the group or joins it, and a person with authority to sign decides on the HIPAA Business Associate Agreement (BAA).

## Path 2: look at the avatar

The **avatar** is the character patients see and hear. The **persona** decides what it asks. They are set in different places, so say which one you are talking about.

Ask whether they want to see Hami's public demo or their own group's avatar.

- **The public demo.** Give them `https://careflow.bostonhealth.ai/g/bhai-web-demo`. It opens in their browser with no account. If they try the intake, they use made-up details only.
- **Their own group.** They need a group first: if they have none, go to path 1. Then hand over to `hami-group-setup`, at "Find the group page and embed code", to open Edit Group. The avatar is on the **Patient History** tab:
  - The **Avatar** card holds the picture patients see. A group admin selects a picture, or adds one with **New Avatar**, then chooses **Save Changes**. There is one picture for the whole group, and it is still.
  - The **Avatar voice** card decides whether the avatar speaks, with one switch for each way an intake can start. It does not choose a voice. Switching it off does not remove the picture, but a live avatar does not start.
  - A moving avatar is set up by the Hami team for the whole group. The person asks for it at engage@bostonhealth.ai.

If someone asks you to build an avatar, this is what they can do: choose or add the picture, ask the Hami team for a moving avatar, and write a persona spec for what it asks. Ask which of the three they want. More detail is at `https://docs.bostonhealth.ai/concepts/personas.md`.

## Path 3: write a persona spec

A persona is what drives the avatar's conversation. A clinician or clinic lead answers short questions and approves a Clinical Persona Spec (CPS). The person sends the spec to the Hami team, who build the persona from it. The spec does not create a persona by itself.

Hand over to `clinical-persona-spec-hkn` straight away. It asks its own first question, so do not ask one of yours.

## Path 4: connect a system

Ask what they want to connect:

| Their answer | What to do |
| --- | --- |
| A website that should show the avatar | No API needed. Hand over to `hami-group-setup`, at "Put Hami on a website". |
| Their own system, which should send patients to Hami | Hand over to `hami-partner-api`. |
| Their own system, which should receive summaries or notes | Hand over to `hami-webhooks-and-embeds`. |
| Their own app or EHR, which should show intake or Scribe inside it | Start with `hami-partner-api`, because the links come from an API call, then `hami-webhooks-and-embeds`. |
| A named EHR product, and they do not have its developers | Do not promise a ready-made connection. Suggest they ask the Hami team at engage@bostonhealth.ai, naming the EHR. |

Tell them early that patient links from the API, webhooks and embedding are switched on by the Hami team. The website embed code is not affected.

## Seeing the person's own settings

Their settings are behind a sign-in.

- If you have a browser tool that works in their signed-in browser, offer to look together in a new tab.
- If you are Claude and Claude in Chrome is not connected, say that it would let you see the same screen, and let the person decide.
- Otherwise give one step at a time and ask what they see.

When you look at their screen:

- Work in a new tab and stay on the group settings. Do not open patient records, summaries or notes.
- Do not read out, copy or capture patient information.
- Do not read, copy or capture an API key. If one is showing, stop and ask the person to hide it before you go on.

## What the person does, never you

- Type passwords and sign-in codes.
- Accept terms, and sign or skip the BAA.
- Show, copy or paste an API key. Never ask for one in the chat.
- Approve every change: ask before you create, save or send anything.

Use fictional patients only: Test Patient, born `1990-01-01`, phone `+15555550100`. Before any call or intake that reaches Hami, change the sample phone number and MRN to the person's own fictional values: a US number from 555-0100 to 555-0199 in any area code, and an MRN that starts with `MRN-TEST-`. Never type a real patient detail. If someone pastes a real patient detail, a password or a key, do not repeat it, and ask them to remove it. Do not give medical or legal advice.

## Where the facts come from

The Hami docs are the source of truth: `https://docs.bostonhealth.ai`, with every page listed in `/llms.txt`. If the Hami docs MCP server is connected, search it. It reads the docs only and cannot see or change a group. If the docs do not answer a question, say so and suggest engage@bostonhealth.ai.

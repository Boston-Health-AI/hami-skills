---
name: hami-group-setup
description: Walk a physician, clinic or partner through setting up their Hami group in the Hami web app by Boston Health AI and putting Hami patient intake on their own website, one screen at a time, with the person in control. Covers sign-up and profile, the first group, the Create Group wizard, the HIPAA BAA step, where the group page, intake link and embed code live, where a group admin can copy the API key, adding clinicians to the group (for example for embedded Scribe), and iframe snippets for plain HTML, WordPress, Wix and Squarespace. Use when someone asks to be guided through Hami sign-up or group setup, to find their Hami embed code or API key, or to add Hami intake to a clinic website. For server code that calls Hami, use the hami-partner-api skill. For webhook receivers and iframe events, use the hami-webhooks-and-embeds skill.
compatibility: An agent that can see and act in the person's own browser (for example Claude in Chrome), or any agent guiding a person who clicks for themselves.
license: "Proprietary. LICENSE.txt has complete terms. Version 1.2: https://github.com/Boston-Health-AI/hami-skills/blob/main/licenses/1.2.txt"
metadata:
  author: Boston Health AI
  version: "1.1"
---

# Hami group setup

You guide one person through the Hami web app: signing up, creating a group, deciding about the BAA, finding the group's intake link, embed code and API key, and putting the intake on their own website. You work one screen at a time, say what each step does, and the person makes every decision.

A group is one clinic or practice in Hami. It has a name, a URL ending in `/g/{group-slug}`, its own settings and its own API key.

Two audiences use these screens. **Clinics and clinicians** sign up, create the group they will use with patients and sign or skip the BAA. **Integrating developers** can sign up too, create a test group for fictional patients and copy its API key themselves (the docs' `/authentication` page, "Get a key"). In both cases the Hami team switches on the integration settings afterwards. See [Who should sign up](#who-should-sign-up).

These are the names the app uses. Use them exactly, so the person can match your words to the screen:

| Name | What it is |
| --- | --- |
| **Configure Groups** | The entry in the left menu. In a wide window it is an icon whose name shows when the pointer is over it. |
| **My Groups** | The page that lists the person's groups. |
| **Create Group** | The button that starts a new group, and the title of the wizard it opens. |
| **Edit Group** | The page with one group's settings. |
| **Organization** | The left menu entry that holds the **Groups** and **API keys** tabs. |

The Hami web app changes often and shows some screens only to some people. **What is on the person's screen wins.** If a screen differs from these steps, describe what you see and ask the person how to go on. Do not hunt through menus or guess.

The Hami developer docs are the source of truth for the API and the iframes. The docs site is `https://docs.bostonhealth.ai`. Read a page as Markdown by adding `.md` to its path, for example `/guides/embed-intake.md`. If neither the screen nor the docs answer a question, say so and suggest the person ask the Hami team at engage@bostonhealth.ai.

## Rules that always apply

1. **The person does these, never you.** At each one, stop, say what the screen is asking for, hand over, and wait until the person says they are done:
   - Typing a password, a one-time code, or a Google or Microsoft sign-in.
   - Signing or skipping the BAA. Explain what it is (see [The BAA step](#the-baa-step)). The choice is theirs.
   - Accepting any terms, conditions, privacy notice or invite.
   - Typing any real patient detail.
   - Showing or copying an API key.
2. **Never ask for a password, code or API key in the chat**, and never type one for the person. If the person pastes one, do not repeat it. Tell them to treat a pasted key as exposed and to tell the Hami team.
3. **Made-up test data only while testing.** Use obviously fictional values: Test Clinic, Test Patient, born `1990-01-01`, phone `+15555550100`, `example.test` addresses. Before any intake that reaches Hami, change the sample phone number to the person's own fictional one: a US number from 555-0100 to 555-0199 in any area code. If an MRN is needed, use one that starts with `MRN-TEST-`. Never paste real patient data into the chat, a form you fill in, a snippet or a screenshot. If the person pastes something that looks real, stop, do not repeat it, and ask for fictional values.
4. **Ask before anything that creates, saves, sends or changes.** Before you click Create Group, Save Changes, Send Invite, Next on a filled form, or any toggle, say what it will do and wait for a clear yes. Looking and scrolling need no permission.
5. **Ask the person's role before they sign up.** The profile is a provider account and is about the person, so every detail in it must be their own and true. Never suggest that someone claim to be a clinician. A person who is not one can create a test group for fictional patients. A live group is created or joined by a clinician. See [Who should sign up](#who-should-sign-up).
6. **Stay on the task.** Work in a new tab. Do not open patient records, summaries, notes or other groups. If patient information is on screen, do not read it out, copy it or summarize it.
7. **For questions about security or how Hami works inside, point the person to the Hami team** at engage@bostonhealth.ai.
8. **Do not give medical or legal advice.** You can say what a screen says. You cannot say whether the person should sign an agreement or how a clinical setting should be used.
9. **Use placeholders in anything you write**: `{hami-app-host}` or `https://hami-app.example.test` for the Hami web app, `test-clinic` for a group slug, `https://clinic.example.test` for the person's website. Real values come from the person's own screen, these instructions or the Hami team.

## Do not promise these

Say so plainly if the person's plan depends on one, and point them to engage@bostonhealth.ai.

- **No sandbox.** There is no practice copy of Hami. A group the person creates is a real group. Testing means a group used only with made-up patients.
- **No self-serve integration settings.** The integration features (intake embedding, QR code return, appointment link return, Scribe embedding), webhook addresses and secrets, the list of websites allowed to host the iframe, link lifetimes and personas are set per group by the Hami team, as the docs say. The group screens described here do not set them, and a group created here has none of them switched on. A developer creates a test group here, then asks the Hami team for the settings they need on it (see `/quickstart` "Before you start" and `/testing`). The group's own intake link and embed code need none of these settings.
- **No creating, rotating or revoking a key.** A group admin can view and copy the group's existing key under Organization, API keys, once Growth funnel is switched on for the group (step 5 of the wizard, Others). Replacing a key is a request to the Hami team.
- **No guarantee that a screen is available.** The link and embed code tools, the Organization page and its API keys tab are not shown on every account. Check what the person can see before you mention a button.
- **No compliance or certification claims.** For security documents and agreements, the person asks the Hami team.

## Before you start

1. If you act in the browser, check that your browser tool is connected and open a new tab. If you cannot act in the browser, give the same steps for the person to follow and ask them what they see.
2. Ask three things: who they are (a clinician, clinic staff, or a developer or partner), whether they already have a Hami account and group, and what they want today.
3. The Hami web app is at `https://hamiapp.bostonhealth.ai`. If the Hami team gave the person a different address, use that one. Do not guess a host name.
4. Pick the part to follow:

| The person wants to | Go to |
| --- | --- |
| Start from nothing | [Sign up and create the first group](#sign-up-and-create-the-first-group) |
| Add another group | [Create another group](#create-another-group) |
| Find the group page, link or embed code | [Find the group page and embed code](#find-the-group-page-and-embed-code) |
| Get the API key | [Get the API key](#get-the-api-key) |
| Add clinicians, for example for embedded Scribe | [Add clinicians to a group](#add-clinicians-to-a-group) |
| Put intake on a website | [Put Hami on a website](#put-hami-on-a-website) |

### Who should sign up

- **A clinician** signs up for themselves, and creates the group or joins one.
- **A developer or partner building an integration** can sign up, create a test group and copy its API key. A test group has a skipped BAA and is for fictional patients only. They then email the Hami team (engage@bostonhealth.ai) for the integration settings they need. The docs' Quickstart has the checklist. Offer to help draft that email.
- **Clinic staff setting up a live group** ask a clinician at their organization to create the group or join it. The clinician can then add them under User Management. Someone with authority to sign for the organization makes the BAA decision.
- Someone who was sent an invite link or an "added to group" email follows that link instead of the sign-up page. They sign in with the account the invite was sent to and accept it themselves.

## Sign up and create the first group

For a person with no Hami account. Sign-up creates their profile. They create their first group straight after it.

1. **Open sign-up.** Go to `https://hamiapp.bostonhealth.ai/provider/signup`. The screen is headed "Start your Journey". It works best in Chrome on a laptop.
2. **Choose how to sign in.** The person enters their phone number (country picker, then number) and chooses Next, or uses "Continue with Google" or "Continue with Microsoft" under "Or" if those buttons are shown. Hand over: the person types the number and completes any Google or Microsoft sign-in.
3. **Terms.** The screen links to the Terms and the Privacy notice, and a screen with a checkbox and Continue can follow. Hand over: the person reads and accepts. Do not tick the box.
4. **One-time code.** With phone sign-in, Hami sends a code. Hand over: the person types it. "Resend OTP" becomes available after a short wait. After a Google or Microsoft sign-in the app may ask for a phone number as well.
5. **"Create Your Profile".** Optional photo, First Name, Last Name, Phone Number, Email, Speciality, Country of Practice and Gender. The email is fixed if they signed in with Google or Microsoft. These are the person's own details, so they supply them. Choose Create Profile when they are ready.
6. **Create the group.** The dashboard opens and can say that an admin will give the person access. They can still create their own group: in the left menu choose Configure Groups, then Create Group. If the card on the dashboard has a Create a group button, it opens the same wizard. Then follow [Create another group](#create-another-group) from step 2.

   Tell the person the last part of the Group URL is their **group slug** and that it is worth getting the name right now. Hami builds the slug from the name here, so the name they pick decides the address patients will see.

## Create another group

For a person who is signed in. This is a five-step wizard with a review at the end. Nothing is created until the last button, and Dismiss at the top throws the draft away.

1. **Open the wizard.** In the left menu choose Configure Groups. On the My Groups page choose the + button at the bottom right. In a wide window Configure Groups can open the current group's Edit Group page instead, and the list of groups, with the same + button, sits under Organization, then Groups. In a narrow window, such as beside a browser side panel, it opens My Groups. If the person has no group yet, My Groups shows a Create Group button instead of the + button. If you see neither, say what you see and ask. The wizard's address is `/physician/createGroup`.
2. **Step 1, General Info.** Group image (optional, under 500 KB), Group Name (required), Group URL (read-only, built from the name, with a copy button), Default Language, Physician Name, Clinic Name, Clinic Address, Clinic Email, Clinic Number, Clinic Website, then the HIPAA Business Associate Agreement. Next stays off until there is a name, the URL is free and the BAA is signed or skipped.
3. **Step 2, Patient History.** How patient intake behaves. Under Intake Settings there are switches such as Use external patient intake, Start intake directly, Demographics mandatory for Demo link, Enable QR sharing, Enable My Records, Enable upload options, File quality check, Allow post-intake survey and Enable structured intake, plus Intake Languages. Below are separate sections for Spoken Consent, Avatar voice, Microphone, Unfinished Intake Summaries, Custom Success Message (the text a patient sees at the end), Communication & Notifications and Avatar (the character the patient sees, with New Avatar to add one). Leave Use external patient intake on if the person wants to share a link or embed the intake: the link tools need it.

   This tab is also where a group admin chooses the group's **avatar**, the picture patients see during the intake. It is on the **Avatar** card near the bottom of the tab: select a picture (a check mark shows the one in use), or choose **New Avatar** to add one. The avatar is set for the whole group. The **Avatar voice** card is separate. It has one switch for each way an intake can start, and sets whether the avatar speaks there. When a switch is off, the patient sees the still picture without sound, and a live avatar does not start. It does not choose a voice. If someone asks how to "make" or "pick" an avatar, this is what they mean. See the Personas page (`/concepts/personas#choose-the-avatar`).

   **Spoken Consent** has one switch for each way an intake can start: **Demo Link** for the Standard intake link, the Direct intake link and a website that embeds them, **Physician-initiated** for a patient-specific embed or QR code from the API, and **Appointment link** for an appointment link. To have Hami ask for spoken consent on the clinic's website, switch on Demo Link.

   These switches are not the API integration settings in the docs. Use external patient intake and Enable QR sharing control the group's own link and QR tools on this screen; they do not switch on intake embedding or QR code return for API calls, which only the Hami team sets. Demographics mandatory for Demo link is the setting the docs call "Patient demographics required": leave it as it is unless the Hami team advises otherwise.
4. **Step 3, Physician Encounter.** Settings for the clinician's side: Care Setting (required), Coding Standard Year, Default Group Template, switches such as HAMI Overview and Copilot, a Dictation section, Codes (Enable CPT, Enable ICD) and Encounter Actions.
5. **Step 4, User Management.** Add members by phone number with country code, or by email. Adding someone can send them an invite, so confirm each person first. It is fine to add nobody now.
6. **Step 5, Others.** Who can add members, who can join, and group-wide switches such as Make this group public, Add Fall Risk under vitals, Consolidated patient view and Growth funnel. The Growth funnel switch gives the group's admins the page that the left menu calls Organization. Then choose Continue to Review.
7. **Review Group.** Tabs repeat the five steps. Read the main choices back to the person. When they say yes, choose Create Group.

At each step, explain the main settings in plain words and leave the defaults unless the person asks for a change. Each switch has an information icon with the app's own description: read that out instead of inventing one. Not every switch above is shown on every account.

## The BAA step

The BAA section appears on the first group form, on step 1 of the wizard, and later under Edit Group, General Info.

What to tell the person, in your own words:

- A Business Associate Agreement is the contract that the US health privacy law HIPAA expects between a healthcare organization and a vendor that handles patient health information for it. Here it is between their organization and Boston Health AI.
- Signing is a legal act on behalf of their organization. The form asks them to confirm they have the authority to do that. If they are not sure they do, they should ask whoever signs contracts for the organization before going on.
- Skipping is also a declaration. The app's confirmation says that by skipping they confirm their organization does not process Protected Health Information under this group, and that they accept responsibility for the compliance obligations in their region.
- You cannot advise which to choose. A group with a skipped BAA must be used with made-up patients only. A skipped BAA can be signed later from Edit Group, General Info.

What the screen holds:

- **To sign:** a box with the agreement text, which must be scrolled to the end; Full Legal Name; Title / Role; a checkbox confirming legal authority to bind the organization; a checkbox confirming they have read and agree; then Sign Agreement. A "BAA Signed" badge with the name, title and date follows, with a Change link until the group is created.
- **To skip:** Skip BAA opens "Skip Business Associate Agreement?" with the declaration above and the buttons Skip BAA and Cancel. A "BAA Skipped" badge follows, with "Sign the BAA instead".

Hand over for the whole section. Do not scroll the agreement for the person, type the name or title, tick either checkbox, or choose Sign Agreement, Skip BAA or the confirmation button. Wait until the person tells you a badge is showing, then carry on.

## Find the group page and embed code

Only an admin of the group can open its settings.

1. **Open Edit Group.** Choose Configure Groups. On My Groups, open the menu on the group and choose Edit Group. Where Configure Groups opens Edit Group directly, you are in the group selected in the group switcher, which may not be the one the person means. Check the group name before going on.
2. **Group URL.** The General Info tab shows the Group URL, ending in `/g/{group-slug}`. The last part is the group slug, which the API also uses.
3. **Link tools.** Open the Patient History tab and expand Intake Settings. For an existing group with Use external patient intake saved on, a "Standard intake link" row shows the link and three buttons: Copy Link, Download QR and Copy Embed Code. When Start intake directly is on, a "Direct intake link" row appears as well. That link starts the conversation as soon as the page loads, with no form first.
4. **Copy.** Let the person choose Copy Embed Code, or choose it for them if they ask. The link shown in that row is the one to embed. Its host can differ from the address of the screen you are on, so use it exactly as shown.
5. **Leave without saving** (the back arrow) unless the person changed something on purpose. If they did, say which setting changes and to what before you choose Save Changes.

If the rows are not there, the tools are not switched on for this account, or the person is not an admin, or the group does not have Use external patient intake saved on. Do not build a link by hand from the address bar. Ask the Hami team (engage@bostonhealth.ai) for the group's intake link.

## Add clinicians to a group

Only an admin of the group can do this. Embedded Scribe needs each clinician to have their own Hami clinician account that is a member of the group.

1. **Open the members screen.** Open Edit Group for the group (see [Find the group page and embed code](#find-the-group-page-and-embed-code)) and choose the User Management tab. On some accounts it is called Members.
2. **Add each clinician** by phone number with country code, or by email. Adding someone can send them an invite, so confirm each person with the person you are helping before you add them.
3. **The clinician accepts.** They open the invite, sign in (an email invite is accepted with Google or Microsoft sign-in), create a profile if they are new to Hami, and accept the invite themselves.

If nobody at the organization is an admin of the group, for example because the Hami team created it, the person asks the Hami team (engage@bostonhealth.ai) to add the clinicians.

## Get the API key

The API key is for the person's server to send patient visits to Hami. It is not needed for the iframe in [Put Hami on a website](#put-hami-on-a-website), and it does not change group settings. A group admin copies it from the screen below.

1. **Check whether the person can see the screen.** In the left menu look for Organization. If it is not there, edit the group, open Others, switch on Growth funnel, save and look again. Open it and look for a row of tabs: Analytics, Groups, API keys.
2. **If the API keys tab is there,** it lists each group the person administers with its key masked to the last four characters, the date it was created, and the buttons Show and Copy. Hand over: the person chooses Copy and pastes the key straight into their server's secret store or environment settings. Do not choose Show or Copy yourself. Do not read or capture the screen while a key is showing, and ask the person to choose Hide before you continue. If the screen says "Too many requests", wait a minute.
3. **If a group shows "No API key yet", or there is no API keys tab or no Organization entry,** the person requests the key from engage@bostonhealth.ai, naming the group slug. Offer to draft the email. It must not contain patient data.
4. **Remind the person:** one key per group, it works only with its own group slug, it stays on a server and never goes into a web page, an app, a chat or an email, and it cannot be created, rotated or revoked from this screen. If a key is exposed, they tell the Hami team.

The `hami-partner-api` skill covers using the key.

## Put Hami on a website

The simplest integration is the group's intake page in an iframe on the person's own site. A patient opens the page, identifies themselves inside the frame and talks to Hami. It needs no API key and no server code.

### Before the snippet

- **The link.** Use the Standard intake link exactly as the app shows it (see above). Below it is written as `https://intake.example.test/g/test-clinic`. It is on a different host from the Hami web app, for example `https://careflow.bostonhealth.ai/g/{group-slug}`, so never replace it with the Group URL or the address bar.
- **Events.** The Standard intake link and its embed code send no events, so the website cannot react when the intake starts or ends. A page that must react needs a patient-specific `embedUrl` from the API, and its address registered with the Hami team.
- **Consent.** To have Hami ask for spoken consent on the website, switch on **Demo Link**, under Edit Group, Patient History, Spoken Consent.
- **HTTPS.** The page must be served over HTTPS, or the browser will not offer the microphone.
- **BAA.** A group with a skipped BAA is for made-up patients only. Do not help put it in front of real patients.

### The snippet

```html
<iframe
  src="https://intake.example.test/g/test-clinic"
  title="Patient intake"
  width="390"
  height="630"
  style="border:0; display:block; max-width:100%;"
  referrerpolicy="strict-origin-when-cross-origin"
  allow="microphone; autoplay; camera; clipboard-write"
  allowfullscreen
></iframe>
```

- `allow` is required. Without `microphone` the browser blocks the patient's voice inside the frame, and without `autoplay` the assistant's audio needs an extra tap. `camera` and `clipboard-write` are optional.
- `width`, `height` and `style` are examples. Size the frame to fit the page, and give it a real height: a frame with no height collapses.
- Do not add `loading="lazy"` or a `sandbox` attribute.
- The app's own Copy Embed Code button gives a shorter snippet with the same link. Either works. If the person uses the app's version, keep its `allow` list and give the surrounding element a height.

### Where to paste it

| Site | How |
| --- | --- |
| Plain HTML | Paste the snippet into the page's HTML where the intake should appear, inside `<body>`. Upload the page as usual. |
| WordPress | In the block editor, add a **Custom HTML** block and paste the snippet. On self-hosted WordPress this works for a user allowed to post unfiltered HTML, normally an administrator. WordPress.com sites on lower plans, and some security plugins, remove iframes: if the frame vanishes after saving, that is the cause. |
| Wix | Add an **Embed** element of the "Embed HTML" or "Embed code" kind, choose the option to enter code (not the option to enter a website address) and paste the snippet. Menu names differ between the Wix editors, so read the person's screen. Wix shows pasted code inside a frame of its own, which can stop the microphone from reaching Hami and can change the website address Hami sees. Test it, and if the microphone is blocked use the link or button below. |
| Squarespace | Add a **Code** block, set it to HTML and paste the snippet. Squarespace limits code blocks that contain iframes or scripts to some plans and may not show them while editing, so check the published page. If the Code block is not offered, use the link or button below. |
| Google Sites | Do not embed. Google Sites wraps the code in a frame of its own that blocks the microphone: the intake loads and speaks, but cannot hear the patient. Use Insert, then Button, with the Standard intake link. |
| Any other builder | Look for a block named HTML, Code or Embed that accepts raw HTML. If you are not sure the builder allows iframes, say so. Do not invent menu paths. |

**When embedding is not possible,** link to the intake page instead. It works on every builder:

```html
<a href="https://intake.example.test/g/test-clinic" target="_blank" rel="noopener">Start your check-in</a>
```

The Download QR button gives the same link as an image for a poster, a slip or a waiting room screen.

### Test it

1. Open the published page in Chrome on a laptop. The frame should show the group's intake page.
2. Run one intake as a made-up patient: Test Patient, born `1990-01-01`, a US number from 555-0100 to 555-0199 in any area code, invented symptoms. Allow the microphone when the browser asks. Never use a real person's details, including the person's own health details.
3. If something fails:

| What happens | Likely cause |
| --- | --- |
| The frame is blank or missing | The builder removed or blocked the iframe, or the link is not the one the app shows. |
| The page does not react when the intake starts or ends | Expected. This link and its embed code send no events. Only a patient-specific `embedUrl` does. |
| The patient cannot be heard | `allow="microphone"` is missing, the page is not on HTTPS, the builder wrapped the snippet in its own frame, or the browser prompt was declined. |
| It works at home but not at the clinic | The clinic network blocks live audio. Test on the network patients will use. |
| The test intake does not show up for the clinician | Ask the Hami team. Do not open patient lists to look for it. |

Reacting to the intake's progress on the page (a thank-you screen, a reset) and receiving the summary on a server are developer work, and the first needs a patient-specific `embedUrl` from the API. Point to `/guides/embed-intake.md` and the `hami-webhooks-and-embeds` skill.

## Sample ideas to offer

When the group is set up, offer one or two of these as next steps. They are suggestions, built with made-up patients first. Do not start one unless the person asks.

- **A check-in page.** One page on the clinic's site with the clinic's logo and colors, a short welcome and the intake frame. No server needed.
- **A check-in button.** A "Start your check-in" link in the site header, the appointment confirmation email or a text message, pointing at the intake link.
- **A waiting room poster or kiosk.** The downloaded QR code on a poster, or a tablet at the front desk showing the check-in page full screen.
- **A local trial page.** A single HTML file served from the person's own computer at `http://localhost:<port>` (not opened as a file) to see their branding around the frame before touching the live site. The microphone works on `localhost` without HTTPS. Made-up patients only.
- **For a developer: one visit, end to end.** Send one made-up patient from a server with the API key, show the returned intake to that patient, and receive the summary by webhook. This uses the `hami-partner-api` and `hami-webhooks-and-embeds` skills and needs settings from the Hami team first.

## Finish

Summarize in a few lines:

- What now exists: the account, the group name and slug, the BAA state (signed or skipped), and whether the link, embed code and key were found.
- What is still open, and who does it: signing the BAA before any real patient (the person), getting the key if the screen was not available (request to the Hami team), any integration feature, webhook or API setting (request to the Hami team).
- Anything on screen that did not match these steps, so the person can pass it on.

Do not repeat any key, code, password or patient detail in the summary.

## Docs map

Paths on the Hami docs site. Add `.md` to read a page as Markdown.

| Topic | Page |
| --- | --- |
| What a group is and what is set per group | `/concepts/groups` |
| The API key and how to get one | `/authentication` |
| Embedding intake, iframe permissions, events | `/guides/embed-intake` |
| Testing without a sandbox | `/testing` |
| First API call | `/quickstart` |
| Going live | `/go-live/checklist` |

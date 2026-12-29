---
name: hami-webhooks-and-embeds
description: Receive results from Hami by Boston Health AI and embed Hami in a partner app. Covers the intake summary and Scribe session completed webhooks (secret check, timeouts, retries, deduplication, matching a delivery to a visit, emergency flags) and the patient intake and clinician Scribe iframes loaded from embedUrl, qrCodeImage and scribeLaunchUrl, with their postMessage events and error codes. Use when writing or reviewing a Hami webhook endpoint, storing an AI intake summary or signed-off note, embedding Hami intake in a portal or kiosk, embedding Hami Scribe in an EHR, or handling INTAKE_* or HAMI_* iframe events. For calling the API itself, use the hami-partner-api skill.
compatibility: A webhook endpoint served over HTTPS in any server language, and a web page that can host an iframe. Webhook URLs, secrets and iframe origins are registered with the Hami team.
license: "Proprietary. LICENSE.txt has complete terms. Version 1.2: https://github.com/Boston-Health-AI/hami-skills/blob/main/licenses/1.2.txt"
metadata:
  author: Boston Health AI
  version: "1.0"
---

# Hami webhooks and embedding

You help a partner developer handle what comes back from Hami: the two webhooks Hami posts to the partner's server, and the intake and Scribe iframes with the events they post to the partner's page. The `hami-partner-api` skill covers the API calls that start a visit and return the links used here.

The Hami developer docs are the source of truth. The docs site is `https://docs.bostonhealth.ai`. For more detail, read the Markdown version of a page by adding `.md` to its path on the docs site, for example `/guides/webhooks.md`, or use the docs MCP server at `/mcp` on the same site if it is connected. Do not guess event names, fields or timeouts. If the docs do not answer a question, say so and suggest asking the Hami team at engage@bostonhealth.ai.

## Rules that always apply

1. **Synthetic patient data only while building and testing.** Fixtures and sample payloads use fictional values: Test Patient, born `1990-01-01`, phone `+15555550100`, `MRN-TEST-0001`, `example.test` addresses, invented symptoms. Never copy a real summary, transcript or note into a fixture, prompt or chat. Before any call or intake that reaches Hami, change the sample phone number and MRN to the developer's own fictional values: a US number from 555-0100 to 555-0199 in any area code, and an MRN that starts with `MRN-TEST-`.
2. **Never paste real patient data, an API key or a webhook secret into a prompt, chat, ticket or commit.** If the developer pastes something that looks real, stop, do not repeat it, and ask them to replace it with fictional values.
3. **Keep secrets server-side in environment variables or a secrets manager.** Never hardcode, print or log them, and do not open `.env` files to read them.
4. **Webhook payloads are patient health information.** Serve endpoints over HTTPS, log identifiers such as `appointmentId` or `encounterId`, never the payload, and store results with the same controls as other clinical data.
5. **Links are credentials.** `embedUrl`, the QR code, `scribeLaunchUrl` and appointment links give access to one patient's intake or one appointment's Scribe session. Never log them or put them in analytics, error trackers or shareable URLs.
6. **Check `event.origin` on every iframe message**, and act only on the event types listed here.
7. **There is no sandbox.** Testing happens on a test group in production, where webhooks and links are real. Point test webhooks at a test receiver, never at a production system.
8. **Use placeholders**: `https://hami-app.example.test` or `{hami-app-host}` for the Hami web app host, `https://portal.example.test` and `https://ehr.example.test` for partner pages, `test-clinic` for a group slug.
9. **Do not interpret clinical content** or give medical advice. Route `emergency_patient: true` to a clinician; do not assess it.

## Do not promise these

- **No way to fetch a summary or note.** Hami pushes them by webhook. There is no read-back endpoint.
- **No retry for the intake summary.** A missed delivery is not sent again. A group member reads it in the Hami web app.
- **No test delivery or replay.** The intake summary is sent only when a patient completes an intake, and the Scribe webhook only when a clinician signs off a note. To test a handler before that, post an example payload to it yourself.
- **No messages from the partner page into the iframe** are part of the contract. Control the flow by loading, removing or reloading the iframe.
- **Ignore event types you do not recognize.** Hami may add new intake event types.
- **No self-serve settings.** Webhook URLs and secrets, allowed origins, embedding features and link lifetimes are set per group by the Hami team.

# Webhooks

## The two webhooks

| | Intake summary | Scribe session completed |
| --- | --- | --- |
| Sent when | A patient's intake summary is generated or regenerated | A clinician signs off the SOAP note and the after-visit summary is generated |
| Authentication | `X-API-KEY` header with the partner's secret for this webhook | `X-API-KEY` header with a second, different secret |
| Extra headers | None | `X-Hami-Event: SCRIBE_SESSION_COMPLETED`, `X-Hami-Idempotency-Key` (the `encounterId`) |
| Response timeout | 15 seconds | 10 seconds per attempt |
| Attempts | 1, never retried | Up to 3: straight away, about 10 seconds after the first fails, about 30 seconds after the second fails |
| Deduplicate on | `appointmentId`, keeping the latest `dateCreated` | `X-Hami-Idempotency-Key` |

Any `2xx` in time is a success. Any other status, or no reply in time, is a failure. Hami does not read the response body.

## Set up

1. One `https://` URL per webhook. Use HTTPS for both.
2. One long random secret per webhook and per group, at least 32 characters. Never reuse one secret for both webhooks, and never use the group API key as a webhook secret.
3. The developer gives the URLs and secrets to the Hami team, who store them in the group settings. A webhook is sent only when both its URL and secret are set, and the Scribe webhook must also be switched on for the group.
4. The test group and the live group get different URLs and secrets.

If a webhook secret leaks: generate a new one, send it to the Hami team, and accept both values on the endpoint until Hami confirms the change.

## Handler rules

- Accept `POST` only. Compare `X-API-KEY` with the configured secret in constant time **before doing anything else**, and return `401` on mismatch. Do not rely on an IP allow-list as the only control.
- **Fail closed.** Refuse to start when a webhook secret is not set or is shorter than 32 characters, and refuse every request when the secret or the header is empty. A comparison of two empty values must never pass. Review any existing handler for this before anything else.
- Store the payload, return `2xx` straight away, and do slow work afterwards.
- Do not reject a delivery because an optional field is missing. A non-`2xx` reply to the intake summary loses it for good.
- Check the body size limit on the endpoint and any proxy. No maximum payload size is published, and a Scribe payload carries the full transcript and note.
- Ignore fields you do not recognize.

## Intake summary payload

| Field | Notes |
| --- | --- |
| `appointmentId` | Hami's appointment ID. Present when an appointment is linked to the intake. |
| `transactionId` | The `transactionId` of an ingestion call **for this patient**, when Hami finds one. A hint only: match on `appointmentId`. |
| `sourcePatientId` | The `fullUrl` of the `Patient` entry in that ingested bundle. A hint only: match on `appointmentId`. |
| `sourceappointmentId` | The `fullUrl` of the `Appointment` entry in that bundle. A hint only: match on `appointmentId`. Note the lowercase `a`. |
| `dateCreated` | ISO 8601, UTC by default. |
| `emergency_patient` | Boolean, always present. |
| `intakeSummary` | Object keyed by section, always present. |

Matching a delivery to a visit:

- Match on `appointmentId`. It is the only reliable key: the last path segment of `appointmentUrl` in the ingestion response.
- Use `transactionId`, `sourcePatientId` and `sourceappointmentId` only as hints. Never file a summary on them alone.
- `appointmentUrl` is returned only when appointment link return is on for the group. If it is off, there is no reliable key: the developer should ask the Hami team to switch it on, and until then send summaries for a patient with more than one open visit to a person to attach.
- The same `appointmentId` arrives again when a summary is regenerated. Keep the delivery with the latest `dateCreated`. Once any delivery for a visit has `emergency_patient: true`, keep it `true`, even if a later one has `false`.
- If the group is set to send `dateCreated` in the patient's local time, read the value as local wall-clock time: take the time zone from the group setting, not from the timestamp, and do not convert it as UTC. Ask the Hami team how the group is set.

`intakeSummary` sections have fixed names: `Patient Information`, `Chief Complaint`, `History of Present Illness`, `Summary`, `Past Medical History`, `Family History`, `Social History`, `Medications` (`Current Medications` array with `Name`, `Brand Name`, `Generic Name`, `Dosage`, `Frequency`, `Formulation`, `Route`, `Duration`), `Review of Systems`, and `Intake Assessment` when present. The content inside sections is AI-written: any section can be missing, values can be `Not asked` or `Unremarkable`, and brand or generic names can be empty strings. Store the object as JSON instead of mapping it to fixed columns.

`emergency_patient: true` means Hami flagged possible emergency symptoms. Ask the Hami team to turn on emergency alerts for your group. `false` does not rule out an emergency. Check it on every delivery and route flagged summaries to a clinician straight away, even if storing the summary fails. Once any delivery for a visit has `emergency_patient: true`, keep it `true`, even if a later one has `false`.

Unfinished intakes produce nothing unless the group has unfinished-intake summaries switched on and set to be sent. Then a summary of what the patient answered arrives. Treat every summary as possibly incomplete when this is on.

Monitor for visits with no summary after a reasonable time. Have a group member read a missed summary in the Hami web app, and contact the Hami team if it is not there.

## Scribe session completed payload

Sent once per encounter (signing off is one-time), plus retries of that delivery. Delivery runs in the background and never blocks the clinician.

| Field | Notes |
| --- | --- |
| `encounterId`, `patientId`, `physicianId`, `groupId` | Hami identifiers. Always present. |
| `sourcePatientId` | The patient's **MRN** from the ingested bundle (not a `fullUrl`, unlike the intake summary). Present only when Scribe was opened from a `scribeLaunchUrl` and the bundle carried an MRN. |
| `sourceappointmentId` | The `fullUrl` of the bundle's `Appointment` entry. Present only when Scribe was opened from a `scribeLaunchUrl` and the bundle had an `Appointment`. |
| `aiSummary` | The intake summary for the encounter, or the clinician-edited version. Can be `null`. Use it to update the stored intake summary. |
| `soapNote`, `generatedNote`, `chiefComplaint`, `vitals`, `physicalExamination`, `assessment`, `treatmentPlan`, `mdm`, `afterVisitSummary` | Follow the group's templates, no fixed schema. Can be `null`. Store as JSON. `mdm` can contain a suggested visit code, `em_code`. The clinician has not approved it: do not bill from it. |
| `transcript` | Time-ordered, one segment per line, speakers not labeled. Can be `null`. |
| `icdCodes`, `cptCodes` | Arrays, empty when there are none. Each item is one coding run with `evaluate` and an `IcdCode` or `CptCode` array. Codes have `icd10Code` and `icd10Description`, or `cptCode` and `cptDescription`, plus `isPrimary` and `isApproved`. Use a code only when `isApproved` is exactly `1` or `true`: `0` is suggested and `-1` is rejected. Go through every coding run, and keep each code once. |
| `hamiOverview` | Only when enabled for the group and one exists: `handover` (Markdown with `[n]` markers), `rationale`, `sources[]` with `number`, `title`, `url`. |

The Scribe webhook does not carry Hami's appointment ID, and the `source` fields are set only for a `scribeLaunchUrl` launch.

## Example receiver (Node.js, Express)

```javascript
import crypto from "node:crypto";
import express from "express";

// Fail closed: refuse to start unless both secrets are set, so a missing
// setting can never let every request through.
const INTAKE_SECRET = process.env.HAMI_INTAKE_WEBHOOK_SECRET ?? "";
const SCRIBE_SECRET = process.env.HAMI_SCRIBE_WEBHOOK_SECRET ?? "";
if (INTAKE_SECRET.length < 32 || SCRIBE_SECRET.length < 32) {
  throw new Error("Set HAMI_INTAKE_WEBHOOK_SECRET and HAMI_SCRIBE_WEBHOOK_SECRET (32+ characters each)");
}

// Constant-time check. Refuses when the secret or the header is missing or empty.
// Hashing both values first gives equal-length buffers for timingSafeEqual.
function isFromHami(received, expected) {
  if (!expected || typeof received !== "string" || received.length === 0) return false;
  const a = crypto.createHash("sha256").update(received).digest();
  const b = crypto.createHash("sha256").update(expected).digest();
  return crypto.timingSafeEqual(a, b);
}

const app = express();
// No maximum payload size is published; size this for a full Scribe transcript.
app.use(express.json({ limit: "10mb" }));

app.post("/webhooks/hami/intake-summary", async (req, res) => {
  if (!isFromHami(req.get("X-API-KEY"), INTAKE_SECRET)) {
    return res.sendStatus(401);
  }
  const { appointmentId, dateCreated, emergency_patient, intakeSummary } = req.body;
  const isEmergency = emergency_patient === true;

  const alert = async () => {
    if (isEmergency) await notifyClinicianOnCall(req.body);
  };

  const store = async () => {
    // No appointment ID: a person attaches it. Never file it under an empty key.
    if (!appointmentId) return sendToPersonToAttach(req.body);

    const existing = await getIntakeSummary(appointmentId);
    // Once a visit is flagged, it stays flagged, whatever a later delivery says.
    const flagged = isEmergency || existing?.emergency_patient === true;

    if (!existing || existing.dateCreated < dateCreated) {
      await saveIntakeSummary(appointmentId, { dateCreated, emergency_patient: flagged, intakeSummary });
    } else if (flagged && existing.emergency_patient !== true) {
      await saveIntakeSummary(appointmentId, { ...existing, emergency_patient: true });
    }
  };

  // Alert and store independently, so a failure of one never stops the other.
  // Hami does not send the summary again, so have your own monitoring pick up a 500.
  const results = await Promise.allSettled([alert(), store()]);
  if (results.some((r) => r.status === "rejected")) return res.sendStatus(500);
  console.log("intake summary handled", { appointmentId }); // identifiers only
  res.sendStatus(200);
});

app.post("/webhooks/hami/scribe", async (req, res) => {
  if (!isFromHami(req.get("X-API-KEY"), SCRIBE_SECRET)) {
    return res.sendStatus(401);
  }
  const key = req.get("X-Hami-Idempotency-Key");
  if (await scribeDeliveryAlreadyStored(key)) return res.sendStatus(200);
  await saveScribeNote(key, req.body);
  console.log("scribe note stored", { encounterId: key }); // identifiers only
  res.sendStatus(200);
});

app.listen(process.env.PORT || 3000);
```

Install with `npm install express`. In Python, use `hmac.compare_digest` on bytes and the same fail-closed checks. The `get*`, `save*`, `send*`, `notify*` and `*AlreadyStored` functions are placeholders for the partner's own code. If they can be slow, put the work on a durable queue and reply first. String comparison of `dateCreated` works only for ISO 8601 values in one time zone.

# Embedding

## Intake iframe

Prerequisites, set by the Hami team for the group: intake embedding switched on (adds `embedUrl` to ingestion responses), and the exact origin of every page that hosts the iframe registered (scheme, host and port, no path; `https://portal.example.test` and `https://www.portal.example.test` are different, and staging needs its own). Hami posts intake events only from an `embedUrl` intake, only to registered origins, and never to `*`.

Two ways to embed:

- **Patient-specific**: the `embedUrl` from an ingestion response, `https://{hami-app-host}/g/{groupSlug}/embed?embed_code=...`. Bound to one patient and appointment, so the patient does not sign in.
- **General group page**: the Standard intake link, exactly as the Hami web app shows it on the group's Patient History tab. Its host can differ from the host in the Group URL. The patient identifies themselves inside the iframe. No API call needed. It sends no events: use the intake summary webhook.

```html
<iframe
  src="{embedUrl}"
  title="Hami patient intake"
  width="390"
  height="630"
  style="border:0; display:block;"
  referrerpolicy="strict-origin-when-cross-origin"
  allow="microphone; autoplay; camera; clipboard-write"
  allowfullscreen
></iframe>
```

- `allow` is required. `microphone` and `autoplay` are needed; `camera` and `clipboard-write` are optional. `geolocation` is not needed. Size is up to the layout.
- Use returned links exactly as given; never build them.
- Set `src` once, as the page opens. No prefetch, no preview, no second tab, no `loading="lazy"`: by default the link is single-use and expires 120 minutes after the ingestion call.
- After the first load the session lives in a partitioned (CHIPS) `HttpOnly` cookie and the intake remembers the link it was opened from. In the same browser, a reload inside the iframe and a host page reload that sets the same `embedUrl` again both resume the intake; the used link is not redeemed a second time. If the browser blocks the iframe's cookies or storage, or the session has ended, the page receives `INTAKE_LINK_INVALID` and needs a new `embedUrl`. A different `embedUrl` in the same browser starts a new intake.
- The general group page needs no API call, so the partner holds no identifier for that visit: route its summaries to a person to attach, or use `embedUrl` when summaries must match visits automatically.
- Keep `referrerpolicy="strict-origin-when-cross-origin"`: in browsers that do not report the embedding page, the intake reads the host origin from the referrer, and `no-referrer` can stop events.
- Reusable links (a group setting) open on any device until expiry: 4 hours by default, up to 7 days, at most 10 re-opens after the first.
- The intake opens in the language from `Patient.communication` in the bundle and skips language selection.
- The host page must be served over HTTPS for microphone access.
- Network: the patient's browser needs HTTPS to the Hami REST API, WSS, WebRTC audio over UDP or TCP, and HTTPS to `flagcdn.com`. Strict proxies can break audio with no visible error, so test from the patients' network.
- Treat the webhook, not any iframe event, as the record of the result.

### QR code

`qrCodeImage` (when QR code return is on) is a 300 x 300 PNG as raw base64. Show it as `<img src="data:image/png;base64,{qrCodeImage}" alt="Scan to start your intake" width="300" height="300">`. It has its own code, so scanning it does not use up `embedUrl`. It lasts 30 minutes by default (1 to 120 minutes per group), so generate it close to when the patient will scan it, for example at check-in.

### Intake events

Every intake message is `{ "type": "...", "source": "amal-intake" }` with no patient data. The `source` value is fixed: check it, with `event.origin`, to recognize intake messages.

| `type` | Meaning |
| --- | --- |
| `INTAKE_STARTED` | Live conversation connected. Once per page load. |
| `INTAKE_COMPLETED` | Normal end, before the summary is saved. Once per encounter. Not sent on early, emergency, out-of-scope or consent-declined ends. |
| `INTAKE_SUMMARY_GENERATED` | The summary for an ended intake was saved, or its generation was accepted to run in the background. It does not say how the intake ended: do not close or reset on it, and keep listening, because `EMERGENCY_PATIENT` can follow. |
| `INTAKE_LINK_INVALID` | Link could not be used. `reason: "rejected"` (used, expired or another group's link: get a new `embedUrl` with a new ingestion call) or `"unavailable"` (could not be checked: try loading again first). |
| `CLOSE_IFRAME` | Flow finished; close or reset the iframe. |
| `CLOSE_IFRAME_PREMATURE` | Patient ended the intake early. |
| `EMERGENCY_PATIENT` | Ended because Hami flagged a possible emergency. |
| `OUT_OF_SCOPE` | Ended because the request was out of scope for this intake. |
| `CONSENT_DECLINED` | Patient declined consent. |

A normal intake sends `INTAKE_STARTED`, `INTAKE_COMPLETED`, `INTAKE_SUMMARY_GENERATED`, `CLOSE_IFRAME`, but do not depend on the exact order of the last ones. Treat any close or hand-off event as the end of the flow. Keep the iframe loaded, and keep listening, until one arrives. A possible emergency sends `INTAKE_SUMMARY_GENERATED`, then `EMERGENCY_PATIENT`. For how long to wait before a reset when none arrives, read "When to close the iframe" in `/guides/embed-intake.md`.

## Scribe iframe

Prerequisites (the first two set by the Hami team): Scribe embedding on (adds `scribeLaunchUrl`), **one** allowed origin for the EHR page (events with identifiers go only there, and are not sent at all while it is empty; plan one group per environment, for example test group with staging), and a Hami clinician account for each clinician that is a member of the group (clinicians sign in with their Hami account, not the EHR login). A group admin invites each clinician in the Hami web app under User Management (Members on some accounts), by phone number or email; the clinician opens the invite, signs in (an email invite is accepted with Google or Microsoft sign-in), creates a profile if new to Hami, and accepts. If nobody at the partner's organization is a group admin, the Hami team adds the clinicians. Optional: a launch link lifetime other than 120 minutes, and the Scribe webhook.

Flow: the partner ingests the visit (with the MRN and a stable `Appointment` `fullUrl`), loads `scribeLaunchUrl` (`https://{hami-app-host}/scribe/launch?launch_code=...`) in an iframe when the clinician opens the appointment, the clinician signs in with their own account (phone, then one-time code or password; recent users in the same browser are recognized), and Hami checks group membership and starts the session. A clinician who is not yet a member can be added and then reload the same link. Once a session has started the link cannot start another. A reload inside the iframe resumes through a partitioned `HttpOnly` cookie, but a reload of the EHR page that loads the same link again gets `TOKEN_EXPIRED`, so keep the iframe out of parts of the page that reload. The link identifies the appointment, not the clinician.

Expiry: after an hour with no interaction during a recording Scribe warns, then saves and ends the recording 5 minutes later. If the clinician's session itself expires, Scribe posts `SESSION_EXPIRED`; the same link cannot resume it, a new link needs a new ingestion call (new transaction, normally a new appointment and encounter), and any part of a recording not yet saved is lost. Say this plainly; tell clinicians to choose Save & Complete before stepping away.

Timing: `embedUrl` and `scribeLaunchUrl` come from one ingestion call, and the launch link expires 120 minutes after it unless the group sets a longer lifetime. No endpoint refreshes it. Intake at check-in plus Scribe in the same visit works. For intake at home days before the visit plus Scribe at the visit, the supported options are a longer launch link lifetime set by the Hami team (the link is a credential while it is valid, so protect it), or a second ingestion call at the visit (a new transaction and normally a new appointment, so the partner links the Scribe note and the intake summary itself; with open-visit reuse on and no `Appointment` in the second bundle it joins the newest open visit, but only one created within the group's reuse window, 12 hours by default). Do not invent another option; the developer agrees the choice with the Hami team.

```html
<iframe
  src="{scribeLaunchUrl}"
  title="Hami Scribe"
  width="100%"
  height="800"
  style="border:0; display:block;"
  referrerpolicy="strict-origin-when-cross-origin"
  allow="microphone; autoplay; clipboard-write"
></iframe>
```

### Scribe events

Scribe messages have `source: "hami-scribe"`, except the bare `HAMI_SCRIBE_EXPIRED` described below.

| `type` | Fields | Meaning |
| --- | --- | --- |
| `HAMI_CONSULTATION_LAUNCHED` | `encounterId`, `patientId`, `groupSlug` | Consultation screen loaded. Once. |
| `HAMI_SCRIBE_READY` | `encounterId`, `patientId`, `groupSlug` | Clinician started Scribe and recording is connected. |
| `HAMI_SCRIBE_COMPLETE` | `encounterId`, `patientId` | Clinician chose Save & Complete. Note not final, save not confirmed. |
| `HAMI_SOAP_LOCKED` | `encounterId`, `patientId` | SOAP note signed off. Expect the Scribe webhook shortly after, if configured. |
| `HAMI_SCRIBE_EXPIRED` | `code`, `message` | `TOKEN_EXPIRED` (link expired, used or missing its code) or `SESSION_EXPIRED`. |
| `HAMI_SCRIBE_ERROR` | `code`, `message` | Launch failed for another reason. |

- When an active session ends, Hami first posts a bare `{ "type": "HAMI_SCRIBE_EXPIRED" }` with no `source` or `code`, then the launch screen posts the full form with `code: "SESSION_EXPIRED"`. Handle both and treat a missing `code` as `SESSION_EXPIRED`. Filter Scribe events on `event.origin` and `type`, not on `source`.
- Expiry and error events carry no identifiers.

| `code` | What to do |
| --- | --- |
| `TOKEN_EXPIRED` | Ingest the appointment again for a new `scribeLaunchUrl`. |
| `SESSION_EXPIRED` | Load a new `scribeLaunchUrl` from a new ingestion call. The same link cannot resume the session. |
| `NOT_AUTHORIZED` | The clinician signed in but is not a group member: add them to the group, then reload the same link. |
| Any other code | The clinician could not sign in, or the launch failed. Show one generic message, such as "Could not open Scribe. Try again, or contact your administrator.", and let the clinician retry. Do not show different messages for different codes. Contact Hami support if it keeps failing. Do not branch on individual codes. |

## One listener for both iframes

```javascript
// The Hami app origin for the environment (the host of embedUrl and scribeLaunchUrl).
const HAMI_ORIGIN = "https://hami-app.example.test";

window.addEventListener("message", (event) => {
  if (event.origin !== HAMI_ORIGIN) return;
  const data = event.data;
  if (!data || typeof data.type !== "string") return;

  if (data.source === "amal-intake") {
    switch (data.type) {
      case "INTAKE_STARTED": showInProgress(); break;
      case "INTAKE_SUMMARY_GENERATED": break; // keep waiting: EMERGENCY_PATIENT can follow
      case "CLOSE_IFRAME": showThankYou(); break;
      case "EMERGENCY_PATIENT": showEmergencyMessage(); alertStaff(); break;
      case "CLOSE_IFRAME_PREMATURE":
      case "OUT_OF_SCOPE":
      case "CONSENT_DECLINED": showIntakeEnded(data.type); break;
      case "INTAKE_LINK_INVALID": requestNewLink(data.reason); break;
      default: break; // ignore anything not in the contract
    }
  } else if (data.type.startsWith("HAMI_")) {
    switch (data.type) {
      case "HAMI_SCRIBE_READY": showRecording(data.encounterId); break;
      case "HAMI_SOAP_LOCKED": markNotePending(data.encounterId); break;
      case "HAMI_SCRIBE_EXPIRED": showScribeExpired(data.code ?? "SESSION_EXPIRED"); break;
      case "HAMI_SCRIBE_ERROR": showScribeError(data.code, data.message); break;
      default: break;
    }
  }
});
```

The handler functions are placeholders for the partner's UI. Events drive the interface only; results arrive by webhook.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Iframe says the link cannot be used | `INTAKE_LINK_INVALID` with `rejected`: link loaded twice, too old, or from another group. Make a new ingestion call. |
| Patient cannot be heard | `allow="microphone"` on the iframe, host page on HTTPS, browser permission granted, network allows WebRTC. |
| Page receives no events | Only an `embedUrl` intake sends intake events. The Standard intake link and Copy Embed Code send none. For `embedUrl` and Scribe: the host page origin is registered exactly as the browser reports it; `referrerpolicy="strict-origin-when-cross-origin"` is on the iframe; for Scribe, the single allowed origin is set. |
| No intake summary arrives | URL and secret both set for the group; endpoint replied `2xx` within 15 seconds; unfinished intakes are not sent by default. Have a group member read a missed summary in the Hami web app, and contact the Hami team if it is not there. |
| Scribe webhook repeats | Expected on failures. Deduplicate on `X-Hami-Idempotency-Key`. |

## Testing

Local development: Hami cannot reach `localhost`, so the developer exposes the webhook handler through a tunnel with a public `https://` URL (for example a Cloudflare quick tunnel, `cloudflared tunnel --url http://localhost:3000`) and gives that URL to the Hami team for the test group. For iframe events on a local page, the developer asks the Hami team to register `http://localhost:<port>` for the test group (the single Scribe origin has to be agreed), on a different port from the webhook handler, for example `8080` for the page and `3000` for the handler. The microphone works on `localhost` without HTTPS; anywhere else the page needs HTTPS. Fictional data only; expose only the handler and stop the tunnel afterwards.

On the test group, complete a short intake with invented answers and watch the events arrive; confirm the intake summary reaches the test endpoint, passes the secret check and is answered within 15 seconds; if Scribe is used, sign off a test note and confirm the Scribe webhook and its deduplication; load a used `embedUrl` again and check `INTAKE_LINK_INVALID` handling; send a delivery with a wrong secret and expect `401`; confirm `emergency_patient: true` reaches a clinician even if storing fails, and that a later `false` does not clear it.

## Docs map

| Task | Page on the docs site |
| --- | --- |
| Both webhooks, delivery rules | `/guides/webhooks.md` |
| Storing and matching summaries | `/guides/get-ai-summaries.md` |
| Webhook payload references | `/api-reference/webhooks/intake-summary.md`, `/api-reference/webhooks/scribe-session-completed.md` |
| Intake iframe and QR code | `/guides/embed-intake.md` |
| Scribe iframe | `/guides/embed-scribe.md` |
| Every iframe event | `/api-reference/embed-events.md` |
| Identifiers across webhooks | `/concepts/transactions-and-appointments.md` |
| Security review | `/go-live/security.md` |

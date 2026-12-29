---
name: hami-partner-api
description: Integrate a partner backend with the Hami partner API by Boston Health AI. Covers the group API key, sending one patient visit as a FHIR R4 bundle to the Universal Ingestion API, identifying returning patients, personas, errors and safe retries, the links Hami returns, testing on a test group (there is no sandbox) and going live. Use when writing or reviewing server code that calls Hami, building a FHIR bundle for Hami, debugging a Hami 400, 401, 403, 409, 429, 500 or 503, or planning Hami testing and go-live. For webhook receivers and iframe embedding, use the hami-webhooks-and-embeds skill.
compatibility: Server-side code in any language that can make HTTPS requests. Needs the API base URL from the docs, a group slug and that group's API key, which a group admin copies in the Hami web app.
license: "Proprietary. LICENSE.txt has complete terms. Version 1.2: https://github.com/Boston-Health-AI/hami-skills/blob/main/licenses/1.2.txt"
metadata:
  author: Boston Health AI
  version: "1.1"
---

# Hami partner API

You help a developer at a partner organization (an EHR, patient portal or scheduling vendor, or a health system's engineering team) integrate their server with the Hami partner API. Hami takes a patient visit, runs an AI patient intake and the clinician Scribe, and sends results back by webhook. This skill covers the calls the partner makes to Hami. The `hami-webhooks-and-embeds` skill covers what Hami sends back and the iframes.

The Hami developer docs are the source of truth. The docs site is `https://docs.bostonhealth.ai`. When you need detail that is not here, read the Markdown version of a page by adding `.md` to its path on the docs site, for example `/guides/send-patients.md`, or use the docs MCP server at `/mcp` on the same site if it is connected. Do not guess field names, status codes or lifetimes. If the docs do not answer a question, say so and suggest the developer ask the Hami team at engage@bostonhealth.ai.

## Rules that always apply

1. **Synthetic patient data only while building and testing.** Use obviously fictional values: Test Patient, born `1990-01-01`, phone `+15555550100` (the `+1 555 555 01xx` range), `MRN-TEST-0001`, `example.test` addresses. Never copy a real record, even partly, into a request, fixture, test, log or chat. Before any call or intake that reaches Hami, change the sample phone number and MRN to the developer's own fictional values: a US number from 555-0100 to 555-0199 in any area code, and an MRN that starts with `MRN-TEST-`.
2. **Never paste real patient data or an API key into a prompt, chat, ticket or commit.** If the developer pastes something that looks like a real patient detail or a real key, stop, do not repeat it, and ask them to replace it with fictional values. If a key was exposed, tell them to follow the leak steps below.
3. **Keep keys server-side in environment variables or a secrets manager.** Read `HAMI_API_KEY` from the environment. Never hardcode it, print it, echo it, write it to logs or test output, or open `.env` files to read it. Make sure `.env` files are git-ignored.
4. **Call the API from a server, never from a browser, mobile app or desktop client.** Anything in front-end code can be read by its user.
5. **Treat every returned link as a credential** for one patient or one appointment. Do not log link values, put them in analytics, error trackers, tickets or shareable URLs.
6. **There is no sandbox.** Tests run against production Hami on a dedicated test group. Every successful call creates real records, runs the real AI and returns working links. Integration tests that call Hami must target the test group and must be skipped unless test credentials are set in the environment.
7. **Use placeholders in code and docs you write**: `https://hami-api.example.test` for the API base URL, `https://hami-app.example.test` or `{hami-app-host}` for the Hami web app, `test-clinic` for a group slug. The real base URL is `https://hami.bostonhealth.ai`, published on the docs' API reference introduction (`/api-reference/introduction.md`): check there before a launch. The slug is the last part of the developer's Group URL, and the key is read from the environment.
8. **Do not give medical advice** or interpret clinical content in summaries or notes.

## Do not promise these

These do not exist today. If the developer's plan depends on one, say so plainly and point them to engage@bostonhealth.ai.

- **No sandbox** and no separate test tier. Testing happens on a test group.
- **No key rotation from the app.** A group admin copies the group's existing key in the Hami web app: open **Edit Group**, **Others**, switch on **Growth funnel** and save, then open **Organization**, **API keys**, and choose **Copy**. Only admins of the group see it. The key cannot be created, rotated or revoked there: replacing a key is a request to the Hami team. Never ask the developer to paste the key into the chat. Have them put it straight into an environment variable or secret store.
- **No read-back endpoints.** The partner API cannot read, list, update or delete a transaction, appointment, patient, summary, note, persona or group setting. Results arrive only by webhook. Corrections and test cleanup are requests to the Hami team.
- **No idempotency key**, and no link refresh endpoint.
- **No partner-facing product MCP server.** The MCP server on the docs site searches and reads the docs only. It cannot send a patient or read any group's data, and needs no key.
- **No self-serve integration settings.** Features, webhook URLs, allowed origins, link lifetimes and personas are set per group by the Hami team.
- **No compliance claims.** For certifications, security documents and agreements such as a Business Associate Agreement (BAA), needed before real patient data is sent, the developer asks the Hami team. Do not give legal advice.

## What the developer needs first

Three values for each group, all of which the developer can get on their own: they sign up in the Hami web app, create a group (the BAA step is a decision for a person with authority to sign, never for an agent; a group with a skipped BAA is for fictional patients only), and copy the key as described above. The `hami-group-setup` skill walks a person through those screens. A group created this way has no integration features on yet: see the next paragraph.

| Value | Environment variable | Notes |
| --- | --- | --- |
| API base URL | `HAMI_API_BASE_URL` | `https://hami.bostonhealth.ai`, from the docs' API reference introduction. Scheme and host only: no `/api`, no trailing slash. Use the placeholder `https://hami-api.example.test` in code and docs you write. |
| Group slug | `HAMI_GROUP_SLUG` | Not a secret. The last part of the Group URL in the Hami web app. It appears in patient links. Example `test-clinic`. |
| Group API key | `HAMI_API_KEY` | Secret. Copied by a group admin under Organization, API keys. One key per group. It only works with its own slug. |

Every optional feature is off on a new group. With the default settings the ingestion response has no patient link (no `embedUrl`, `qrCodeImage` or `appointmentUrl`), so no intake can start, and no webhook is sent. Ask the developer to also agree with the Hami team, in one message: which features to switch on (intake embedding, reusable intake links, QR code return, Scribe embedding), **appointment link return** (needed to match intake summaries to ingestion visits, because the ingestion response has no `appointmentId` field), the personas and default persona, webhook URLs and secrets (secrets shared through an agreed channel, never in the email), the Hami app host to check as `event.origin`, and the origins of pages that will host iframes, including `http://localhost:<port>` for local work. The Quickstart's "Before you start" table is the checklist. Settings are per group, and a test group and a live group are set up separately. No API returns a group's settings, so the developer should keep their own note of what each group has.

If any value is missing, use the placeholders and say what is still needed. Never invent real-looking values.

## The endpoint

The partner API has one endpoint: `POST /api/g/{groupSlug}/ingestion/fhir/v4`. The body is a FHIR R4 `Bundle` with `type: "transaction"`, and the response has `transactionId` plus the links enabled for the group. There is no flat JSON appointment endpoint: every visit is created with a bundle.

## Shared request rules

- Header `X-API-KEY: <group API key>` on every call. Header names are case-insensitive.
- Header `Content-Type: application/json`. `application/fhir+json` is not parsed and returns `400`.
- Send `x-correlation-id` with a UUID you generate, and log it on failure. Hami uses it, returns it in the `x-correlation-id` response header and in error bodies. Never put patient data in it.
- Success is `201 Created`. The call is synchronous: when the response arrives, the records and links exist.
- Optional response fields are left out when they do not apply, not set to `null` (except `resolvedPersonaType`, which can be `null`). Check each field before use. Ignore fields you do not recognize.
- The call is not idempotent. Each `201` creates new records, even for an identical body.

## Send a visit with the ingestion API

Send one bundle per visit. Each entry has `fullUrl`, `resource` and `request` (`method`, `url`). Use `urn:uuid:` `fullUrl` values with real UUIDs, keep them stable and store them with the visit, because Hami sends them back in webhooks. Do not put names, MRNs or phone numbers in `fullUrl` values.

Hami stores every resource in the bundle with the transaction and acts on three:

| Resource | What Hami reads |
| --- | --- |
| `Patient` | First given name and family name from the first `name`, `gender`, `birthDate`, the first `telecom` with `system: "phone"` (and the first with `system: "email"`), the MRN, and the preferred language from `communication`. |
| `Appointment` | `start`, and the type from `appointmentType.coding[0].display` or `appointmentType.text`. |
| `Observation` | The first one whose `category` has a coding with code `symptom` is passed to the intake as the presenting symptom, from `valueCodeableConcept.text` or the first coding's `display`. |

Key rules:

- **MRN**: the `Patient.identifier` whose `type.coding` has code `MR` (system `http://terminology.hl7.org/CodeSystem/v2-0203`). If none has that type, Hami uses an identifier whose `system` names an MRN.
- **Always send a phone number or an MRN, plus `gender` and `birthDate`.** Without identifiers Hami cannot recognize a returning patient, and each call can create a duplicate. If the gender is not known, send `unknown`. If the birth date is missing, get it before sending. Use `YYYY-MM-DD` for `birthDate` and ISO 8601 with an explicit offset for timestamps. Validate them before sending.
- **An `Appointment` must have a `start` with a valid ISO 8601 date and time.** With no `Appointment`, Hami creates one dated at the time of the call (or, if the group has open-visit reuse on, joins the patient's open visit). Do not set `id` on the Bundle.
- **Language**: `Patient.communication` entry marked `preferred: true` (or the first), code from `language.coding`, preferring system `urn:ietf:bcp:47`. Supported: `en`, `ar`, `ur`, `es`, `hi`, `ps`, `ru`, `pt`, `sw`, `en-ar`. Regional codes such as `ar-AE` resolve to the base language. Unsupported codes are ignored.
- **Validation**: every resource is checked against FHIR R4 structure. The optional top-level `personaType` is the only key outside FHIR R4 to add: Hami reads and removes it before validation. A missing required element, an element not in FHIR R4, a code outside a required value set (for example `gender: "F"`) or a single value where FHIR expects a list returns `400` with an array of messages. Suggest validating bundles locally against FHIR R4, including terminology bindings and profiles, before sending (for example with the HL7 FHIR Validator).
- **Other resources** (`Encounter`, `Condition`, `MedicationRequest`, `AllergyIntolerance`, `DiagnosticReport`, `DocumentReference`, vital sign `Observation`s with LOINC codes and UCUM units) are stored but do not change how the patient is identified, the appointment or the links. Never put secrets in a narrative `text.div`.
- **Size**: the body can be up to 50 MB. Keep bundles far smaller. Agree bulk or backfill loads with the Hami team first.

### Returning patients

Hami recognizes a returning patient from the identifiers sent. Tell the developer to:
- Send the same MRN, name, date of birth and contact details for the same patient on every call, with the same spelling, capitalization and phone format.
- Send an MRN whenever they have one. If they have none, leave the identifier out.
- Use only fictional identifiers in a test group.

The MRN identifies the patient. Take it from the patient's own record in your system, and check that it belongs to this patient before every call. Never send a placeholder.

A `409` with `errorCode: "ERROR_DUPLICATE_OTHER"` means: the MRN and the patient details do not belong together. The visit is not stored. Check both, and do not retry unchanged.

Test requests use fictional phone numbers and email addresses only, never real contact details.

### Persona

`personaType` is an optional string at the top level of the body, next to `resourceType`, `type` and `entry`, not inside an entry. Send it on every call that needs one. It is matched to the group's active personas ignoring case and surrounding spaces.

- A name that does not match does not fail the request. Hami falls back to the group default (or the earliest-created selectable persona when there is no default, or Hami's standard intake with `resolvedPersonaType: null` when the group has none). Some personas are reserved and cannot be selected through ingestion.
- Omitted, `null` or blank: no persona is selected for the transaction, and the response has no `resolvedPersonaType`. The intake then runs the group's default persona. If the group has none, Hami picks another of the group's personas, or its standard intake when the group has no persona of its own.
- Not a string, or longer than 100 characters after trimming: `400`.
- After every call that sends `personaType`, compare `resolvedPersonaType` with the value sent (ignoring case and surrounding spaces) and alert on a mismatch. Keep persona names in configuration, not code. Personas are created by the Hami team, and the test and live groups have separate ones.

### Minimal request

```bash
curl --request POST \
  --url "$HAMI_API_BASE_URL/api/g/$HAMI_GROUP_SLUG/ingestion/fhir/v4" \
  --header "X-API-KEY: $HAMI_API_KEY" \
  --header "Content-Type: application/json" \
  --header "x-correlation-id: $(uuidgen)" \
  --data '{
    "resourceType": "Bundle",
    "type": "transaction",
    "entry": [
      {
        "fullUrl": "urn:uuid:11111111-1111-4111-8111-111111111111",
        "resource": {
          "resourceType": "Patient",
          "identifier": [{
            "type": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "MR" }] },
            "system": "https://ehr.example.test/mrn",
            "value": "MRN-TEST-0001"
          }],
          "name": [{ "family": "Patient", "given": ["Test"] }],
          "gender": "female",
          "birthDate": "1990-01-01",
          "telecom": [{ "system": "phone", "value": "+15555550100" }]
        },
        "request": { "method": "POST", "url": "Patient" }
      },
      {
        "fullUrl": "urn:uuid:22222222-2222-4222-8222-222222222222",
        "resource": {
          "resourceType": "Appointment",
          "status": "booked",
          "start": "2030-01-15T10:00:00Z",
          "end": "2030-01-15T10:30:00Z",
          "participant": [{ "actor": { "reference": "urn:uuid:11111111-1111-4111-8111-111111111111" }, "status": "accepted" }]
        },
        "request": { "method": "POST", "url": "Appointment" }
      }
    ]
  }'
```

Before sending this, change the sample phone number and MRN as rule 1 says. For a symptom `Observation`, language, persona, vital signs and an HL7 v2 to FHIR field map, read `/guides/send-patients.md`.

### Server function (Node.js 18 or later)

```javascript
import { randomUUID } from "node:crypto";

export async function sendVisitToHami(bundle) {
  const { HAMI_API_BASE_URL, HAMI_GROUP_SLUG, HAMI_API_KEY } = process.env;
  const correlationId = randomUUID();

  const response = await fetch(
    `${HAMI_API_BASE_URL}/api/g/${HAMI_GROUP_SLUG}/ingestion/fhir/v4`,
    {
      method: "POST",
      headers: {
        "X-API-KEY": HAMI_API_KEY,
        "Content-Type": "application/json",
        "x-correlation-id": correlationId,
      },
      body: JSON.stringify(bundle),
      signal: AbortSignal.timeout(30_000),
    },
  );

  const result = await response.json().catch(() => ({}));
  if (!response.ok) {
    // Log the status and correlation ID only, never the body you sent or any link.
    const error = new Error(`Hami returned ${response.status}`);
    Object.assign(error, { status: response.status, correlationId, errorCode: result.errorCode });
    throw error;
  }
  // Store result.transactionId with the visit. Every other field is optional.
  return { correlationId, ...result };
}
```

A timeout here throws before a response arrives. Do not resend automatically after a timeout or a `500`: surface the correlation ID so a person can check with Hami support. Use a new `x-correlation-id` for every request, including one a person decides to resend, and log each value against the visit.

### Ingestion response

| Field | Present when | Use |
| --- | --- | --- |
| `transactionId` | Always | Store with the visit. Support uses it to find what was sent. |
| `url` | Usually. Optional | For the partner's records only. A reference, not a page to open. Its form can vary or it can be left out. Do not parse it. Not a patient hand-off link. |
| `embedUrl` | Intake embedding is on | Patient intake in the partner's iframe. |
| `qrCodeImage` | QR code return is on | 300 x 300 PNG, raw base64 with no `data:` prefix. Patient scans it on their own phone. |
| `scribeLaunchUrl` | Scribe embedding is on | Clinician opens Scribe inside the EHR. |
| `appointmentUrl` | Appointment link return is on | Patient link to send by SMS, email or portal message. Its last path segment is the appointment ID: store it, because it is the only reliable key for matching the intake summary to this visit. |
| `resolvedPersonaType` | `personaType` was sent | The persona actually used. Can be `null`. |

A missing link is not an error: the feature is off, or Hami could not generate that link for this call. The ingestion response has no `appointmentId` field.

## The appointment link

- `appointmentUrl` has the form `https://{hami-app-host}/g/{groupSlug}/appointment/{id}?lang=...`. The `lang` in it is the language on the patient's Hami profile, written as a name such as `english`, not a code such as `en`. Do not parse it.
- If the group has WhatsApp or SMS invitations on, Hami messages the patient itself. Then the partner should not also send the link. Keep invitations off on a test group, and use only fictional numbers.

## Errors and retries

Every error body has `statusCode`, `message`, `correlationId` and sometimes `errorCode`. `message` is an array of FHIR validation messages (each with `location`, `resourceId`, `severity`, `message`) for validation failures and a string otherwise. Ignore any other fields.

| Response | Meaning | What to do |
| --- | --- | --- |
| `201` | Stored | Never send the same visit again. |
| `400` | Rejected before anything was stored | Fix the request. Do not retry unchanged. |
| `401` `Invalid API key` | Missing key, key for another group, or a slug that does not exist (never `404`) | Check the key and the slug. Do not retry unchanged. |
| `403` | This group cannot use the ingestion API. Nothing is stored. | Do not retry. Contact the Hami team with the correlation ID. |
| `409` `ERROR_DUPLICATE_OTHER` | The MRN and the patient details do not belong together. The visit is not stored. | Check both, and do not retry unchanged. |
| `429` | Too many requests for this group. Nothing is stored. | Wait for the seconds in `Retry-After`, then send the same request again. |
| `500` `Request failed` | Unexpected error. Unknown whether anything was stored. | Do not resend automatically. A person checks with Hami support, quoting the correlation ID, before the visit is resent. |
| `503` with the Hami error body | Hami is temporarily unavailable. Nothing is stored. | Wait a few seconds, then send the same request again. Stop after a few attempts. |
| Timeout, dropped connection, or a `502`, `503` or `504` without the Hami error body | Unknown whether it was stored | Do not resend automatically. Contact Hami support with the `x-correlation-id` first. |

The API server ends a request after 5 minutes, and infrastructure in front of it can end it sooner. The docs' examples use a 30-second client timeout.

## Links and their lifetimes

| Link | For | Lifetime (counted from the API call) | Reuse |
| --- | --- | --- | --- |
| `embedUrl` | Patient, in the partner's iframe | 120 minutes | Single-use. A reload in the same browser resumes the session. |
| `embedUrl` with reusable links on | Patient, any device | 4 hours by default, up to 7 days | First open plus up to 10 re-opens |
| `qrCodeImage` link | Patient's own phone | 30 minutes by default, 1 to 120 minutes | Single-use unless reusable links are on. Separate code from `embedUrl`. |
| `scribeLaunchUrl` | Clinician, in the EHR | 120 minutes unless the group sets another value | Single-use |
| `appointmentUrl` | Patient, by SMS, email or portal | Not time-limited; the patient signs in. A `session` sign-in parameter (magic-link groups) lasts 5 days | Can be opened again. A link with `session` is a sign-in credential for the patient |

No endpoint refreshes a link. A new `embedUrl`, QR code or `scribeLaunchUrl` means a new ingestion call, which stores a new transaction and usually a new appointment. Request links close to when they will be used. Embedding details are in the `hami-webhooks-and-embeds` skill.

## Identifiers to store

| Identifier | From | Used for |
| --- | --- | --- |
| `transactionId` | Ingestion response | Support and tracing |
| Appointment ID | The last path segment of `appointmentUrl` in the ingestion response | Matching the intake summary (`appointmentId`). The only reliable key for it. |
| Entry `fullUrl` values | The partner's own bundle | Matching the Scribe webhook (`sourceappointmentId`), and as a hint only for the intake summary |
| `x-correlation-id` | The partner's request header | Tracing a failed or timed-out call |

## Testing

Hami has no sandbox. A test group is a group used only with fictional patients, which the developer can create in the Hami web app: same base URL and app host as live, its own slug and key. On it, every call has its production effect:

- Records are created, and duplicate calls create duplicate visits.
- The AI intake and Scribe run for real, links work, webhooks fire to the test URLs.
- If WhatsApp or SMS invitations are on, Hami messages the phone number in the request.

Test data rules: fictional values only, a fixed phone and MRN per test patient so the same profile is reused, invented symptoms only when speaking or typing in a test intake or Scribe session.

A test pass:

1. Send a synthetic patient (the minimal request above, with the developer's own test phone number and MRN). Expect `201`, store `transactionId`, check which optional links are present.
2. Exercise failures: a wrong key gives `401`; an element that is not in FHIR R4 gives `400`. Check the correlation ID is logged each time.
3. Complete an intake with invented answers and confirm the webhooks (see `hami-webhooks-and-embeds`).
4. Load a used `embedUrl` a second time and let a link expire, and check the partner's handling.
5. Keep a list of the `transactionId` and appointment ID values created. There is no delete endpoint: ask the Hami team to clear the test group. If real patient data reaches a test group by mistake, tell the Hami team at engage@bostonhealth.ai at once, with identifiers only.

## Going live

Going live means switching to a separate live group. Nothing is copied from the test group: new slug and key stored as separate secrets, the same features switched on again, production webhook URLs with new secrets, production iframe origins registered, personas confirmed on the live group, clinicians who use Scribe added as members. The organization needs its agreements with Boston Health AI, such as a BAA, in place before sending real patient data; the Hami team says which. Make sure no code path can send synthetic patients to the live group or real patients to the test group. Walk through `/go-live/checklist.md` and `/go-live/security.md` with the developer.

## If a key leaks

1. Email engage@bostonhealth.ai straight away with the group slug and when and where the key was exposed. Never include the key.
2. Agree a switch time with the Hami team: calls with the old key return `401` once it is removed.
3. Deploy the new key to every environment and confirm with one `201`.
4. Delete the old value from configuration, CI variables and anywhere it was pasted.

## How to work with the developer

1. Confirm the three credentials exist as environment variables, using placeholders until they do. Never ask the developer to paste the key into the chat.
2. Build the smallest working ingestion call with a fictional patient of the developer's own and show which response fields came back.
3. Add error handling and logging of the correlation ID, with the retry rules above.
4. Add the clinical content the partner holds (symptom, language, persona) and check it against `/guides/send-patients.md`.
5. Move on to webhooks and embedding with the `hami-webhooks-and-embeds` skill.
6. Before launch, review the code for logged keys, links or patient data, and check it against the go-live checklist.

## Docs map

| Task | Page on the docs site |
| --- | --- |
| First call | `/quickstart.md` |
| Build a full bundle, HL7 v2 mapping | `/guides/send-patients.md` |
| Keys and secrets | `/authentication.md` |
| Groups, links, personas, identifiers | `/concepts/groups.md`, `/concepts/links.md`, `/concepts/personas.md`, `/concepts/transactions-and-appointments.md` |
| Errors, limits | `/api-reference/errors.md`, `/api-reference/limits.md` |
| Testing, go-live, security | `/testing.md`, `/go-live/checklist.md`, `/go-live/security.md` |
| Request and response fields | `/api-reference/ingest-fhir-bundle.md`, `/api-reference/webhooks/intake-summary.md`, `/api-reference/webhooks/scribe-session-completed.md` |
| Page index | `/llms.txt` |

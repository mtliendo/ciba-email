# Simple CIBA Example Demo Library walkthrough — Writer edit

Audience: developers evaluating the Simple CIBA Example from the Auth0 Demo Library.
Format: about 2 minute horizontal walkthrough, then vertical cutdowns.
Status: Writer-edited draft for Video Producer, QA Engineer, and Michael approval.

## Writer notes

- The original spoken track was about 247 words. This edit is about 235 words and fixes the pacing problem in the getting-started section.
- The approval decision now belongs to the person reading the email, not to the email itself.
- Exact setup detail stays on the setup cards and in the guide. The narration only names the shape of the setup.
- Writer verification on December 1, 2026: the technical path below matches `README.md` and `docs/getting-started.md`.

## Fact basis

Verified against `README.md` and `docs/getting-started.md` on December 1, 2026:

- The app never writes to Google Calendar when the event is drafted. It writes only after the signed-in user approves the exact request from email.
- The approval email goes to the signed-in user's verified address. The user compares the event details and request code before approving.
- Auth0's default hosted review screen only shows Accept and Decline. The app and email carry the event binding.
- The server binds the event details and Auth0 request ID in a short-lived, encrypted HTTP-only cookie.
- Polling uses the provider interval and backs off on `slow_down`.
- CIBA verifies consent; it does not mint the Google token. For each approved event, the server exchanges the same user's Auth0 refresh token through Token Vault.
- The app writes to the signed-in user's primary Google Calendar with `sendUpdates=none`.
- Decline and expiration do not create events.
- CIBA responses are single-use, and the Calendar write uses a stable event ID. The app does not retry automatically when it cannot confirm the write.

## At a glance

| Time | Part | What is on screen | Who is talking |
| --- | --- | --- | --- |
| 0:00-0:06 | Hook | Pending approval state beside an unchanged Calendar | Voiceover |
| 0:06-0:17 | Premise | App title and architecture diagram | Voiceover |
| 0:17-0:29 | Sign-in and connect | Verified sign-in, Google consent, connected state | Voiceover |
| 0:29-0:46 | Draft and request | Event form, local/UTC review, Request email approval | Voiceover |
| 0:46-1:05 | Email decision | Approval email, matching request code, Accept/Decline screen | Voiceover |
| 1:05-1:22 | Approved write | Approved state, Open in Google Calendar, created event | Voiceover |
| 1:22-1:33 | Decline boundary | Decline email, Approval declined, unchanged Calendar | Voiceover |
| 1:33-1:52 | Getting started | Guide, setup cards, local command | Voiceover |
| 1:52-1:58 | Why it matters | One HeyGen talking-head beat, maximum 8 seconds | Michael avatar |
| 1:58-2:04 | Close | Demo title and repository/Demo Library close card | Voiceover |

## Script

### 0:00-0:06 — Hook

[Open on the app's waiting-for-email-approval state. Cut to Google Calendar without the new event.]

This event is only a draft. The app can't put it on the calendar yet.

### 0:06-0:17 — Premise

[Show the app title, then the architecture diagram. Emphasize the approval step between the browser and Calendar write.]

Simple CIBA Example is an Auth0 demo about one boundary: drafting is separate from approval.
The browser plans the event. You decide from your inbox whether it happens.

### 0:17-0:29 — Sign-in and connect

[Use QA's sign-in and Google consent footage. Redact the test email address. End on Google Calendar connected.]

First, sign in with a verified email address and connect Google Calendar.
That gives the app delegated access it can use later. It still doesn't create the event.

### 0:29-0:46 — Draft and request

[Show the event form being filled, the review state, and Request email approval. Keep the request code visible only in the app/email comparison shot.]

Enter the title, start time, and duration.
Check the local and UTC times, then request email approval.
The server binds that exact event to the request in a short-lived encrypted cookie.

### 0:46-1:05 — Email decision

[Show the approval email and the request-code comparison. Then show Auth0's Accept/Decline screen. Do not show real credential values.]

Auth0 sends the approval email to the signed-in user.
Compare the event details and request code before clicking through.
The default Auth0 screen only asks Accept or Decline.

### 1:05-1:22 — Approved write

[Show Accept, the app's Approved · Event created state, Open in Google Calendar, and the matching event details.]

While the request is pending, nothing is written.
After approval, the server exchanges the signed-in user's refresh token through Token Vault.
Then it creates one event on that user's primary calendar.

### 1:22-1:33 — Decline boundary

[Show the second request, Decline, Approval declined, and the unchanged Calendar list.]

Decline the request and the app reports it.
Google Calendar stays unchanged.
Expiration writes nothing either.

### 1:33-1:52 — Getting started

[Show the getting-started guide. Put five short setup cards on screen: Auth0 app, CIBA + Token Vault grants, My Account API + refresh tokens, Google connection, local env. End on `corepack pnpm dev`.]

To run it, follow the getting-started guide.
Create a confidential web application.
Enable CIBA, Token Vault, and refresh tokens.
Use a dedicated Google connection for Calendar.
Then copy the environment example, install with pnpm, and run locally.

### 1:52-1:58 — HeyGen beat

[One HeyGen talking-head beat. Maximum 8 seconds. Use Michael's ElevenLabs voice line as the lip-sync source. Do not use it as the hook.]

The important part is the order: consent first, Calendar write second.

### 1:58-2:04 — Close

[Return to the app title screen. End on a clean close card with the repository name and Demo Library positioning.]

Simple CIBA Example is built for the Demo Library.
Draft first. Approve by email. Write once.

## Vertical cutdowns

### Clip 1 — Approval boundary, 42 seconds

Use the hook, draft/request, email comparison, approval, and created event.
Hook line: This event is only a draft. The app can't put it on the calendar yet.

### Clip 2 — Decline writes nothing, 31 seconds

Use the second request, the email decision, Decline, Approval declined, and unchanged Calendar.
Hook line: This approval email is allowed to say no.

### Clip 3 — Run it yourself, 45 seconds

Use the hosted acceptance path, architecture diagram, and getting-started setup cards.
Hook line: You can test this whole approval boundary yourself.

## Production notes

- Use QA's verified recordings because the Auth0 app is intentionally reset after QA.
- Do not show access tokens, refresh tokens, passwords, client secrets, or real credential values.
- Blur or cover the QA test email address wherever it appears.
- Crop browser chrome, test recording overlays, taskbars, and off-topic tabs where possible.
- Read `sendUpdates=none` only if it becomes necessary; do not spend narration time on it.
- Read `slow_down` as "slow down" if it is mentioned.
- Enable the platform AI-generated or altered-content label if this is published with the cloned voice or HeyGen avatar.

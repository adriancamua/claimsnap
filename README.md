# ClaimSnap - hackathon prototype

> **DEMO PROTOTYPE - NOT A REAL CLAIM - MOCK DATA ONLY**

ClaimSnap lets a frontline worker go from **photo to draft claim in about 60 seconds** on their phone. The worker checks safety, snaps a photo, reviews what a (simulated) AI suggests, fixes anything wrong, and sends it as a **DRAFT** for a person in the claims team to review.

It never lodges, approves, declines or pays a claim, and never states a coverage, fault or fraud decision.

## What Acme Insurance does today vs what this adds

| Today | ClaimSnap adds |
|---|---|
| Fill in a PDF Property or Liability Claim Form | Guided 6-step flow on the phone, no forms |
| Email it to claims@acmeinsurance.com or call (02) 0000 0000 | One-tap "Copy email draft for claims@acmeinsurance.com" with every field filled |
| No photo pre-fill | Photo -> AI-suggested draft with confidence per field and "what the AI saw" |
| No coverage check in app | Honest placeholder: "Coverage check needed by claims team" |
| No in-app record | Manager list of all drafts with a full audit trail |
| - | Safety gate first: stops the claim if anyone is hurt or the area is unsafe |
| - | Eval panel: test cases, pass/fail, and a log of what people corrected |

## How to run

No dependencies, no API keys, no backend.

```bash
cd prototype-claimsnap
npm install     # nothing to download - zero dependencies
npm run dev     # http://localhost:5173
```

The terminal also prints a `Phone:` address. Open it on a phone on the same Wi-Fi to try it.

## Install it on your phone

The app is a Progressive Web App (manifest + offline service worker). Phones only allow a full offline install from an **HTTPS** address, so the quickest path is a free static host:

1. Go to **app.netlify.com/drop** and drag the `prototype-claimsnap` folder onto the page (or use GitHub Pages / Vercel / Cloudflare Pages).
2. Open the HTTPS link it gives you on your phone.
3. **iPhone (Safari):** Share -> *Add to Home Screen*. **Android (Chrome):** menu -> *Install app* / *Add to Home screen*.
4. Open it once while online. After that it works offline, including in flight mode.

Testing over the LAN address (`http://192.168.x.x:5173`) works for the whole flow, and *Add to Home Screen* creates a shortcut, but offline mode needs HTTPS.

## The 6 steps

1. **Safety first** - "Is everyone safe?" If No: stop, call 000 and the site manager, do not continue.
2. **Capture** - Take a photo with the in-app camera (live viewfinder, big shutter, flip, retake / use photo), upload, or pick one of 3 sample photos. Site and asset pickers, timestamp, typed note or a 30-second voice note.
3. **AI draft (simulated)** - 2-second "Analysing photo..." then a deterministic mock maps each sample photo to fields. No real AI call. Labelled "AI suggestion - please review", with High / Medium / Low confidence and what the AI saw. Low confidence fields are left blank with "Unsure - please check".
4. **Review and edit** - every field is editable. "What did the AI get wrong?" logs a correction.
5. **Human review checklist** - reviewed details, photos accurate, understand it is a DRAFT, consent to use photos for this claim only.
6. **Confirmation** - `CLM-DEMO-1042` (increments), status "DRAFT - Awaiting human claims review", NOT lodged / NOT approved / NO payout decision. Copy email draft, print or save as PDF, edit and resend. Manager list shows every draft with its audit trail.

## In-app camera

"Take a photo" opens a live viewfinder inside the app using the rear camera. The photo is taken from the video frame, resized, and kept in this browser only. The camera stops as soon as you leave the screen.

The browser asks for camera permission the first time. Camera access needs **HTTPS** (or `localhost`), so on the LAN `http://192.168...` address, inside the Claude preview, or if permission is denied, the app falls back to the phone's own camera app with one tap.

## Live AI and shared database (Claude-hosted version)

When ClaimSnap runs as a Claude artifact page, it lights up two extras. Anywhere else (GitHub Pages, `npm run dev`) it falls back to the simulated AI and a built-in site list, so the demo always works.

- **Live photo AI.** On the capture screen the worker ticks "Send this photo and note to Claude AI". Claude reads the photo, site, asset and note and returns each field with High / Medium / Low confidence, plus what it saw. Low fields stay blank. Any cover, fault, payment or fraud wording is stripped before it reaches the screen. If Claude spots an injury or immediate danger, a safety banner appears on the review screen. If Claude doesn't answer, the app falls back to the demo AI (sample photos) or blank fields.
- **Shared database.** The `sites` collection holds each site's region, mock policy reference and assets (with asset types). It prefills the site and asset pickers and the policy reference ("From site record"). The owner and editors can edit policy references and add sites or assets from **Sites and policies**. Everyone else reads only.
- **Live eval.** The Eval panel can run the 3 sample photos through live Claude and score them with the same checks, next to the demo AI results.

Drafts, photos, corrections and the audit trail still stay on the device only.

## Guardrails built in

- Persistent demo banner on every screen.
- No coverage, approval, payout, fault, liability or fraud language. "Will this be covered?" always answers "Coverage check needed by claims team".
- Mock data only: mock user "Alex, Warehouse Lead", mock policy `ACME-DEMO-001`, phone number from the ACMA fictional range.
- Photos are resized and stored in this browser only (localStorage). Nothing is uploaded. Sample photos are illustrations with no people. No facial recognition.
- **Delete all demo data** on the home screen clears every draft, photo, correction and log in one tap.
- Safety overrides speed: typing words like "injured", "bleeding", "fire" or "unsafe" in the note or "People involved" stops the flow and shows safety steps first.
- Audit trail: created, AI suggested, edited, correction, submitted, resubmitted, email copied, summary printed - each with time and user.
- Accessibility: 48px+ touch targets, labels on every input, keyboard navigable, focus moves to each new screen heading, confidence shown as text not just colour, WCAG AA contrast, respects reduced motion, light and dark mode.

## Eval panel (honest results)

3 test cases x 4 checks. Current result: **7 Pass, 2 Fail, 3 Unsure**.

- Test B fails "Damage seen": the AI misses the ceiling stain.
- Test C fails "Asset read from photo": the AI reads the sign as Building A, not B. In the flow this shows up as a Medium-confidence warning telling the worker to check.
- "Unsure" = the AI left the field blank and asked a person, which is the safe behaviour.

Corrections people make in the flow appear below, with a "most corrected fields" count.

## 60-second demo script

| Time | Do | Say |
|---|---|---|
| 0s | Tap **Delete all demo data**, then **Start a claim draft** | "Alex on the warehouse floor. A forklift just clipped the racking." |
| 5s | Tap **Yes, everyone is safe** | "Safety first. If they tap No, the claim stops and it tells them to call 000." |
| 10s | Tap sample **Forklift hit racking** | "In real life this is the phone camera. Site and asset fill in." |
| 15s | Tap **Make my draft** | "The AI looks at the photo. It is simulated for the demo." |
| 20s | Point at badges and **What the AI saw** | "Every field shows its confidence. It did not guess who was involved, it says Unsure." |
| 30s | Type "Driver: Sam (demo)" in **People involved** | "Everything is editable, and corrections are logged so the AI improves." |
| 40s | Tick the 4 boxes, **Send as DRAFT for review** | "It is a draft for a person. Not lodged, not approved, no payout." |
| 50s | Show **CLM-DEMO-1042**, tap **Copy email draft** | "Same claims@acmeinsurance.com inbox the team uses today. No new system needed." |
| 55s | Home -> **Eval panel** | "And we show where the AI fails, openly." |

## Files

- `index.html` - the whole app (HTML, CSS, JS in one file)
- `manifest.webmanifest`, `sw.js`, `icons/` - install to home screen and offline
- `server.js` - tiny zero-dependency static server for `npm run dev`

Not connected to Acme Insurance, Salesforce or any insurance system. No login.

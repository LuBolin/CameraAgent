# Photo Helper — Pitch Script

**This is the script.** Everything else pitch-related in this repo is either an input to it or superseded by it.

Pace: **145 WPM**. Each part is one paragraph — say it straight through.

---

## 1 · Problem statement — 0:00

You all carry a professional camera, and most of us barely use it. We ask for "brighter"; the camera offers ISO, EV and white balance. We can all tell a good photo from a bad one — we just cannot take the good one. A community center runs a weekly class for thirty seniors: one instructor, thirty learners. Teaching cannot close that gap. Translation can. If only something could.

*68 words · ≈28 s*

---

## 2 · Solution & application — 0:28

Photo Helper does. You speak the outcome — "brighter, focus on Grandma, shoot in five seconds" — and it builds a small, visible plan, checks it against what this phone can actually do, then carries it out on the real camera. And it does not stop at the shutter. The same voice carries the rest of the journey: enhance the photo, write the caption, send it to family or post it. Speak, capture, edit, caption, share — one conversation, on the phone already in your pocket. Seniors are where we start, not where we stop.

*92 words · ≈38 s*

---

## 3 · Demo — voice capture + composition — 1:07

One sentence. No menus. *(tap Mic)* "Make the picture brighter, focus on the panda, and take a photo in five seconds." It reads three things: my words, the frame in front of me, and what this phone can actually do. Back comes a plan — not a camera command. There is the exposure, and the reticle on the panda. But watch this — it is not just obeying me. It can see the frame. Left. A little more. Hold there. That is composition coaching, in the same breath as the capture. One sentence, one photo. And if I do not like it — Reset.

*99 words including the live command · ≈41 s of speech, plus ~10 s of countdown and model wait*

---

## 4 · Technical detail — the capture loop — 2:00

Four steps. The phone sends the transcript, one reduced frame, and its own telemetry — which lens is active, what it can and cannot change. Qwen returns strict JSON: at most eight ordered actions, from six allowed types. Nothing else gets through. Android re-parses it, rejects anything stale or unsupported, and maps it to values this lens actually supports. Then CameraX executes. The model never touches the camera — it proposes, the phone decides. Every setting change is transactional: if it fails, it rolls back. And voice is push-to-talk, capped at fifteen seconds, transcribed on-device, never sent to the cloud.

*98 words · ≈41 s*

---

## 5 · Demo — edit, caption & share — 2:40

The photo is taken. But the journey does not end at the shutter. "Make the sky warmer and take the pole out." It edits — and the original is still there, untouched. Every change is a new copy. You never overwrite a memory. "Shorter. Warmer." That is not a description of the picture. That is what I would actually say to my family. I pick the photos. I pick the app. Then it goes — Android's own chooser, not a network we locked you into.

*83 words including the two live commands · ≈34 s of speech, plus the shortened edit wait*

---

## 6 · Technical detail — edit / caption / share — 3:25

Same discipline, three stages. Edit: the model gets the original, the current working copy, and my instruction — and the prompt locks everything I did not ask to change. Identity, expression, pose, lighting, background. The original is immutable, so drift gets caught against it. Caption: the photos and my feedback go in, strict JSON comes back, length-capped — and it is forbidden from inventing names, places or events. I can always edit the result. Share: I choose up to nine photos, and Android hands them to whichever app I pick. Nothing leaves the phone until I say so.

*96 words · ≈40 s*

---

## 7 · WorkBuddy — 4:05

We did not build this alone. WorkBuddy ran three expert roles: one traced the real user journey and found what was broken, one challenged the interface, one implemented and verified on the physical phone. Each had a bounded job, and each had to prove its work with code, tests, or device evidence. It changed what shipped — the Stop control, and Reset staying available while a change can still be undone.

*70 words · ≈29 s*

---

## 8 · Thanks and ending — 4:35

One last thing. You already own a professional camera — and you already have the eye. Photo Helper gives you the hands. Thank you.

*23 words · ≈10 s*

---

## 9 · Buffer — 4:45

Not a paragraph. Do not script it, and do not fill it. Hold the final slide in silence — a clean pause reads as confidence.

---

# Budget check — read this before you rehearse

| | Words | Time |
|---|---|---|
| Parts 1–8, including the live commands | 629 | **≈4:20** |
| Demo dead time (countdown, model waits, slide changes) | — | **≈30 s** |
| **Total** | | **≈4:50** |

**It fits, with about ten seconds to spare.**

Keep these in reserve in case a rehearsal runs long:

1. **Drop the last sentence of part 4** (voice and privacy, 17 w). Saves ~7 s. It is a Q&A answer, not a stage claim.
2. **Drop the last sentence of part 7** ("It changed what shipped…", 19 w). Saves ~8 s.

Either one gives you real headroom. Do not take both — you would be cutting content you may want in Q&A.

---
---

# APPENDIX — skip unless you are editing the script

## Why the opening works

Eleven steps, each caused by the one before it. Nothing repeats, nothing is assumed.

| # | Beat | Job |
|---|---|---|
| 1 | "You all carry a professional camera, and most of us barely use it." | Observation — shared, not accusatory |
| 2 | "We ask for 'brighter'; the camera offers ISO, EV and white balance." | **Cause.** A language mismatch, not a talent gap |
| 3 | "We can all tell a good photo from a bad one — we just cannot take the good one." | **The insight.** Taste is intact; ability is not. The whole pitch rests on this sentence |
| 4 | "A community center runs a weekly class for thirty seniors: one instructor, thirty learners." | **Background.** The gap at scale — the ratio carries the point |
| 5 | "Teaching cannot close that gap. Translation can." | **Pivot.** The obvious remedy is the wrong instrument, because it does not scale |
| 6 | "If only something could." | The wish, left hanging |
| 7 | "Photo Helper does." | The answer, in three words |
| 8 | "speak the outcome … carries it out on the real camera" | How it works, in one breath |
| 9 | "does not stop at the shutter … send it to family or post it" | The full workflow — this is why it is not just a camera remote |
| 10 | "Speak, capture, edit, caption, share" | The line to remember, and the agenda for the next three minutes |
| 11 | "Seniors are where we start, not where we stop" | Application and market breadth, and the handoff to the demo |

### A trap worth remembering

An earlier draft of the opening reached 212 words for a 70-second slot and felt incoherent. Three causes, all worth checking in any paragraph:

- **The core idea was stated three times** in three phrasings ("we just cannot make it" / "you can see the good photo; you cannot take it" / "we can, instantly"). One survives.
- **It was 105 words in a 30-second slot** that holds 72. A paragraph over budget never gets fixed by trimming — only by rewriting.
- **A "but" promised a reversal that never came.** *"…barely use it. But you are not blind to quality."* Both clauses can be true at once, so the contrast was dead. Replaced with a causal link.

If a paragraph feels wrong after two or three targeted fixes, stop patching and rewrite it from scratch. Patch-chains read as fragments.

## Delivery notes

- **Beat 3 is the thesis.** "We can all tell a good photo from a bad one — we just cannot take the good one." Slow down. Half-beat on the em-dash.
- **Beat 5 is the turn.** "Teaching cannot close that gap. Translation can." Two short sentences, not one breath. The rhythm is the argument.
- **Beat 6 → 7 is a drumbeat.** "If only something could." *(pause)* "Photo Helper does." No transition — the gap is the transition.
- **Do not explain ISO, EV or white balance.** The joke is that the audience is expected to know them and mostly does not. Say them flat and fast.
- **Part 3 is the tightest segment.** 50 s must absorb a live command, a model wait, a composition run, a five-second countdown and the capture. If it runs long, cut the Reset line — never talk over the countdown.
- **Image edits are slow.** Part 5 assumes the edit returns quickly. Shorten the wait and label the cut, or run that beat from a pre-warmed session rather than standing in silence.
- **Part 4's key line is "it proposes, the phone decides."** That is the answer to "isn't this unsafe?"
- **Part 6's trust line is "forbidden from inventing names, places or events."** Keep it.
- **Do not name internal task names, model codenames or test counts** in part 7. Device evidence is the point, not the numbers.
- **Part 8 deliberately closes the loop opened at 0:20.** Do not invent a new tagline.

## Alternatives, if a line is not landing

**Hook swap — hardest, most quotable.** Opens with the insight instead of arriving at it. If you use it, drop beat 1 and let it sit alone for a beat.
> Every one of us is a brilliant photo critic. Almost none of us is a photographer.

**Scenario framing, softer** (if the room has no education context):
> Thirty people in a room, one instructor — that ratio is the whole problem, and it is not unique to a classroom.

**Stronger market claim** (business-facing room):
> The class is thirty people. The same gap is every casual photographer on the planet.

**Alternative close:**
> You already own the camera and you already have the eye. What you were missing was the hands.

**Bridge into the scenario** (only needed if you drop beat 5's pivot):
> Now put that in a room. · It does not scale. · And it is not a private failure — it is everywhere.

## Where the product facts came from

Checked against the source, not the marketing copy:

- Voice input targets extend beyond capture: `VoiceInputTarget { EDIT_INSTRUCTION, CAPTION_DRAFT, CAPTION_FEEDBACK }` — `gallery/PhotoWorkflowModels.kt:60`.
- Full journey: `PhotoDestination { CAMERA, GALLERY, VIEWER, EDITOR, SHARE }`.
- Edits are non-destructive: `EditSession` keeps an immutable original plus an `EditVariant` chain. Model is `qwen-image-3.0-pro`; the prompt locks identity, expression, pose, lighting and background, and forbids adding people, objects, text, logos or watermarks (`visual/BailianImageEditClient.kt`).
- Captions: strict JSON schema v1, length caps 80 / 300 code points, prompt is explicitly a warm-grandparent tone and forbids inventing names, places or events (`visual/CaptionContracts.kt`).
- Share: Android chooser intent, max 9 assets, caption as `EXTRA_TEXT` (`share/ShareIntents.kt`).
- Composition: strategies PORTRAIT / SYMMETRY / LEADING_LINES / LOOK_SPACE, two service levels CLOSED_LOOP vs ADVICE_ONLY, 30 s guidance timeout (`coach/Composition.kt`).
- Capture loop: ≤8 ordered actions from 6 allowlisted types, 15 s push-to-talk cap, on-device transcription (`README.md`, `submission.md`).

**Note:** no other script in this repo mentions composition. That demo is new material for this pitch, and the part most likely to surprise you on stage — rehearse it separately.

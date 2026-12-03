# Translator Guy: summary of the research and architecture chat (2026-12-02 to 2026-12-03)

A compact replacement for the 1.4 MB chat export, to continue the work in another Claude account or session.
To resume: in a clone of the repo run `git pull` (this file is `handoff/Translator-Guy-Chat-Summary.md`),
start Claude Code there and say "Read handoff/Translator-Guy-Chat-Summary.md and continue from Open tasks".
Without the repo copy, attach this file instead.

- Repo: https://github.com/Mitovoid-AI/translator-guy (public, no license yet, branch `main`, head before
  hand-off [`d0e7dfe`](https://github.com/Mitovoid-AI/translator-guy/commit/d0e7dfe))
- Current README: [README.md](https://github.com/Mitovoid-AI/translator-guy/blob/main/README.md) (only the
  title so far)
- Status: **research and architecture discussion only. No code and no README content written.** The user's
  rules forbid writing files until they explicitly say "write it" or "go ahead".

## 1. The goal

The user's words, paraphrased: "I only know Hindi, the interviewer on Google Meet only knows English. Build a
medium (software, app or Chrome extension) that translates our **live voices**. Not chat. When I speak, they
hear my voice in their language; when they speak, I hear it in Hindi. No text on screen, a dropdown for
languages, very low latency, real time." They asked to build on a popular existing repo (1k–2k+ stars) if one
exists, and wanted the README and architecture explained **before** anything is built.

Later questions in the chat:
- Is the pipeline speech → text → speech, with two pipelines running separately?
- What if the other person also has the extension?
- Can it run **free** (free tiers or open source) for 1–2 hrs/day?

## 2. Timeline

| Commit | What it did |
|---|---|
| [`d0e7dfe`](https://github.com/Mitovoid-AI/translator-guy/commit/d0e7dfe) | Initial commit by the user: a README with only the title `# translator-guy` |
| (this hand-off) | Adds `handoff/` with this summary and the hand-off note. No project code |

## 3. Research: does it already exist?

Yes, in three forms.

| What | Status (Dec 2026) | Notes |
|---|---|---|
| Google Meet built-in speech translation | 63 languages with auto-detect since 22 Oct 2026, runs on Gemini 3.5 Live Translate ([announcement](https://workspaceupdates.googleblog.com/2026/10/real-time-speech-translation-in-google-Meet-expands-to-63-languages-with-automatic-language-detection.html)) | Hindi in the 63 **not confirmed**. Which paid Workspace plans include it is also unknown |
| Chrome extensions: MeetVoice, Mashmelo, Loquora, Sokuji | On the Chrome Web Store | MeetVoice claims two-way voice on Meet but needs a desktop app. Claims come from store listings and are untested |
| **Sokuji** (open source) | [kizuna-ai-lab/sokuji](https://github.com/kizuna-ai-lab/sokuji), about 1,537 stars, **AGPL-3.0**, TypeScript, active | Two-way speech translation, a virtual mic, a Chrome/Edge extension and an Electron desktop app. Providers: OpenAI, Gemini, Palabra, Soniox (two-way mode), Doubao, local WASM/WebGPU inference |

Other repos checked and rejected (too small, or text-only output): LiveLingo (7 stars), PolyTalk (79, AGPL),
my-translator (1.3k, text overlays only), WhisperLiveKit (11k, speech-to-text only),
pipecat/livekit-agents (large frameworks for voice agents, not translators; possible building blocks).

## 4. Research: translation engines

| | Gemini 3.5 Live Translate | OpenAI gpt-realtime-translate |
|---|---|---|
| Type | Direct speech-to-speech | Direct speech-to-speech |
| Languages | 70+, including Hindi, Bengali, Gujarati, Kannada, Malayalam, Marathi, Punjabi, Tamil, Telugu, Urdu | 70+ input, 13 output, including Hindi |
| Price | about $0.0368/min (25 tokens per second of audio); **free tier exists** | $0.034/min |
| Voice | Tries to replicate the speaker; docs say it "can be inconsistent" | Follows the speaker's tone and pitch; no voice selection |
| Direction | One target language per session, source auto-detected | One target language per session |
| Browser access | Ephemeral tokens (likely usable from a browser) | WebRTC with a short-lived client secret |
| Docs | [live-translate guide](https://ai.google.dev/gemini-api/docs/live-api/live-translate) | [realtime-translation guide](https://developers.openai.com/api/docs/guides/realtime-translation), [model](https://developers.openai.com/api/docs/models/gpt-realtime-translate) |

- **No latency numbers** are published by either vendor.
- Hindi→English has a built-in delay of about 1 s or more, because the Hindi verb comes last (subject-object-
  verb order) and the translator must wait for it.
- **Not usable commercially:** Meta SeamlessStreaming is CC-BY-NC-4.0
  ([card](https://huggingface.co/facebook/seamless-streaming)), and Kyutai Hibiki-Zero is CC BY-NC-SA with no
  Hindi.

## 5. Architecture discussed

### Two independent pipelines (user's idea, confirmed)

```
Pipeline 1 (you -> them):  your mic        -> translate -> fake mic into Meet -> they hear English
Pipeline 2 (them -> you):  Meet tab audio  -> translate -> your headphones    -> you hear Hindi
```

- Both run at once, so two people talking simultaneously is fine.
- The real overlap problem: several remote speakers talking over each other arrive in pipeline 2 as one mixed
  stream, and it comes out garbled.
- Headphones are required, or the translated audio echoes back into the mic.
- In a Chrome extension:
  - Pipeline 1 overrides the page's `getUserMedia` so Meet receives a fake microphone carrying the translated
    audio. Fragile: it can break when Meet updates.
  - Pipeline 2 uses `chrome.tabCapture` plus an offscreen document (Chrome 116+), per the
    [Chrome capture docs](https://developer.chrome.com/docs/extensions/mv3/screen_capture).

### Inside each pipeline: two designs (not decided)

- **Cascade:** speech-to-text → text translation → text-to-speech. You pick the best model per stage
  (for example Sarvam for Hindi, ElevenLabs voice cloning so the voice really sounds like the user),
  subtitles come for free, and each stage can be debugged. The lag adds up to about 1.5–3 s (my estimate),
  and tone is lost.
- **Direct speech-to-speech** (Gemini or OpenAI above): one API, lower lag, keeps tone. It's a black box and
  voice copying is approximate.
- Recommendation: put the engine behind a swappable interface and measure both on real Hindi↔English speech.

### When both people have the extension (proposal, not approved)

- Without coordination, each extension re-translates the other's output (wasted cost, extra lag, stacking
  errors).
- **Mode A (outgoing only):** each person translates only their own clean mic audio. Best quality, half the
  cost. Breaks in groups with mixed languages, since only one language can go into the meeting.
- **Mode B (incoming only):** each listener translates what they hear into their own language. Works for
  groups, slightly lower quality.
- **Detection:** a manual "partner has it" toggle first; later, automatic discovery through a backend keyed by
  a hashed meeting URL.
- Recommendation: Mode A for 1-to-1, Mode B for mixed-language groups, manual toggle in v1.

### Approaches to building it (user has not picked)

| | Upside | Downside |
|---|---|---|
| A. Fork Sokuji | Already works | AGPL forces open-sourcing, even as a hosted service; large codebase |
| **B. Own slim Chrome extension** (recommended), Sokuji as reference only | Own license, small | Must build the audio plumbing; web meetings only |
| C. Desktop app with a virtual audio driver | Works with any calling app | Drivers, installers, code signing |
| D. Use Meet's built-in feature or Sokuji as is | No build | No product |

### Proposed build order (for B)

1. Plain web page, mic → translate → speaker, to measure lag and Hindi quality.
2. Incoming direction in the extension.
3. Outgoing direction with the fake mic.
4. Language picker and controls.
5. Small token backend, so API keys never sit in the extension (not needed for personal use with the user's
   own keys).

## 6. Free-tier research (1–2 hrs/day, personal use)

- **Local inference is ruled out on the user's laptop** (i3-1115G4, 7.8 GB RAM, Intel UHD, no NVIDIA GPU).
- **Volume:** 30–60 hrs of calls a month with two directions; sending audio only while someone speaks roughly
  halves usage. Paid Gemini or OpenAI would cost roughly $60–130/month (my estimate).

| Option | Upside | Downside |
|---|---|---|
| **1. Gemini Live Translate free tier** (recommended primary) | Best quality and lag; Indian languages; no server | Preview model; free limits unpublished ([rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)); sessions cap at about 10 min ([limits](https://firebase.google.com/docs/ai-logic/live-api/limits-and-specs)), so the app must reconnect; Google may use free-tier audio to improve its products (privacy for interviews) |
| **2. Free cascade** (recommended fallback) | All free; any piece is replaceable | Browser silence detection → Groq Whisper ([limits](https://console.groq.com/docs/rate-limits): about 2,000 requests/day, daily audio cap unconfirmed) → free LLM translation → Edge TTS (unofficial, can break, may need a tiny proxy). 2–3 s lag, stock voice |
| 3. Open source on a free server (Oracle Always Free ARM) | No quotas, private | Speech-to-text → [IndicTrans2](https://huggingface.co/ai4bharat/indictrans2-en-indic-1B) (MIT) → open Hindi voice model. CPU only, 2–4 s lag, heavy setup; Oracle free tier unverified for 2026 |
| 4. Azure / Sarvam / Cloudflare free tiers | — | Too small: Azure gives 5 hrs/month ([pricing](https://azure.microsoft.com/en-us/pricing/details/speech/)); Sarvam's credit covers about 3 hrs total ([pricing](https://sarvam.ai/api-pricing)) |

Recommended free architecture (not approved):

```
Chrome extension, no backend for personal use
  Your voice out:  mic -> silence filter -> Engine -> fake mic -> Meet
  Their voice in:  Meet tab audio -> silence filter -> Engine -> headphones
  Engine (swappable): primary Gemini Live Translate (free) -> fallback Groq Whisper -> free LLM -> Edge TTS
  Popup: my language, their language, on/off, user's own free API keys stored locally
```

Free tiers don't scale to a SaaS with many users. A product would need paid APIs or the user's own servers
later.

## 7. Decisions the user made

None final yet. Stated preferences:
- Voice in, voice out. Text on screen is not the goal; text inside a cascade is fine.
- Prefers free tiers or open source for personal use at 1–2 hrs/day.
- Wanted research and architecture first, before any code or README.

## 8. Open tasks (none started; waiting on the user)

1. **Approach:** A / B / C / D (recommended B).
2. **Free setup:** Gemini free tier with a free cascade fallback (recommended) / fully open source on a free
   server.
3. **Priority:** sounding like yourself (cascade plus voice cloning) or lowest lag (direct).
4. **Both-have-extension mode for v1:** Mode A (1-to-1) or Mode B (groups).
5. **Write README.md and an architecture doc** (and AGENTS.md) in the repo, only after the choices above and
   an explicit "write it".
6. **Build step 1:** a test page measuring real Hindi↔English lag and quality, and the actual free-tier limits
   for Gemini's live-translate model and Groq.
7. **Re-verify** before building: is Hindi in Google Meet's 63 speech-translation languages? Are Sokuji's
   virtual-mic internals reusable as reference (its code was not read)?

## 9. Warnings and working rules

- **Public repo:** everything in `handoff/` is publicly readable. Never put API keys here; the user's keys stay
  in local extension storage.
- **AGPL:** copying Sokuji code into the project makes the whole project AGPL. Read it for ideas only, unless
  the user picks approach A.
- **User's rules (from their global instructions):**
  - TODO list first, with self-verifiable goals.
  - No files written during discussion; write only on an explicit go-ahead.
  - Never implement an unapproved feature, even one that seems needed; propose it with pros and cons, then ask.
  - When there's a tradeoff, show options (name / upside / downside / fits-when) and let the user choose.
  - Edit, don't rewrite.
  - Keep AGENTS.md in sync on architecture changes.
  - Delete temp files when done.
  - Confirm before anything destructive.
  - Be brutally honest, with no fluff.

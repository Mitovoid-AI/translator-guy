# Translator Guy: hand-off note

Written 2026-12-03, to pick this work up in another Claude account or session. The full chat is in
`transcript.jsonl` in the zip on the original machine (never in the repo); the detailed version is
`Translator-Guy-Chat-Summary.md`.

To resume: in a clone of the repo run `git pull` (this note is `handoff/HANDOFF-Translator-Guy.md`), start
Claude Code there and say: "Read handoff/Translator-Guy-Chat-Summary.md and continue from Open tasks."
Without the repo copy, attach this file instead.

## What the project is

A tool (Chrome extension first) that translates **live voices** on video calls (Google Meet first). Example:
the user speaks Hindi, the other side hears English; the other side speaks English, the user hears Hindi. Voice
in, voice out, no chat window, with a dropdown to pick languages, and as little lag as possible. So far this is
research and architecture only. **No code exists yet.**

- Repo: https://github.com/Mitovoid-AI/translator-guy (public, branch `main`; before this hand-off it held
  only a one-line README from `d0e7dfe`)
- Local folder on the original machine: `Z:\TO DO\codes\saas\translate` (empty, not cloned yet)

## What is done

- Researched existing products: the idea already exists. Google Meet's built-in speech translation covers 63
  languages (Hindi not confirmed). Chrome extensions exist: MeetVoice, Mashmelo, Loquora and Sokuji.
- Found the only open-source project with 1k+ stars that does this: **Sokuji** (kizuna-ai-lab/sokuji, about
  1.5k stars, AGPL-3.0).
- Compared the engines: Gemini 3.5 Live Translate and OpenAI gpt-realtime-translate (both support Hindi, both
  about $0.035 per minute per direction), against a cascade of speech-to-text, then translation, then
  text-to-speech.
- Designed the core idea: two independent pipelines, mic → Meet (through a fake microphone) and Meet tab
  audio → headphones.
- Designed what happens when both people have the extension (Mode A: each translates only their outgoing
  voice; Mode B: each translates only what they hear).
- Researched free options for 1–2 hrs/day. Running locally isn't viable on this laptop (i3-1115G4, 8 GB RAM,
  no GPU).

## Open tasks (none started; all waiting on the user)

1. **Pick the approach:** fork Sokuji (A) / own slim extension (B, recommended) / desktop virtual-mic app (C) /
   don't build (D).
2. **Pick the free setup:** Gemini free tier with a free fallback chain (recommended) / fully open source on a
   free server.
3. **Pick the priority:** sounding like yourself (cascade plus voice cloning) or lowest lag (direct
   speech-to-speech).
4. **Pick the mode for when both people have the extension:** Mode A for 1-to-1 calls, or Mode B for group
   calls.
5. **Write the README and architecture doc** in the repo, only after the user picks and says "write it".
6. **Build step 1:** a plain web page doing mic → translate → speaker, to measure real Hindi↔English lag
   before any extension work.

## Things to know before touching anything

- No secrets in this project yet. Any API keys the user supplies (Gemini, Groq) go in local storage only and
  are never committed.
- Facts to re-check before building: Gemini's free-tier limits for the live-translate preview model, Groq's
  daily audio cap, and whether Hindi is in Google Meet's 63 languages.
- User's working rules: TODO list first. No files written during discussion; write only on an explicit "write
  it" or "go ahead". Never add a feature without an explicit yes. Present options when there's a tradeoff and
  let the user choose. Edit, don't rewrite. Keep AGENTS.md in sync on architecture changes. Clean up temp
  files. No fluff.

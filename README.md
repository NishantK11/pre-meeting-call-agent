# Pre-Meeting Client Call Agent

> An AI voice agent that phones clients before a scheduled meeting to confirm attendance, collect agenda points and reschedule if needed.

**Status:** 🚧 Building in public (started Dec 2026). This README is the design. Code is added as each roadmap item works.

> **Background:** I built the first version of this agent during a Tech Innovation initiative at work. This repository is an independent rebuild from scratch — no company code, credentials or client data.

---

## The problem

Client meetings get missed or start unprepared. Someone on the team usually calls or messages each client the day before — repetitive work that often gets skipped when the team is busy.

## My approach

- **Calendar-driven.** A scheduler reads upcoming meetings and triggers a call a set time before each one (for example, 24 hours).
- **Short, scripted goal, natural conversation.** The agent has exactly three jobs: confirm, collect agenda points, reschedule if needed. Anything else → "I'll ask the team to call you back."
- **No-answer handling.** If the client doesn't pick up or a voicemail answers, the agent sends a short SMS/WhatsApp reminder instead.
- **Written summary.** After the call, the agenda points and outcome are added to the calendar event and sent to the meeting owner.
- **Consent and courtesy.** The agent says it is an automated assistant at the start, and calls only within business hours.

## How it will work

```mermaid
flowchart LR
    C[Google Calendar] --> S[Scheduler]
    S -->|outbound call| T[Twilio Voice]
    T <-->|media stream| P[Pipecat pipeline]
    P --> STT[Speech-to-text]
    STT --> LLM[LLM + tools]
    LLM --> TTS[Text-to-speech]
    TTS --> P
    LLM -->|reschedule| C
    LLM --> N[Summary to meeting owner]
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Pipecat for the voice pipeline | Open-source, handles streaming STT → LLM → TTS and interruptions | More setup than a hosted voice platform |
| Speech provider chosen by testing on Indian-English accents | Accuracy on real client accents matters more than benchmarks | Provider choice affects latency and cost |
| Tools for reschedule, not free text | The model can't book an invalid slot | More code |
| Max call length + max 2 retries | Controls cost and avoids annoying clients | Some calls end without an answer |

## Tech stack (planned)

Python 3.11 · Pipecat · Twilio Voice · Deepgram (STT) · ElevenLabs or Cartesia (TTS) · OpenAI/Claude API · Google Calendar API

## Planned structure

```
pre-meeting-call-agent/
├── agent/
│   ├── pipeline.py       # Pipecat pipeline
│   ├── prompts.py        # call script + language rules
│   ├── tools.py          # confirm / reschedule / note agenda
│   └── summary.py
├── scheduler/            # finds meetings, places calls
├── server.py             # Twilio webhook + media stream
└── tests/
```

## Roadmap

- [ ] Outbound call via Twilio connected to a Pipecat pipeline
- [ ] Confirm-attendance flow
- [ ] Agenda collection + summary written to the calendar event
- [ ] Reschedule tool with availability check
- [ ] No-answer / voicemail handling with SMS fallback
- [ ] Scheduler, business-hours rule, retry limit
- [ ] Evaluated with [agent-eval-suite](https://github.com/NishantK11/agent-eval-suite)

## Author

Nishant — SEO / GEO & AI Search Strategist, building AI agents and automations.

## License

MIT — see [LICENSE](LICENSE).

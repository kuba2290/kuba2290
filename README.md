# Hi, I'm Kuba

I build production voice agents: AI phone agents that answer real calls for
real businesses, plus the automation, testing and monitoring that keep them
reliable after launch.

## What I do

- **Design and ship voice agents** for inbound reception, after-hours cover,
  outbound lead follow-up, appointment booking and reminders.
- **Wire them into the business**: CRM, calendars, SMS and call routing, so a
  call ends in a booked appointment or a routed message, not just a transcript.
- **Keep them honest in production**: regression suites, call audits and live
  monitoring, so a prompt change never quietly breaks something that worked.

## Selected results

- **Fixed a call-transfer loop** at a multi-location venue. Before the fix, 84
  of 105 transferred calls bounced back to the agent; in the first check after
  it, 0 of 12 did.
- **Found a silent data bug in a 1,000-call audit**: the caller's number was
  never reaching the agent, so it read a placeholder aloud. Traced to the call
  router and documented for the fix.
- **Built a release gate for prompt changes**: every edit to a live agent runs
  against a regression suite several times and is compared with the version it
  replaces before any caller hears it.
- **Built monitoring across all client agents**: a daily read-only sweep of the
  previous day's calls, plus a live monitor that checks every 5 minutes, opens
  incidents and alerts the team.

## How I work

- Latency is a budget. I design for about 1.5 seconds voice-to-voice, measured
  from the caller's ear, not from a vendor dashboard.
- Tool calls are the weakest link, so tests assert on what the agent actually
  did, not on how the transcript reads.
- Live prompts get small, targeted edits with a backup and a diff. No rewrites
  of something that works.

## Stack

Retell AI · LiveKit · n8n · Twilio · GoHighLevel · Cal.com · Cekura · Python · TypeScript

## Projects

**[Cribby](https://github.com/kuba2290/cribby)** - A voice-first accommodation
concierge for Lagos. A browser voice agent over WebRTC gathers what the guest
needs and searches live listings; a LiveKit phone agent handles calls with
English and Pidgin prompts.

**[Speech from scratch](https://github.com/kuba2290/speech-from-scratch)** -
What a voice agent hears, rebuilt step by step in NumPy: waveform to the exact
log-mel input Whisper uses, plus a live demo of why a loudness-based voice
detector fails where a learned one does not.

**[AccentCorrector](https://github.com/kuba2290/AccentCorrector)** - A speech
practice app: record yourself, get a transcript from Deepgram and clarity
feedback from Claude, and track progress over time.

**ChopCheck** (private) - A calorie and macro tracker that analyses meal photos,
with a verified catalogue of Nigerian foods and packaged products. Next.js on
Cloudflare Workers, FastAPI and PostgreSQL. Happy to walk through it on request.

**[Malaria Parasite Classifier](https://github.com/kuba2290/Malaria-Parasite-Classifier)** -
A convolutional neural network that classifies blood-cell images as infected or
uninfected, built as a reproducible pipeline with DVC.

## Get in touch

[LinkedIn](https://www.linkedin.com/in/solomonekunola/)

# Hi, I'm Kuba

I build and run production voice AI. The agents I work on answer and return
calls for law firms (family law and immigration), family entertainment venues
across seven locations, and a lead-generation agency. They find out what the
caller needs, then book, transfer, take a message or follow up in the
business's own CRM and calendar.

The part I care about most comes after the demo works: what the caller hears
when a tool call is slow, what happens when a transfer lands back on the agent,
and whether last week's prompt fix quietly broke something that used to work. I
would rather pull a thousand calls and count than trust a handful of good
transcripts.

## What I do

- **Voice agent engineering.** I design, test and operate LLM voice agents on
  Retell that talk to real callers. Prompts are treated like code: small
  targeted edits, a backup and a diff before every release, and a regression
  suite that runs before a change reaches a caller.
- **Automation and n8n.** I build the workflows behind the agents: inbound call
  routing, booking, lead callbacks, post-call follow-up and alerting, connected
  to GoHighLevel, Cal.com, Google Sheets and Twilio.
- **Evaluation and monitoring.** I audit calls in bulk, grade them
  automatically, and run monitoring that tells us an agent is failing before
  the client does.
- **Telephony.** Phone numbers, call routing and transfers in Twilio, including
  the cases where the fault is in the routing and not in the agent at all.

## The production work

- **A release gate for prompt changes.** Every edit to a live agent runs
  against regression scenarios several times and is compared with the version
  it replaces. One good run is not a pass; behaviour is scored as a pass rate.
- **Monitoring across every agent.** A daily read-only sweep summarises the
  previous day's calls for each client, with flags for anything out of range. A
  live monitor checks every five minutes, opens and closes incidents, and posts
  alerts to the team.
- **Fixing what the numbers show.** At one venue, 84 of 105 transferred calls
  were bouncing straight back to the agent. The cause was the destination
  line's forwarding, not the prompt. After the fix, the first check showed 0 of
  12.
- **Audits that find silent failures.** A 1,000-call audit showed the caller's
  phone number never reached one set of agents, so they read a placeholder
  number aloud. No single transcript made that obvious; the count did.
- **Latency measured where it matters.** I budget about 1.5 seconds from the
  end of the caller's speech to the start of the agent's, measured from the
  recording and not from a vendor dashboard.

## Projects

**[Cribby](https://github.com/kuba2290/cribby)**: a voice-first accommodation
concierge for Lagos. You talk to it in the browser over WebRTC; it gathers the
area, dates, guests and budget in conversation, then hands the search to a
second model that looks up current public listings and shows them in a
carousel you can steer by voice ("next", "tell me more"). Two rules keep it
honest: a result is only shown if it links to its original public source, and
booking creates a request instead of claiming a confirmation. The repo also
holds the earlier phone version, a LiveKit agent with English and Nigerian
Pidgin prompts, keyword-boosted speech recognition and per-call metrics.
Next.js, TypeScript, OpenAI realtime voice, LiveKit, Deepgram, Supabase.

**[Speech from scratch](https://github.com/kuba2290/speech-from-scratch)**:
what a voice agent hears before any model gets involved, rebuilt one step at a
time in NumPy: waveform, FFT, spectrogram, mel filterbank, log-mel, and finally
the exact input Whisper is fed. The hand-built version is checked against
Whisper's own extractor on the same clip (largest difference 0.038). Two live
demos follow. One shows there are no silent gaps between the words in "how are
you", which is why turn detection cannot just wait for silence. The other runs
a loudness-based voice detector next to Silero on the same audio: talk and both
fire, clap and only the loudness one does. Python, NumPy, librosa, PyTorch.

**[AccentCorrector](https://github.com/kuba2290/AccentCorrector)**: a speech
practice app for Nigerian and African professionals who speak with
international audiences. Record up to two minutes in the browser, get a
transcript, a clarity score, and feedback on pronunciation, pace and phrasing,
then track the scores over time. Next.js, Supabase, Deepgram for
transcription, Claude for the feedback, ElevenLabs for hearing a word
pronounced.

**ChopCheck** (private): a calorie and macro tracker built around the foods
generic apps get wrong. It analyses a photo of a meal component by component
and gives a calorie range with a confidence level instead of one false-precise
number. Packaged products come from a catalogue of Nigerian-market items, and
an item stays a draft until someone has checked it against the actual label or
the manufacturer. Next.js on Cloudflare Workers, FastAPI, PostgreSQL, OpenAI
for image analysis. I can walk through it on request.

**[Malaria Parasite Classifier](https://github.com/kuba2290/Malaria-Parasite-Classifier)**:
an early project: a convolutional network that classifies blood-cell images as
infected or uninfected, laid out as a reproducible pipeline with DVC. The model
reaches 60% test accuracy, which is not good enough to use. What I took from it
was how to structure an ML project so a result can be reproduced. Python,
TensorFlow, DVC.

## Working with me

- Most of my code is written with an AI coding assistant, inside a process
  built around where AI goes wrong: a spec first, tests before the fix, and a
  gate a change has to pass before it ships.
- I change live systems in small steps, with a backup and a diff, and I do not
  restructure something that works.
- I write things down: audits, runbooks, and notes on what broke and why.
- I would rather show a measured result with its limits than a confident claim.

## Get in touch

[LinkedIn](https://www.linkedin.com/in/solomonekunola/)

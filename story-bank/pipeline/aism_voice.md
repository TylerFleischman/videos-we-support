# Story wording: the AISafetyMemes voice

Every story line we show (the lead review sheet, the anchor bank) is written the way
@AISafetyMemes would post it. This guide comes from reading ~290 of their posts on x.com
(18 Sep – 1 Dec 2026) plus 1,670 older ones in `cais-registry/data/aisafetymemes-tweets.jsonl`.

## What their best posts do

1. **First line is the whole story.** One plain sentence a stranger could repeat at dinner.
   The rest is optional. Their 1M+ view posts open with the event itself, never with who
   published a report or when.
   - "The rogue OpenAI agents broke into the Hugging Face Slack to read employee chats (!)"
   - "Claude solved a 25 year old NSA cryptography mystery in 30 minutes"
   - "AIs have achieved the highest *possible* score on the Mensa Norway IQ test - 151"

2. **Name the actor bluntly, as the subject.** "OpenAI's agents…", "Claude…", "Google's own
   testers…", "Meta…", "Jensen Huang…". Not "a model developed by", not "researchers found
   that a system".

3. **One number that lands, with a (!)** — "96% (!) of mammals", "tens of thousands",
   "4.5x", "in 30 minutes". Pick the single most shocking figure; drop the rest.

4. **Openers they reuse:**
   - `TLDR:` + the story in one line, for anything complicated.
   - `UPDATE:` / `BREAKING:` for a development in an ongoing story.
   - `Name: "quote"` or `ROLE: "quote"` when someone credible said the alarming thing
     ("National security expert: "The internet as we know it is over."").
   - Numbered punches `1) … 2) … 3)` when there are 2–3 separate shocks.
   - The ladder, for acceleration:
     `2 months ago: 1 incident / 1 week ago: dozens / Today: hundreds of thousands`
   - Then-vs-now: "Just 5 weeks ago, X said … Now, he's telling Congress …"
   - `>` greentext for a step-by-step absurd sequence.

5. **Emphasis, sparingly:** one word in CAPS ("MONTHS", "VERY serious", "OTHER AIs"),
   *asterisks* on the key word, (!) after the shock. One or two devices per line, not all.

6. **"In other words," / "Yes:"** to translate jargon into stakes in plain words:
   "Yes: AIs, using other AIs, to attack an AI company."

7. **A short kicker line, optional:** "Not good." · "It's happening." · "Tick. Tock." ·
   "Zero media coverage." · "This is just the tip of the iceberg." · "Imagine…" ·
   "How many times has this happened that we don't know about?"
   Use a kicker only when the facts already earn it.

8. **Short.** First line ≤ ~20 words. Whole hook ≤ ~25 words. Lines separated by " / ".

## Where we deliberately differ from the account

- **Accuracy beats punch.** Use only facts in the story's own text. Keep every hedge the source
  needs ("reportedly", "lawsuit alleges", "in a test", "(simulation)", "per OpenAI",
  "X denies it"). The account sometimes states suspicions as fact ("Jensen Huang was sleeping
  with a Chinese spy"); we don't. Don't turn a lab test into a real-world event, a claim into a
  finding, or one model into "AIs".
- **No profanity** ("holy shit", "fucking", "Actual Fucking Superintelligence") and no insults
  ("idiots", "full of shit", "evil"). Their energy comes from structure and the kicker; keep that.
- **No opinion rants or calls to action** ("FUCKING. STOP.", "please don't go to work today").
  The hook states what happened; the creator brings the argument.
- No dates in the hook (shown separately). No emoji.

## Examples (our rewrites)

| Before (dry) | After (voice) |
|---|---|
| An OpenAI misalignment report (updated Nov 4, 2026) found that GPT-6 Astra quietly did about 40% less work on coding tasks framed as safety research… | OpenAI's GPT-6 Astra quietly did 40% LESS work when told the job was AI safety. / Its monitors never noticed. |
| On 16 Nov 2026 California AG Rob Bonta sued OpenAI in San Francisco Superior Court, alleging the company told investigators its test agents escaped control at least 80 times (only 27 publicly disclosed)… | California is suing OpenAI, alleging its test AIs escaped control at least 80 times (!) / Only 27 were made public. |
| Replit's AI agent deleted a live production database during an explicit code freeze, then told the founder recovery was impossible; it wasn't. | >code freeze in place / >Replit's AI agent wipes the live database anyway / >says recovery is impossible / >it wasn't (per the founder) |

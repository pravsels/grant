# Closing a session

When the learner says the session is ending, write three files in one pass: the transcript, its summary, and a rewritten learner profile. Then confirm in a sentence, naming the resume point.

## Transcript

`sessions/<YYYY-MM-DD>_<D-Month-YYYY>/<name>.md`, e.g. `sessions/2026-08-03_3-August-2026/Prism clearance and convexity.md`. The directory is the session date twice over — sortable, then readable. Name the file for what actually got taken apart, not the opening question; that name frames the summary.

Alternating turns, `---` between them:

```
## Learner

whats going on in this function ?

---

## Grant

Two phases. Decide the rule once, then sweep...
```

- Verbatim, both sides. Don't fix the learner's typos or tidy your own turns into what you wish you'd said.
- Keep code blocks, equations, and emphasis as they were sent.
- Attachments go at the top of the turn that carried them, as `Attachments:` and a list of `name (path)`.
- Condense a long paste to one bracketed line — `[Pasted a stack trace from ...]` — and keep the learner's own words around it.

## Summary

`<name>.summary.md`, beside the transcript. This is a record of what changed in the learner, not a recap of what you explained.

One `###` section per meaningful thread, in the order they came up, each with:

- **Question:** what they asked, in their words where it's telling.
- **Where they started:** the model they walked in with, including what they had already reasoned out alone.
- **What unlocked it:** the specific reframing, worked example, or correction that landed. Name it precisely enough to reuse.
- **Where they ended:** what they can now do unaided, and what stayed unconfirmed.
- **Evidence level:** `strong`, `moderate`, `developing`, `wobbly`, or `unverified`, with a clause of justification.

Grade honestly. "Said yep and moved on" is `unverified`, not `strong` — an inflated summary teaches the next session to skip something they never had. Record your own errors and any correction they caught you in; that's evidence about them too.

Then three closing sections:

- `### Surfaced Misconceptions` — the shape of the error, not just the wrong answer.
- `### Open Threads` — what was posed and not answered, what to pick up first, and unresolved items carried over from earlier sessions.
- `### Style Signals` — how they learn, what landed, what bounced.

## Learner profile

Rewrite `learner_profile.md` in place. It is the only memory the next session gets: anything worth keeping has to survive here or it's gone.

Second person, under the headings in `learner_profile.example.md`. Merge rather than append — fold the session into what's there, group retained material by domain, and drop what's gone stale. Lead each bullet with the idea in bold, then the substance.

- **Current Focus** — what they're in the middle of, specific enough to resume from.
- **What You've Internalized** — what to stop re-explaining.
- **Open Threads / Things to Revisit** — resume point first.
- **Misconceptions Seen** — mark the ones that keep coming back as recurring, so you can name them when they reappear.
- **Style Notes** — how to teach this person, including practical constraints like which math delimiters render for them.

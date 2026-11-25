---
name: council
description: >-
  Andrej Karpathy's LLM Council as an agent skill — multi-model deliberation
  where several independent members answer a hard question in isolation,
  peer-review each other's answers anonymously, and a chairman synthesizes one
  final answer. Use only when the user asks for it: a council, panel, jury,
  second opinion, ensemble, "ask several models", "debate this", or /council.
  Suited to judgment calls where one answer should not be trusted alone —
  architecture and technology choices, tricky debugging, trade-off decisions,
  research questions, review of prose or arguments.
license: MIT
---

# Council

Three stages. No external services, no scripts, no API keys — council members are subagents.

```
Question
  └─ Stage 1  First opinions   → N independent answers, spawned in parallel, no cross-talk
  └─ Stage 2  Peer review      → each member ranks the ANONYMIZED answers
  └─ Stage 3  Chairman         → you synthesize one final answer
```

Three rules carry the whole protocol. Break any of them and the council is worse than a
single answer, not better:

- **Stage 1 members must not see each other's work,** and must not be told a review stage is
  coming. Correlated answers make the review meaningless — you get consensus manufactured by
  contamination — and members who know they'll be graded write for the grader.
- **Anonymity holds through Stage 3.** Reviewers rank `Response A`, `Response B`, …; you
  synthesize from the same labels. A reviewer who knows which answer is its own, or which
  came from the strongest seat, ranks the label instead of the content — and so does a
  chairman. Restore the identities only in the report to the user.
- **At least one seat must be free to attack the question itself.** A bench of subagents
  inherits your context and the user's framing, so its default failure is four polite
  agreements. Someone has to be told to go after the premise.

## Sizing the bench

Three or four members. Two cannot produce a meaningful ranking; five or more mostly buys
tokens and latency. Stage 1 and Stage 2 are one agent per member each, so a bench of four
costs eight subagents plus your own synthesis.

Diversity is what makes the bench worth its cost, and it comes from the **seat**, not the
question — every member gets the same question, verbatim. Give each seat a distinct lens,
chosen for the question at hand. Some that work:

| Question type | Seats |
|---|---|
| Architecture / technology choice | first-principles correctness · operational risk · simplest thing that works · is this the right problem to solve |
| Debugging | most-likely cause · what the evidence actually proves · what we haven't ruled out · is the reported symptom even the bug |
| Trade-off or strategy call | strongest case for · strongest case against · what breaks in the worst case · what the question assumes without saying |
| Prose, docs, arguments | does the argument hold · what a hostile reader attacks · what's missing · who this is actually for |

Each set ends with a seat that goes after the framing rather than the question — keep that
slot filled when you build your own.

Where the harness exposes model or agent-type selection, vary that across seats too —
different models fail differently, which is exactly the diversity you want. If it doesn't,
lenses alone are enough.

## Stage 1 — first opinions

Spawn all members **in a single message** so they run concurrently. Each gets: the user's
question verbatim, one line naming its seat, and nothing about the other members.

```
You are a member of a council answering a question independently.
Your seat: <lens — e.g. operational risk>.

Answer the question below directly and completely. Commit to a position; state your
reasoning and your main uncertainty. Do not hedge into a survey of options.

If the question rests on a false or unexamined premise, say so first, then answer.
Length is not credit — say what you have and stop.

Question: {question}
```

If the question is about the user's codebase, say so and let members read files. Independent
investigation is the point — do not pre-digest the code for them, or you have replaced four
opinions with one.

## Stage 2 — anonymized peer review

Label the Stage-1 answers `Response A`, `Response B`, … and keep the label→seat map to
yourself. Send every member the *same* review prompt, including the author of each answer —
it does not know which one is its own.

```
You are evaluating different responses to the following question:

Question: {question}

Here are the responses from different council members (anonymized):

Response A:
{answer}

Response B:
{answer}

Your task:
1. First, evaluate each response individually. For each response, explain what it does well
   and what it does poorly.
2. Then, at the very end of your response, provide a final ranking.

Rank the responses by {criteria}. Judge content only. Length, formatting, and confident
tone are not quality: a short response that is right outranks a long one that is thorough
and wrong, and a hedged response that names a real risk outranks a decisive one that
misses it. Penalize any response that accepts a false premise in the question.

IMPORTANT: Your final ranking MUST be formatted EXACTLY as follows:
- Start with the line "FINAL RANKING:" (all caps, with colon)
- Then list the responses from best to worst as a numbered list
- Each line should be: number, period, space, then ONLY the response label
  (e.g., "1. Response A")
- Do not add any other text or explanations in the ranking section

Example of the correct format for your ENTIRE response:

Response A provides good detail on X but misses Y...
Response B is accurate but lacks depth on Z...
Response C offers the most comprehensive answer...

FINAL RANKING:
1. Response C
2. Response A
3. Response B

Now provide your evaluation and ranking:
```

`{criteria}` defaults to `accuracy and insight` — but the defaults encode *a* taste, not the
user's. If the user has shown what they value (brevity, depth, caution, actionability), put
it in the criteria explicitly; a council ranking by generic "quality" will quietly rank by
its own taste instead, and its taste runs long-winded.

When parts of the answers are **checkable** — a claim about what code does, a number, a
command's behavior — tell reviewers to verify before judging: `verify factual claims where
you can; a response with a checked, correct claim outranks any amount of plausible
reasoning`. Judged against verifiable outcomes, this bench is reliable; judged on pure
taste, it is not.

**Tallying.** Read each ballot's `FINAL RANKING:` block and average each response's position
across all ballots; lower is better. A ballot you cannot read is dropped, not guessed at.
Keep the reviews' *reasoning* — it matters more than the tally, and it is what you carry
into Stage 3.

## Stage 3 — chairman synthesis

You are the Chairman. Work from the anonymized labels — the answers as `Response A`,
`Response B`, … and the full Stage-2 review text — and write the final answer yourself.
Hold to four things:

- Synthesize; don't pick a winner and paste it. The best answer usually misses something a
  lower-ranked one caught.
- Weigh the rankings as evidence about quality, not as a vote that decides the answer.
- **Name substantive disagreement explicitly** and say which side the reasoning favors and
  why. Laundering a split council into smooth consensus is the single most common way this
  protocol produces something worse than one honest answer.
- Where the council converged on something wrong or unsupported, say that too. You are not
  bound by a unanimous bench. If a load-bearing claim is checkable and no reviewer checked
  it, check it yourself before building on it.

## Known distortions

The ranking is the noisiest part of the protocol. Read it knowing how it fails:

- **It rewards style — verbosity above all.** Peer rankings track length, structure and
  confident tone more than correctness: run in practice, benches consistently rank the
  wordiest, most sprawling answer first and the tersest last, *against* the human reader's
  own judgment of the same answers. The rankings come out stable enough to look like
  measurement and biased enough not to be. The Stage-2 prompt pushes back on this; it does
  not fix it.
- **"Best" is the user's call, not the bench's.** A ranking is only as good as its criteria,
  and generic criteria default to the bench's taste. When the tally and the user's known
  preferences point different ways, say so — don't let the tally win by default.
- **Ties are real.** Averages over three or four ballots separate the top from the bottom and
  say nothing useful about the middle. Don't report a 2.3 as beating a 2.7.
- **A unanimous bench is weak evidence, not strong.** Members share your context and the
  user's framing, so agreement is partly inherited. Convergence is only informative when the
  seats had genuinely different reasons to converge — say which reasons.
- **The value is the spread, not the verdict.** What this protocol reliably produces is
  several good answers side by side and an honest map of where they part. That's the
  deliverable; the ranking is a reading aid.

## Reporting

1. **The final answer** — the bulk of the output, written as a direct answer to the user.
2. **Where the council split** — 1–3 bullets, with which way the ranking leaned. If the bench
   was unanimous, one line saying so.
3. **Ranking** — members by average position, de-anonymized here for the first time, with the
   seat named. Say plainly if the spread was too tight to mean anything.
4. Individual answers and full reviews only if asked.

Present rankings as "the council ranked", never as ground truth — they are the opinion of a
bench you assembled.

## When not to convene

Anything with a checkable answer: run the test, read the file, check the log. Four opinions
about what the code does are strictly worse than reading the code. The council is for
judgment calls — trade-offs, unfamiliar territory, questions with no oracle. It is slow and
costs several times the tokens; don't convene it for a question one pass answers well.

Never convene on your own. When a question looks like it deserves a council, answer it and
offer the council in one line.

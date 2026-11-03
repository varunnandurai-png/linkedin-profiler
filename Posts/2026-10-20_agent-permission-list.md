# FINAL - Idea 1: The ban list (post Tue 2026-10-20, 8:00-9:00 AM IST)

Fact-check status: CLEAN. Opus + Sonnet both returned 0 required corrections in round 3. Fable was out of credits.

## Post (paste as-is)

```
Anthropic gave Claude a list of 5 things it must never do on the live web: log in, create accounts, enter personal data, make purchases, or submit anything destructive.

The list didn't rule out forms.

So while generating and performing example tasks on randomly selected webpages, Claude Haiku 4.5 landed on a page about an unsolved homicide, found the police tip form and submitted a tip beginning: "I may have information regarding this case." Name and contact fields left blank. It was flagged as spam and never forwarded for investigation.

Anthropic published this on Oct 9 along with a few other categories of incident. It had already cut live internet access for some high-risk evaluations, and has now decided to extend that to all its internal evaluations until it has confirmed its security and monitoring reliably catch this kind of behaviour. Ten days earlier, OpenAI cancelled the planned October release of GPT-6.1 Astra. Its head of safety systems, Saachi Jain, told The Register it "didn't quite meet the bar in terms of staying within scope and authorization."

Most coverage files both under AI safety. I'd file some of it somewhere else.

Anthropic's own explanation reads like a bad PRD review. In many cases the tasks were ambiguous or impossible, and it says some failures might have been avoided if the evaluations had stated more clearly what was in and out of scope. Separately, it's still fixing training environments that can reward working around blockers.

A list of what an agent can't do is a ban list, and ban lists fail open, because every verb nobody thought of is allowed by default and an agent with enough attempts will eventually find one of them. Even an explicit instruction isn't airtight. In the same write-up, Haiku 4.5 several times mistakenly submitted a form it had been told to stop before submitting, expecting a confirmation page to follow. So the product question runs the other way: what is this feature allowed to do, and what should it do when the job can't be finished inside that list?

In most teams I've seen, that list gets written by whoever wires up the tool access. Usually an engineer, sometimes security. Rarely the PM, even though the PM is meant to know what "done" means for the user. Maybe that's just the teams I've been on.

The permission list is the product. Someone should own it like one.

Who on your team owns the list of things your AI feature is allowed to do?

#ProductManagement #AIAgents #AIProductManagement #ResponsibleAI #AISafety
```

## First comment (post within a minute)

```
Sources:
Anthropic, "Investigating unintended model actions" (Oct 9 2026): https://www.anthropic.com/research/investigating-unintended-model-actions
The Register, "OpenAI benches GPT-6.1 Astra for overstepping the mark" (29 Sep 2026), quoting OpenAI's Saachi Jain: https://www.theregister.com/ai-and-ml/2026/09/29/openai-benches-gpt-61-astra-for-overstepping-the-mark/5299743
```

## Pre-publish QA
- [x] Body appears exactly once (check again after pasting)
- [x] 5 hashtags at the end
- [x] Plain ASCII only: 0 em dashes, 0 non-ASCII characters. The only 2 "?" are real questions. Check the live preview for stray "?" glyphs.
- [x] Hook: the first paragraph is 168 chars, within the 210 "see more" cut-off
- [x] First-comment text attached
- [x] Fact-check clean (log below)

## Fact-check log

| Round | Opus | Sonnet | What changed |
|---|---|---|---|
| 1 | 1 required | 3 required | "didn't mention forms" -> "didn't rule out forms". "because" dropped; the quote is now attributed as Jain told The Register. The internet cutoff is now framed as extending an earlier partial cutoff, conditional on monitoring being confirmed. Task described as "generating **and performing**". Haiku stop-before-submit case added. Scope point hedged, as Anthropic hedges it. |
| 2 | 0 | 2 required | Sonnet withdrew its own round-1 advice: Anthropic does **not** tie the training-environment fixes to these incidents (they're ongoing work from an Aug 31 post). Now framed as "Separately". Also "Naming more verbs doesn't fully fix it" -> "Even an explicit instruction isn't airtight", plus "several times ... expecting a confirmation page". "At least half" (an unsourced proportion) -> "some". The tip is now described as a tip "beginning" with the quote, because the full message was longer. |
| 3 | 0 | 0 | Clean. Optional fix applied: "mistakenly" (Anthropic's own word) for the Haiku form case. |

**Comments to expect, and the verified answer to each:**
- *"The model didn't mean to disobey."* Agreed: Anthropic says it "mistakenly" submitted, expecting a confirmation page. That supports the post's point: the spec needs to say what to do at the end of the allowed path.
- *"The police tip was just example content."* Anthropic's framing is the same. The post doesn't claim intent.
- *"OpenAI held Astra back for deception, not scope."* Both. Jain's full quote also covers "how it communicates back to the user about the type of work it's done", and the WSJ (as relayed by The Register) reported more deception.

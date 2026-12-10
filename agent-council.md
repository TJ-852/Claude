---
description: Convene a council of three independent reviewer agents on the current build, synthesise their findings, and ask before building the next version
argument-hint: "[what to review, and any focus for this round]"
---

# Agent Council

A repeatable review loop for anything you are building: three independent
reviewers each judge the current build through a different lens, an
orchestrator turns their reports into one ranked plan, the owner decides
what gets built, and the next build is verified before the council
reconvenes on it.

**Target for this round:** $ARGUMENTS
(If nothing is named above, the target is the main app in the current
repository, in its latest state.)

## The loop

1. **Convene.** Start three reviewer agents in parallel, one per lens.
2. **Synthesise.** Acting as orchestrator, merge the three reports into one verdict.
3. **Ask.** Put the build scope to the owner. Do not build before they answer.
4. **Build and verify.** Implement what was approved and prove it works.
5. **Reconvene.** Run the council again on the new version, carrying the last round's scores and findings forward.

## 1. Choose three lenses

The lenses must pull in different directions, so that agreement between
them means something. Pick one row, or write your own three.

| What you are building | Lens 1 | Lens 2 | Lens 3 |
|---|---|---|---|
| Game | Fun: feel, feedback, delight | Challenge: difficulty, fairness, mastery | Reward: progression, reasons to return |
| Consumer app | First-time user: can I get value in a minute? | Daily user: speed, friction, trust | Sceptic: why would I leave or never come back? |
| Internal tool or dashboard | Does it answer the question I opened it for? | Is the data right, and can I tell? | What breaks at real volume and with real mess? |
| API, library or CLI | Newcomer following the docs | Expert pushing the edges | Maintainer reading the code |
| Landing page or pitch | Do I understand it in five seconds? | Do I believe it? | Do I act? |
| Document or spec | Is it clear? | Is it correct and complete? | Can someone act on it? |

Keep the same three lenses from round to round so scores can be compared.

## 2. Brief each reviewer

Reviewers start with no context. Each brief must stand on its own, and
must not contain your own opinion of the build: a reviewer handed a
hypothesis tends to hand it back confirmed.

Give every reviewer:

- **The lens**, in one sentence, and who they are judging on behalf of.
- **Where the build is**: exact file paths, and how to run it.
- **What it is meant to do**: the rules or requirements, stated neutrally.
- **Last round's score and findings for this lens**, if there was a round before. Ask for each finding to be marked resolved, partly resolved or still open, with evidence.
- **What changed since last round**, as a plain list.
- **Anything the owner asked this round to focus on.**

Require every reviewer to:

- Read the real code or content and run it where possible. No reviewing from a description.
- **Measure rather than opine.** Simulate, script, count or time whenever a claim can be tested. A finding backed by 10,000 simulated runs outweighs any number of impressions.
- Cite evidence for each finding: file and line, a reproduction, or a number.
- Say whether each problem is a **defect** (it does not do what it claims), a **design weakness** (it does what it claims, and that is the problem), or a **missing feature**.
- Name anything that should be **removed or simplified**, not only added.
- Give a **score out of 10** for their lens, with last round's score beside it.
- End with **at most three recommendations**, each with its expected effect and its risk.
- Stay within about 600 words, plus a pointer to any scripts or data they produced.

Reviewers do not see each other's reports and do not change the build.

## 3. Synthesise as orchestrator

Do not paste the three reports together. Produce one verdict:

- **Scores**, with the change from last round for each lens.
- **What they agree on.** A problem found independently by two or three lenses goes to the top.
- **Defects**, listed apart from everything else. These are fixes, not choices.
- **Design changes and new features**, ranked by effect on the weakest lens first.
- **Conflicts** between reviewers, stated plainly with your recommendation.
- **What to leave alone**, including findings you chose not to act on and why.
- **Whether to stop adding.** If the reviewers say the build needs tuning rather than features, say so.

Check any surprising claim against the code yourself before repeating it.
Reviewers can be confidently wrong.

## 4. Ask before building

Present the verdict, then ask the owner one question about scope, with
your recommended option first. Useful options are usually: build
everything, fixes only, fixes plus one named group, or nothing.

Ask separately about anything that changes a rule or a behaviour users
already rely on. A rule change is the owner's decision even when every
reviewer recommends it.

If the owner adds requirements of their own in the answer, they outrank
the council.

## 5. Build and verify

- Implement only what was approved.
- Verify in the real environment, not by reading the code: run it, drive it, and check the specific behaviours that changed.
- When a check fails, find out whether the build or the check is wrong before changing either.
- Report honestly: what was built, what was verified and how, what could not be verified (sound, feel, anything needing a human), and any side effects of the changes.
- Commit with a message that records the round's scores and what was built, so the history shows the reasoning.

## 6. Reconvene

Run the council on the new version with the same lenses. Pass each
reviewer last round's score and findings so the round begins by auditing
whether the fixes landed.

If the build is redesigned rather than improved, say so in the briefs and
reset the scoring scale. A score from before a redesign is not comparable.

Stop when the owner says so, or when a round's reviewers find nothing
worth building.

## Templates

### Reviewer brief

```
You are one of three independent reviewers of <build>. Your lens is <lens>:
judge it on behalf of <who>.

The build: <paths>. To run it: <command or instructions>.
What it is meant to do: <rules / requirements, neutrally stated>.
Changed since the last round: <list>.
Last round you scored it <n>/10 and found: <findings>. For each, say whether
it is resolved, partly resolved or still open, with evidence.
The owner has asked this round to consider: <focus, or "nothing specific">.

Read the actual code and run it. Measure or simulate wherever a claim can be
tested. Do not change the build.

Report in under 600 words:
1. Score out of 10 for your lens (last round: <n>), and one sentence on why.
2. Status of each earlier finding.
3. New findings, each marked defect / design weakness / missing feature, each
   with evidence (file:line, reproduction, or a number).
4. Anything that should be removed or simplified.
5. At most three recommendations, each with expected effect and risk.
Give the path of any scripts or data you produced.
```

### Orchestrator verdict

```
Round <n> on <build>: <lens 1> <score> (<change>), <lens 2> <score> (<change>),
<lens 3> <score> (<change>).

What they agree on: ...
Defects: ...
Recommended changes, ranked: ...
Conflicts: ...
Left alone, and why: ...
```

### Scope question

```
The council recommends <groups>. Which should I build as <next version>?
- Build all of it (recommended)
- Fixes only: <the defects>
- Fixes plus <one group>
- Don't build

Separately: <rule change>. Today <current behaviour>. Should it change to
<proposed>? Measured effect: <numbers>.
```

## Without subagents

If the tool you are using cannot run independent agents, run the three
reviews one after another, each in a fresh conversation with only its own
brief, and paste the three reports into a fourth conversation for the
synthesis. The independence matters more than the parallelism.

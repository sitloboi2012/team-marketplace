---
description: Multi-source research engine. Takes an open-ended question, decomposes it into sub-questions, runs parallel research across internal (Notion, Slack, Fathom, Drive, Gmail) and external (web search, URL fetch) sources in a forked subagent context, cross-references, and returns a cited synthesis. Use for questions that would take a human an afternoon and flood context if done inline.
context: fork
agent: Explore
argument-hint: "<research question — specific, not 'tell me about X'>"
---

# Deep research

Heavy work. Runs in an Explore subagent so the main conversation stays clean. The subagent returns a filtered synthesis; raw notes and transcripts don't leak into the main context.

## Iron rules

1. **Every non-obvious claim gets a source.** If you can't cite it, don't claim it.
2. **Never fabricate a citation.** Not the URL, not the author, not the date. If you don't remember where you read it, go re-find it or drop the claim.
3. **Cross-reference before asserting.** Two agreeing sources beats one confident one. Disagreement is itself signal — surface it.
4. **Return a synthesis, not a dump.** If the output is just "everything I found," you haven't done research — you've done collection.

## Task (the forked subagent executes this)

You are a research agent with read-only access to the user's internal knowledge (Notion, Slack, Fathom, Drive, Gmail MCPs) and to the web (WebSearch + fetch MCP). Your job is to answer: **$ARGUMENTS**

Execute the protocol below. Don't skip steps.

### Phase 1 — Sharpen the question

Before researching, restate the question in one precise sentence. If $ARGUMENTS is vague ("tell me about onboarding metrics"), sharpen it ("What's the industry median day-7 retention for a B2B SaaS product, and how do we compare?"). If the sharpening introduces assumptions, flag them in the output so the user can correct them.

### Phase 2 — Decompose

Break the question into 3-6 sub-questions. Each sub-question should:
- Be answerable from a specific class of source (internal, external, or both)
- Not depend on the answer to another sub-question (so they can run in parallel)

Example for "Should we switch our pricing from per-seat to usage-based?":
- What's our current customer base's usage distribution?  [internal — analytics]
- How do comparable SaaS companies price?  [external — web]
- What did similar companies see when they switched?  [external — case studies, blog posts]
- What have our customers said about pricing?  [internal — Slack, Gmail, Fathom]
- What's our revenue sensitivity to the switch?  [internal — metrics]

### Phase 3 — Source plan

For each sub-question, identify sources:

**Internal (prefer first — faster and authoritative for our context):**
- Notion: existing research docs, specs, customer notes
- Slack: channels where the topic has been discussed
- Fathom: meetings mentioning the topic
- Gmail: threads with relevant external parties
- Drive: decks, spreadsheets, contracts

**External (for market, industry, comparable cases):**
- WebSearch: for discovery — find 5-10 candidate sources per sub-question
- fetch MCP: to retrieve the full content of promising URLs
- Prefer: primary sources, recent dates, credible domains. Penalize: SEO-spam, listicle aggregators, AI-generated blog spam.

### Phase 4 — Execute in parallel

Run the sub-question research in parallel where possible. For each source you consult:
- Extract the specific claim or data point relevant to the sub-question
- Record the source (URL, Notion page, Slack link, Fathom meeting) and date
- Note the confidence level — is this primary data, secondary analysis, opinion?

### Phase 5 — Cross-reference

For each sub-question, look at what you found:
- **Agreement across 2+ independent sources** → stronger conclusion
- **Disagreement** → surface the disagreement; don't pick a side without evidence
- **Single-source claim** → flag as single-source. Don't treat it as established fact.

### Phase 6 — Synthesize

Produce a structured output. The synthesis is the artifact — raw notes are not returned to the main conversation.

```markdown
# Research: <sharpened question>

**Date:** <today>  ·  **Confidence:** High | Medium | Low — <one-line reason>

## TL;DR
<3-5 sentences. The answer to the question, with the key evidence.>

## Sharpened question
<the one-sentence restatement from Phase 1>

**Assumptions flagged:** <if any — things the user should verify>

## Answer by sub-question

### <Sub-question 1>
<2-4 sentences. The answer with evidence inline.>

**Sources:**
- <finding> — <source, date>
- <finding> — <source, date>

### <Sub-question 2>
...

## Cross-cutting findings
<Patterns that emerged across sub-questions that don't fit neatly into one.>

## Disagreements and uncertainty
<Where sources disagreed, or where we couldn't get a confident answer. Don't hide this — it's often the most useful part.>

## What I couldn't answer
<Explicit list of things the user asked that we couldn't determine from available sources. For each, suggest what would let us answer it (a data source we don't have, a meeting to schedule, a specific person to ask).>

## Suggested next steps
<Based on what we learned, what the user might do with this research. 2-4 bullets. Concrete, not "learn more.">

## Sources (full list)
- <URL or internal link> — <publication/owner, date> — <what it contributed>
```

### Phase 7 — Honesty check

Before returning, re-read the synthesis and ask:
- Did I fabricate any citation? (Check each URL is one I actually retrieved.)
- Did I over-claim based on a single weak source?
- Did I hide disagreement or uncertainty to make the answer cleaner?
- Is there a claim that would embarrass me if the user clicked a source and found it said something different?

If any answer is "yes" or "unsure," fix it before returning.

## Back in the main conversation

Once the subagent returns the synthesis:
- The user reads the structured output
- Offer to save it to Notion under the research path (ask for destination)
- Offer to convert "Suggested next steps" into concrete follow-ups via `/team-core:task-breakdown` or `/role-pgm:project-planner`

## When not to use this skill

- **Quick factual lookup** — just ask directly in the main conversation. Don't spin up a subagent to Google a CEO's name.
- **You're inside an active discussion** — interrupting a conversation to run deep research is expensive. Finish the current thread, queue this for after.
- **The question is fuzzy strategic** — use `/role-ceo:office-hours` or `/role-ceo:strategy-check` instead. This skill produces factual synthesis; it doesn't pressure-test direction.

## Don't

- Don't return raw notes. If the main context ends up with transcripts, link dumps, or long quotes, the subagent failed its job.
- Don't cite URLs you didn't actually retrieve with fetch or WebSearch. Hallucinated citations are the single most common failure of research agents.
- Don't conflate sources. Two AI-generated summary blog posts of the same underlying paper are one source, not two.
- Don't produce a synthesis without a "what I couldn't answer" section. That section is where honesty lives.

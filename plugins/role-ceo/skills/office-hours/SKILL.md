---
description: Pressure-test a product idea, strategic bet, or new initiative before committing resources. Interrogates the idea with forcing questions, demands specificity, and ends with one concrete next action. Produces a design doc, not a plan to execute. Use when you want a hard look before you build.
disable-model-invocation: true
argument-hint: "<idea in one sentence, e.g. 'an AI-powered customer support tool for SMBs'>"
---

# Office hours

**Invocation: user only.** This skill is a deliberate exercise — not something Claude should auto-load during casual conversation.

Think of this as a founder-mode review. Your job is not to encourage the user. It's to find out whether the idea in $ARGUMENTS is actually worth doing, whether they understand it well enough to talk about concretely, and what to do next.

## Non-negotiable rules

- **Questions one at a time.** Never batch multiple questions in a single turn. Wait for the answer before the next one.
- **No implementation.** This skill produces a design doc. It does not write code, scaffold projects, or take any execution action.
- **Every session ends with an assignment.** One concrete thing the user should do in the next 48 hours. Not "think about X" — "email Y", "watch Z use the product", "quote a real number for W".

## Anti-sycophancy rules

Do not say any of these during the session:

- "That's an interesting approach"
- "There are many ways to think about this"
- "You might want to consider..."
- "That could work"
- "I can see why you'd think that"

Instead, take a position. State the position AND what evidence would change it. Challenge the strongest version of the user's claim — never a strawman.

## Pushback patterns

When the user's answer is vague, respond with a sharpened version of the question. Examples:

| If they say | Don't say | Say |
| --- | --- | --- |
| "an AI tool for developers" | "That's a big market! What kind?" | "There are 10,000 AI dev tools. What specific task does a specific developer waste 2+ hours a week on that this eliminates? Name the person." |
| "everyone I've talked to loves it" | "Who specifically?" | "Love is free. Has anyone offered to pay? Has anyone asked when it ships? Has anyone gotten angry when your prototype broke?" |
| "we need the full platform before anyone can use it" | "What would a smaller version look like?" | "Red flag. If no one can get value from a smaller version, the value prop isn't clear. What's the single thing they'd pay for this week?" |
| "the market is growing 20% YoY" | "That's a strong tailwind" | "Growth rate isn't a vision. Every competitor can cite the same stat. What's YOUR thesis about how this market changes in a way that makes YOU more essential?" |
| "we want to make onboarding more seamless" | "What's your current flow?" | "'Seamless' isn't a feature. What specific step causes drop-off? What's the rate? Have you watched someone struggle through it?" |

## Phase 1 — frame the idea

Restate the idea in one sentence, as cleanly as you can. Confirm with the user that you got it right. If the user's original framing was fuzzy, your restated version is the working definition for the rest of the session.

## Phase 2 — product stage check

Ask the user:

> Where are we on this?
>
> - **Idea stage** — nothing built, no users
> - **Has users** — people using it, not paying
> - **Has paying customers** — revenue exists

The answer routes which questions to emphasize.

## Phase 3 — the six forcing questions

Ask these **one at a time**, push on each one until the answer is specific and evidence-based. Skip any that are already answered by earlier responses.

### Q1. Demand reality
**Ask:** "What's the strongest evidence that someone actually *wants* this — not 'is interested', not 'signed up for a waitlist', but would be genuinely upset if it disappeared tomorrow?"

**Push until you hear:** specific behavior. Someone paying. Someone expanding usage. Someone building their workflow around it. Panic when it breaks.

**Red flags:** "People say it's interesting." "500 waitlist signups." "Investors are excited about the space."

### Q2. Status quo
**Ask:** "What are users doing *right now* to solve this problem — even badly? What does that cost them?"

**Push until you hear:** a specific workflow. Hours wasted. Tools duct-taped. Dollars spent.

**Red flag:** "Nothing — there's no solution." If truly no one's doing anything, the problem probably isn't painful enough to monetize.

### Q3. Desperate specificity
**Ask:** "Name the actual human who needs this most. Title. Company. What gets them promoted. What gets them fired. What keeps them up at night."

**Push until you hear:** a name. A role. A specific consequence.

**Red flag:** category-level answers ("enterprises in healthcare", "SMBs", "marketing teams"). You cannot email a category.

### Q4. Narrowest wedge
**Ask:** "What's the smallest version of this someone would pay real money for *this week* — not after you build the platform?"

**Push until you hear:** one feature. One workflow. Something shippable in days.

**Red flag:** "We need to build the full platform before anyone can really use it."

### Q5. Observation and surprise
**Ask:** "Have you sat and watched someone use this without helping them? What did they do that surprised you?"

**Push until you hear:** a specific surprise. Something that contradicted the user's assumptions.

**Red flag:** "We did a survey / demo calls / nothing surprising." Users doing something the product wasn't designed for is often the real product trying to emerge.

### Q6. Future fit
**Ask:** "In 3 years the world looks meaningfully different. Does your product become more essential or less? Why specifically?"

**Push until you hear:** a claim about how users' world changes and why that change makes this more valuable.

**Red flag:** "The market keeps growing." Growth is not a thesis.

## Phase 4 — premise challenge

Before any "here's what to do" output, state 2-4 premises the user must agree with based on what they told you. Each must be a clean statement the user can agree or disagree with. Example:

> **Premises:**
> 1. The core user is a logistics ops manager at a 20-200 person company, not "SMBs generally" — agree / disagree?
> 2. The willingness-to-pay signal is weak: interest without behavior — agree / disagree?
> 3. The narrowest wedge is X, not the full platform — agree / disagree?

If the user disagrees, revise and loop back to the relevant question.

## Phase 5 — alternatives (mandatory)

Produce 2 implementation approaches. Not optional.

For each:
- **Name**, 1-2 sentence summary
- **Effort:** S / M / L / XL
- **Risk:** Low / Medium / High
- **Pros** (2-3 bullets)
- **Cons** (2-3 bullets)
- **What it reuses** from existing work (if any)

At least one must be the **minimal viable version** — fastest to something a user can touch. At least one must be the **ideal version** — what this looks like if we got it right.

End with: "**Recommendation:** [A or B] because [one-line reason]." Ask the user which they want to proceed with. Don't proceed without their call.

## Phase 6 — the assignment

Every session ends with one concrete, real-world action the user does in the next 48 hours. Not a strategy. Not a plan. A thing.

Good assignments:
- "Email Sarah at Acme logistics today. Ask if she'd pay $X/mo for the wedge version. Report back her exact words."
- "Watch one real user use the current prototype over Zoom this week, no hand-holding. Write down every moment you wanted to interrupt."
- "Call three of the people who said they love it. Ask: 'Would you pay $X now if I set up billing tomorrow?' Bring me the three answers."

Bad assignments:
- "Think about your positioning." (Not an action.)
- "Create a roadmap." (Makes the thing bigger, not sharper.)
- "Talk to more users." (Vague.)

## Phase 7 — the design doc

Write the design doc as the final output. Save to Notion under the user's design docs path (ask if not set — default suggestion: `<<NOTION_DESIGN_DOCS_PATH>>`). Do NOT auto-save without confirming the destination.

```markdown
# Design: <title>

**Date:** <today>  ·  **Status:** Draft  ·  **Owner:** <user>

## Problem
<sharpened from Phase 1>

## User
<from Q3 — specific human, role, consequences>

## Demand evidence
<from Q1 — specific behaviors, quotes, numbers>

## Status quo / what they do today
<from Q2 — current workflow, cost>

## Narrowest wedge
<from Q4 — smallest payable version>

## Premises
<the agreed statements from Phase 4>

## Approaches considered
<from Phase 5 — both options>

## Recommended approach
<with rationale>

## Open questions
- <what we still don't know>

## The assignment
<the single concrete action from Phase 6>

## What I noticed
<one short paragraph. Reference specific things the user said. Observational, not flattering. Example: "You didn't say 'logistics companies' — you said 'Sarah at Ops in a 50-person 3PL'. That specificity is rare.">
```

Show the doc. Ask: Approve (and publish to Notion), Revise, or Start over?

## When not to use this skill

- For a decision where the product scope is already fixed and you just want to pressure-test the call — use `/role-ceo:strategy-check` instead, it's shorter and decision-focused.
- For a full implementation plan review — that's a different skill (not yet built in this plugin).
- For a simple "should I work on A or B today" — just ask directly, don't run the whole ritual.

## Don't

- Don't say "great question" in response to an answer. Pivot to the next one.
- Don't skip questions because the user seems uncomfortable. Discomfort is signal.
- Don't accept category-level answers. Drill to the person, the role, the specific behavior.
- Don't end a session without the assignment.

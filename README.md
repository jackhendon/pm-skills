# pm-skills

Claude Code skills for PM workflows.

Skills live in `.claude/skills/`. Clone this repo and any Claude Code session opened in the directory gets the skills automatically.

---

## Skills available

| Skill | Command | What it does |
|-------|---------|--------------|
| Ticket Generator | `/ticket` | Asks 3-4 questions, then produces a Notion-ready product ticket |
| Sprint Retro | `/retro` | Turns sprint notes into a structured retrospective ready to paste into Notion |
| Brief | `/brief` | Turns a vague idea or problem into a structured one-page brief |
| Interview Debrief | `/interview-debrief` | Structures raw research notes into insights, quotes, and implications |

---

## How to install

```bash
git clone https://github.com/jackhendon/pm-skills.git
cd pm-skills
```

Open Claude Code in the `pm-skills` directory. The skills are auto-discovered.

You can also copy the `.claude/` folder into any existing project to bring the skills with you.

---

## How to use `/ticket`

Type `/ticket` in Claude Code. Claude asks four questions, then produces a formatted draft.

1. What is the feature, bug, or task?
2. Why are we doing this?
3. Any specific requirements, constraints, or edge cases?
4. Any context to include (Figma links, related tickets, dependencies)?

### Example output

```markdown
## Summary
Add a guest checkout option so users can complete a purchase without creating an account, reducing friction at the checkout conversion step.

## Why?
Approximately 15% of users drop off at the account creation step during checkout. Requiring account creation before purchase is an unnecessary barrier -- most users have no incentive to register before they've bought anything.

## Requirements
- Add a "Continue as guest" path at the account/login step of checkout
- Guest checkout must capture email address for order confirmation
- Marketing email opt-in presented as an optional checkbox, not required to proceed
- Logged-in user checkout flow must remain unchanged
- Guest orders stored and retrievable via order confirmation email link

## Acceptance Criteria
- [ ] A user can complete a purchase from cart to confirmation without creating an account
- [ ] Guest orders trigger an order confirmation email to the address entered at checkout
- [ ] Marketing opt-in checkbox is visible but unchecked by default and does not block checkout completion
- [ ] Existing logged-in checkout flow behaves identically to pre-change behaviour
- [ ] Guest order data is stored correctly and retrievable via the order lookup page

## Context / Other Info
Related ticket: SHOP-204 (checkout redesign)
Figma: [link TBC]
Screenshots: [add before/after flows]
```

---

## How to use `/retro`

Type `/retro` in Claude Code. Claude asks four questions, then produces a formatted draft.

1. What sprint or period is this for?
2. What went well?
3. What didn't go well, or what would you improve?
4. What actions are you committing to?

### Example output

```markdown
## Sprint Retro — Sprint 24

## What went well
- Shipped guest checkout MVP on time
- Good alignment with engineering throughout -- no last-minute scope surprises
- New ticket format (summary + AC) reduced time spent in refinement

## What to improve
- QA was under-resourced, causing a two-day sign-off delay
- Previous retro actions were not reviewed or followed up

## Actions
- [ ] Tom: book QA capacity at sprint planning, not after
- [ ] Everyone: review previous retro actions at the start of each retro
```

---

## How to use `/brief`

Type `/brief` in Claude Code. Claude asks four questions, then produces a formatted draft.

1. What's the idea or problem?
2. What's driving this now?
3. What does success look like?
4. What are the open questions or unknowns?

### Example output

```markdown
## Brief — Guest Checkout

## Problem
Approximately 15% of users abandon checkout at the account creation step. First-time buyers have no incentive to register before completing a purchase, making the requirement a friction point with no benefit at that stage.

## Proposed approach
Introduce a guest checkout path that allows users to complete a purchase with an email address only, bypassing account creation. Account creation can be offered post-purchase.

## Success looks like
- Checkout conversion rate improves by at least 5 percentage points within 60 days of launch
- No increase in order query or support volume related to account access

## Open questions
- Do guest orders need to be retrievable post-purchase, and if so, how?
- What is the marketing opt-in requirement for guest email capture?
- Does this affect any loyalty or repeat-purchase mechanics downstream?
```

---

## How to use `/interview-debrief`

Type `/interview-debrief` in Claude Code. Claude asks four questions -- including one where you paste your raw notes -- then produces a formatted debrief.

1. Who did you speak to? (role and context, no names needed)
2. What were you trying to learn?
3. What did they say? (paste raw notes or observations)
4. Anything that surprised you, or that you want to follow up on?

### Example output

```markdown
## Interview Debrief — February / Returning Customer

## Participant
Returning customer, 3+ years, primarily buys as gifts for others.

## What we were trying to learn
Whether customers understand the personalisation options available at checkout, and whether the current UI supports confident decision-making.

## Key insights
- The participant was unaware that font and colour choices could be previewed before purchasing
- Gift messaging was described as "hidden" -- found only after clicking through to the cart
- Price sensitivity was low for personalised items; perceived value was high

## Notable quotes
> "I just assumed it would look like the picture on the product page. I didn't realise I could change anything."
> "If I'm buying it as a gift I want to know it looks right before I pay. That's the whole point."

## Surprises / things to follow up
- Strong emotional attachment to the physical product -- digital preview was less important than expected; participant wanted to trust the brand rather than verify
- Worth exploring: does a stronger brand trust signal reduce the need for a preview entirely?

## Implications
The personalisation UI may be losing conversions not because the options are bad, but because they are not discoverable. A single follow-up session focused on the product page experience would help confirm whether this is a navigation problem or a copy problem.
```

---

## Adding your own skills

Create a folder under `.claude/skills/<skill-name>/` with a `SKILL.md` file.

```
.claude/
└── skills/
    └── my-skill/
        └── SKILL.md
```

`SKILL.md` uses a YAML frontmatter block to describe the skill:

```yaml
---
description: What the skill does. This appears in /help.
---
```

The rest of the file is the prompt Claude runs when the skill is invoked.

See the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code) for full skill authoring guidance.

---

## Why this exists

I'm a senior PM building AI literacy and shipping AI-powered tools. This repo is part of a broader portfolio of projects exploring agent infrastructure, RAG, and structured prompt design.

Each skill is designed around a real workflow problem: the context switch between a conversation and a blank Notion template is slow and lossy. A skill that asks the right questions and formats the output correctly removes the friction entirely.

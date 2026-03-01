# pm-skills

Claude Code skills for PM workflows.

Skills live in `.claude/skills/`. Clone this repo and any Claude Code session opened in the directory gets the skills automatically.

---

## Skills available

| Skill | Command | What it does |
|-------|---------|--------------|
| Ticket Generator | `/ticket` | Asks 3-4 questions, then produces a Notion-ready product ticket |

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

Type `/ticket` in Claude Code. Claude will ask four questions in one message:

1. What is the feature, bug, or task?
2. Why are we doing this?
3. Any specific requirements, constraints, or edge cases?
4. Any context to include (Figma links, related tickets, dependencies)?

Answer all four, and Claude produces a formatted draft. You get one round to refine before the final output.

### Example conversation

**You:** `/ticket`

**Claude:**

> I'll help you draft a product ticket. Answer these four questions and I'll produce a formatted draft ready to paste into Notion.
>
> 1. **What is the feature, bug, or task?** Give me a clear, plain-English description.
> 2. **Why are we doing this?** What user or business problem does it solve?
> 3. **Any specific requirements, constraints, or edge cases?** Include anything the engineer needs to know.
> 4. **Any context to include?** Figma links, related tickets, dependencies, screenshots.

**You:**

> 1. Add a guest checkout flow -- users should be able to complete a purchase without creating an account
> 2. We're losing ~15% of conversions at the account creation step. Guests have no reason to create an account before buying.
> 3. Guest orders must still capture email for order confirmation. Marketing opt-in should be optional, not a blocker. Existing logged-in flow unchanged.
> 4. Related to ticket SHOP-204 (checkout redesign). Figma: [link TBC]

**Claude:**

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

The `/ticket` skill is designed around a real workflow problem: context switching between a conversation and a Notion template is slow and lossy. A skill that asks the right questions and formats the output correctly removes the friction entirely.

Read more: [PM in the Machine](https://github.com/jackhendon)

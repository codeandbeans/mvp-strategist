# MVP Strategist

A Claude Code skill that scopes a tight, shippable MVP from a validated idea. Hand it your validation research and get back a structured scope document: what to build, what to cut, the riskiest assumption, and the one question the MVP must answer.

This skill stops founders from overbuildng. Its default move is to cut, not add.

## How It Works

1. **Gather context** — Asks for the idea in one sentence, the core pain from validation (in users' words), and the signal strength (conversations, willingness to pay, waitlist signups)
2. **Define the core job** — Translates the validated pain into a Jobs-to-be-Done statement that becomes the filter for every scope decision
3. **Name the riskiest assumption** — Identifies the single assumption that, if wrong, kills the product
4. **Scope with MoSCoW** — Populates Must / Should / Could / Won't buckets, with ruthless pressure on the Must list
5. **Set success metrics** — Defines 1–2 outcome metrics that prove the MVP worked

## Output

A clean, scannable MVP scope document:

```
## MVP scope: [product name]

**Core job**
When [situation], help me [motivation], so I can [outcome].

**Riskiest assumption**
[One sentence. This is what the MVP must answer.]

**Must have (v1)**
- [capability or feature]

**Won't have (v1)**
- [explicitly named thing that's out]

**Success metrics**
- [outcome metric]

**The one question this MVP answers**
[What happens at the end of the build that tells you if it worked?]
```

## Trigger Phrases

- "Scope my MVP"
- "What should I build first?"
- "I've validated my idea, what do I build?"
- "Help me define my MVP"
- "What's in v1?"
- "Cut scope"
- "What to build and what to skip?"

Also triggers automatically after completing `idea-validator` validation research or a First Dollar Sprint.

## When to Use It

Use this skill **before opening a code editor**. If someone is about to start building without a scoped MVP, trigger this skill first.

Works best when the user has:
- Completed validation (customer conversations, waitlist data, or research)
- A clear pain signal in users' own words
- Some indication of willingness to pay

## Frameworks Used

The skill applies three frameworks without naming them explicitly:

| Framework | Purpose |
|-----------|---------|
| **Lean Startup** | The MVP tests the riskiest assumption — not a stripped-down product |
| **Jobs-to-be-Done** | Scope follows the job the user is hiring the product to do |
| **MoSCoW** | Must / Should / Could / Won't — the "Won't" list is as important as the "Must" list |

## Installation

Install via the skill lookup skill:

```
/skill-lookup mvp-strategist
```

Or clone directly into your skills directory:

```bash
git clone <repo-url> ~/.claude/skills/mvp-strategist
```

## Requirements

- Claude chat or Claude Code
- Validation research or customer discovery notes (the skill works best with real user quotes, not paraphrased summaries)

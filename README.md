# Claude Code PM Skills

**Turn Claude Code into your senior product manager.** Write PRDs, analyze features, synthesize research, and build foundational specs — all from your terminal, integrated with your codebase.

<p align="center">
  <img src="https://img.shields.io/badge/claude--code-skills-blueviolet?style=for-the-badge" alt="Claude Code Skills" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/PRDs-in%20your%20terminal-orange?style=for-the-badge" alt="PRDs in your terminal" />
</p>

---

## The Problem

Product managers write PRDs in Google Docs. Engineers read code. The two worlds never meet.

Your PRD says "add a payment method" but doesn't know your codebase already has a `PaymentProvider` interface with 3 implementations. Your spec says "simple API change" but doesn't see the 47 downstream consumers.

**These skills fix that.** They give Claude Code deep product management capabilities — so your specs are written *with* your code, not *about* it.

## What You Get

### `/product-management` — The PM Command

A slash command that turns Claude Code into a product management assistant. It knows how to:

| Capability | What It Does |
|---|---|
| **Write PRDs** | Structured specs with problem statements, user stories, requirements (MoSCoW/P0-P2), technical considerations, launch plans |
| **Analyze Features** | RICE and ICE scoring, Value vs. Effort matrices, Kano model classification |
| **Synthesize Research** | Pattern extraction, verbatim quotes, segmented findings, metric connections |
| **Plan Roadmaps** | Theme-based organization, Now/Next/Later horizons, outcome-focused planning |
| **Decision Docs** | Options analysis, tradeoff documentation, stakeholder-ready communication |
| **Competitive Analysis** | Structured competitor comparison and positioning |

It reads your code. It references your APIs. It understands your technical debt. Your PRDs stop being fiction.

### `foundation` — The Pre-PRD Skill

Before you can write a good PRD, you need to *understand* what you're building. The Foundation skill is an 8-phase guided process that creates comprehensive reference documents for complex systems:

```
Phase 1: Problem Understanding     → What are we documenting and for whom?
Phase 2: Framework Research        → Web search for relevant documentation frameworks
Phase 3: Framework Brainstorming   → Pick the right structure (DDD, BPMN, SIPOC, JTBD...)
Phase 4: Outline Co-Creation       → Iterate on document structure
Phase 5: ID Scheme Agreement       → Consistent naming (S1, A2, R3...)
Phase 6: Section-by-Section Dev    → Draft → Review → Correct → Approve each section
Phase 7: Consistency Check         → Cross-reference validation, contradiction detection
Phase 8: Document Split Review     → Single doc or split by audience?
```

It maintains a **plan file** alongside your document so work survives across sessions. Come back tomorrow and pick up exactly where you left off.

**Built-in frameworks** for entities (DDD, state machines), processes (BPMN, value stream mapping), problems (JTBD, FMEA, root cause analysis), and decisions (ADR, RACI).

---

## Install

### One-liner

```bash
# Clone into your Claude Code config
git clone https://github.com/srinath-dittakavi/claude-pm-skills.git ~/.claude/pm-skills

# Symlink the command
ln -s ~/.claude/pm-skills/commands/product-management.md ~/.claude/commands/product-management.md

# Symlink the skill
ln -s ~/.claude/pm-skills/skills/foundation ~/.claude/skills/foundation
```

### Manual Install

1. **Download** this repo
2. **Copy** `commands/product-management.md` → `~/.claude/commands/product-management.md`
3. **Copy** `skills/foundation/` → `~/.claude/skills/foundation/`

### Verify

Open Claude Code and type:
```
/product-management
```

You should see the PM assistant activate. For the foundation skill, just describe what you want to document and it will engage automatically.

---

## Usage

### Write a PRD

```
> /product-management

> Write a PRD for adding OAuth2 support to our API
```

Claude Code will:
1. Scan your codebase for existing auth patterns
2. Ask clarifying questions about scope and constraints
3. Draft a structured PRD with technical considerations grounded in your actual code
4. Iterate with you until it's right

### Analyze a Feature Request

```
> /product-management

> Analyze this feature request: "Users want to export reports as PDF"
> We have 12,000 MAU, the feature was requested 47 times this quarter
```

Claude Code will score it using RICE, assess effort against your codebase, and give a prioritization recommendation.

### Create a Foundation Document

```
> I need to document our order fulfillment system before writing PRDs for it
```

The Foundation skill activates and walks you through all 8 phases, producing a comprehensive reference document that makes subsequent PRDs faster and more accurate.

### Plan a Roadmap

```
> /product-management

> Help me plan the Q3 roadmap. Our goals are:
> 1. Reduce churn by 15%
> 2. Launch enterprise tier
> 3. Pay down auth technical debt
```

---

## Why This Exists

We built these skills while shipping a real product. After writing 20+ PRDs with Claude Code, patterns emerged:

1. **PRDs that reference actual code are better PRDs.** When Claude can see your `UserService` has no soft-delete, it writes requirements differently than when it's guessing.

2. **Foundation docs before PRDs save weeks.** The first PRD for a new system always sucks because you're still discovering the domain. The Foundation skill front-loads that discovery.

3. **Frameworks beat freestyle.** RICE scoring, MoSCoW prioritization, Kano classification — these aren't bureaucracy, they're thinking tools. Having them built-in means you actually use them.

4. **Session persistence matters.** Complex specs take multiple sessions. The plan file protocol means you never lose progress.

---

## How It's Different

| | Google Docs + ChatGPT | Claude Code + PM Skills |
|---|---|---|
| **Code awareness** | None — copy-paste snippets | Full codebase access |
| **Technical accuracy** | Guesses at feasibility | Reads your actual APIs, schemas, dependencies |
| **Version control** | Separate from code | Lives in git, reviewed in PRs |
| **Consistency** | Manual cross-referencing | Automated ID schemes and consistency checks |
| **Session continuity** | Start over each time | Plan files persist across sessions |
| **Frameworks** | You have to remember them | Built-in RICE, ICE, Kano, MoSCoW, BPMN, DDD... |

---

## Project Structure

```
claude-pm-skills/
├── commands/
│   └── product-management.md    # Slash command: /product-management
├── skills/
│   └── foundation/
│       ├── SKILL.md             # Foundation document agent
│       └── plan-template.md     # Session persistence template
├── LICENSE
└── README.md
```

---

## Customization

These are markdown files. Fork and adapt them:

- **Add your PRD template**: Edit the "PRD Structure Conventions" section in `product-management.md`
- **Add industry frameworks**: Extend the "Reference Frameworks" section in `SKILL.md`
- **Change prioritization scales**: Modify the RICE/ICE tables to match your org
- **Add custom artifact types**: Extend the "PM Artifact Types" table
- **Adjust the Foundation phases**: Skip phases you don't need, add domain-specific ones

---

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (Anthropic's CLI tool)
- That's it. No dependencies, no build step, no runtime. Just markdown files that make Claude Code smarter.

---

## Examples of What Gets Produced

<details>
<summary><b>PRD excerpt — generated from actual codebase context</b></summary>

```markdown
## Technical Considerations

### Existing Architecture
The current auth system uses JWT tokens issued by `AuthService` (src/services/auth.ts:42).
Three middleware functions validate tokens: `requireAuth`, `requireAdmin`, `requireScope`.
Adding OAuth2 requires extending `TokenProvider` interface (src/types/auth.ts:15) with
a new `OAuth2Provider` implementation.

### Dependencies
- `express-session` already in package.json but unused — can leverage for OAuth state
- Database schema needs `oauth_connections` table (migration required)
- Rate limiting on `/auth/callback` endpoint (current limit: 100/min may be insufficient)

### Risks
- R1: Token refresh race condition with existing JWT rotation (Medium)
- R2: OAuth provider downtime blocks login entirely if no fallback (High)
- R3: Scope creep — supporting OIDC adds 3 weeks (Low probability)
```

</details>

<details>
<summary><b>Foundation document excerpt — entity state machine</b></summary>

```markdown
## Order States

| ID | State | Description | Entry Conditions |
|----|-------|-------------|-----------------|
| S1 | Draft | Order created, items being added | User initiates checkout |
| S2 | Pending Payment | Items locked, awaiting payment | All items validated (A3) |
| S3 | Confirmed | Payment received, awaiting fulfillment | Payment webhook (A5) |
| S4 | In Fulfillment | Picked, packed, or shipping | Warehouse confirms pick (A7) |
| S5 | Shipped | In transit to customer | Carrier scan event (A9) |
| S6 | Delivered | Customer received order | Delivery confirmation (A10) |
| S7 | Cancelled | Order cancelled before shipment | User request (A11) or timeout (R4) |

### Transition Rules
- R1: S1 → S2 requires all items in stock (checked against `inventory.available_qty`)
- R2: S2 → S7 auto-triggers after 30 minutes if no payment (configurable via `ORDER_PAYMENT_TIMEOUT_MINS`)
- R3: S3 → S7 only allowed if fulfillment not started (guard: `fulfillment_status != 'picking'`)
```

</details>

---

## Contributing

Found a better framework? Improved a prompt? PRs welcome.

1. Fork this repo
2. Create a branch (`git checkout -b better-rice-scoring`)
3. Make your changes
4. Submit a PR

The best contributions are battle-tested — if you used a modified version of these skills to ship something real, we want to hear about it.

---

## License

MIT — use it however you want. Attribution appreciated but not required.

---

<p align="center">
  <b>Built by PMs who got tired of specs that don't know the codebase.</b>
  <br/>
  <sub>If these skills save you time, star the repo so others can find it.</sub>
</p>

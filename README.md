# Kalsify Product

**Discovery, requirements, prioritisation and product delivery**  
By Manprit Kalsi · Kalsify

One [Product skill](.claude/skills/product/SKILL.md) with 8 workflows for Claude Code and Codex. Start with a short brief or choose a workflow below.

## Quick start

Run in a terminal with Git and Claude Code installed and configured.

```sh
git clone https://github.com/manpritsk10/ai-product.git
cd ai-product
claude
```

Review the project before accepting workspace trust. Inside Claude Code, try this fictional example.

```text
/product prioritise A reaches 800 people per quarter, impact 2, confidence 75%, effort 4 person-months. B reaches 600, impact 2, confidence 80%, effort 3 person-months.
```

A scores 300 and B scores 320. B leads narrowly. If B requires four person-months, its score falls to 240 and A takes the lead. Confirm the effort estimate before committing to the sequence.

## Choose a workflow

| Command | Use it for | Example brief |
| --- | --- | --- |
| `/product discover` | Problem discovery | Investigate why invited users stop before activation. |
| `/product strategy` | Product strategy | Evaluate a self-service workspace for small teams. |
| `/product brd` | Business requirements | Document company onboarding and approval rules. |
| `/product prd` | Product requirements | Specify an invitation recovery flow. |
| `/product stories` | Stories and acceptance tests | Write acceptance tests for expired invitations. |
| `/product prioritise` | Backlog prioritisation | Rank three features with quarterly reach estimates. |
| `/product roadmap` | Outcome roadmap | Plan two releases with one design team. |
| `/product release` | Rollout and measurement | Plan a staged rollout for guest access. |

## Codex

From the fresh clone's root on macOS or Linux, run the following with Codex installed. The copy stops if this skill already exists.

```sh
mkdir -p .agents/skills && mkdir .agents/skills/product && cp .claude/skills/product/SKILL.md .agents/skills/product/ && codex
```

In Codex, use `$product help` to see the menu. To use the skill in an existing project, copy the `product` folder into that project's `.claude/skills/` or `.agents/skills/`. Refresh your copy when the source changes.

## Working with real projects

State the customer problem, business decision, evidence, constraints, responsible role and intended outcome. Keep stakeholder requests, observed problems and proposed solutions separate. Assign stable IDs and retain them across revisions.

Use anonymised material. Keep briefs, customer data and credentials out of this public repository. External tools, live data and exports depend on the environment. The skill supplies instructions for an assistant and does not connect services on installation.

## Contribute

Fork this repository, clone your fork and create a branch. Edit `.claude/skills/product/SKILL.md`. Run the example above and one case with missing information. Review your changes before committing.

```sh
git diff -- .claude/skills/product/SKILL.md
git add .claude/skills/product/SKILL.md
git commit -m "Improve Product workflow"
git push -u origin HEAD
```

Open a pull request with the fictional input, expected result and what changed.

[Explore Kalsify Design](https://github.com/manpritsk10/ai-ux-design) · [Explore Kalsify Marketing](https://github.com/manpritsk10/ai-marketing)

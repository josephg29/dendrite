# Dendrite — Specification

## What It Is

Dendrite is a downloadable Obsidian vault template that turns a website vision into a Claude Code prompt. It works by splitting the design process into 12 focused dimensions — each one a markdown file with targeted questions — then synthesizing all 12 into a single executable prompt.

No plugins. No app. No dependencies. Just structured text files.

## Problem

Claude Code builds better sites when it has complete, precise input. But most people don't know how to give it that. They open a chat and say "build me a portfolio site" and get something generic. The gap isn't capability — it's articulation.

Dendrite closes that gap by asking the right questions in the right order.

## How It Works

```
Fill 12 dimensions → Synthesize into one prompt → Paste into Claude Code → Site gets built
```

### The 12 Dimensions

| # | Dimension | What It Captures |
|---|-----------|-----------------|
| 01 | Identity | Brand name, archetype, voice, boundaries |
| 02 | Emotion | The feeling arc — first impression through action |
| 03 | Motion | Animation philosophy and specific behaviors |
| 04 | Structure | Pages, sections, navigation, information hierarchy |
| 05 | Copy | Real headlines, CTAs, value proposition, tone |
| 06 | Color | Palette with roles — not just hex values |
| 07 | Typography | Font choices, scale, rhythm, personality |
| 08 | Interaction | Hover states, scroll behavior, focus, mobile nav |
| 09 | Stack | Framework, CSS, animation library, CMS, deploy target |
| 10 | Audience | Who reads this, what they need, what device they're on |
| 11 | Competitive | The landscape, visual conventions, your white space |
| 12 | Constraint | Deadlines, existing assets, scope limits, tech locks |

### Two Input Paths

**Path A — Manual:** Open each dimension file, read the questions, write answers after the → markers.

**Path B — Claude-assisted:** Each dimension file contains a self-contained interview prompt at the bottom. Paste it into Claude.ai. Claude asks the questions conversationally, follows up on vague answers, and returns a completed file to paste back.

### Synthesis

After filling all 12 dimensions, the user opens `dendrite.md` which provides:

- A Claude Synthesis Prompt — paste it into Claude.ai with all 12 filled files, get back a structured Claude Code prompt
- A Manual Synthesis Template — fill it in yourself by pulling from each dimension

The synthesized output follows a fixed structure:

1. **Mission Brief** — what we're building, for who, what makes it different
2. **Technical Specification** — framework, styling, animation, CMS, deploy target
3. **Design Tokens** — CSS custom properties for colors, fonts, scale
4. **Page Architecture** — every page with sections in order, component names
5. **Copy** — real words, no placeholders
6. **Motion + Interaction Spec** — animation behaviors referenced to components
7. **Build Phases** — ordered sequence from scaffold to deploy
8. **Hard Constraints** — non-negotiable limits

The output goes into `dendrite-output.md`, which the user copies into Claude Code.

## File Structure

```
dendrite/
├── README.md                     ← one-page overview
├── SPEC.md                       ← this file
├── 00-start-here.md              ← onboarding, paths, progress tracker
├── dendrite.md                   ← synthesis instructions + prompts
├── dendrite-output.md            ← blank target for the final prompt
├── dimensions/
│   ├── 01-identity.md
│   ├── 02-emotion.md
│   ├── 03-motion.md
│   ├── 04-structure.md
│   ├── 05-copy.md
│   ├── 06-color.md
│   ├── 07-typography.md
│   ├── 08-interaction.md
│   ├── 09-stack.md
│   ├── 10-audience.md
│   ├── 11-competitive.md
│   └── 12-constraint.md
```

16 files total. Every file is plain markdown. Works in Obsidian, VS Code, iA Writer, Typora, or any text editor.

## Dimension File Format

Every dimension file follows the same structure:

```markdown
---
dimension: [name]
number: [01–12]
status: empty
---

# [NUMBER] · [NAME]
> [one-line description]

## Why This Matters
[2–3 sentences on consequences of skipping this dimension]

## Questions
[4–6 targeted questions with → answer markers]

## Notes
[free space]

## Claude Interview Prompt
[self-contained prompt block — copy into Claude.ai, get interviewed, paste back]
```

### Design Decisions

- **→ as answer indicator**: Visually distinct from markdown list markers. Stands out in any editor. Signals "write here" without ambiguity.
- **"Why This Matters" before questions**: People fill things in more carefully when they understand the stakes. Not motivational — factual about what breaks if you skip it.
- **Self-contained interview prompts**: Each one works without reading any other file. Someone can use Path B on one dimension and Path A on another. No dependencies between files.
- **YAML frontmatter with status**: Enables Obsidian Dataview queries for users who want to track completion programmatically. Works as plain text for everyone else.
- **Fixed synthesis output format**: The 8-section structure maps directly to how Claude Code processes build instructions. Mission Brief gives it direction. Technical Specification gives it scaffolding commands. Design Tokens give it CSS. Page Architecture gives it file structure. Copy gives it content. Motion + Interaction gives it animation code. Build Phases give it execution order. Hard Constraints give it guard rails.

## Constraints

- No Obsidian plugins required. Must work as plain markdown.
- No external dependencies. The vault is self-contained.
- Dimension files must be independently useful — filling one provides value even if others are empty.
- The synthesis prompt must produce output that Claude Code can execute without follow-up questions when all 12 dimensions are thoroughly filled.
- Every file follows the same tone: direct, no filler, written by a builder for builders.

## Non-Goals

- This is not a website builder. It produces a prompt, not a site.
- This is not a design system. It captures intent, not implementation.
- This is not an Obsidian plugin. No JavaScript, no settings, no installation.
- This does not replace design expertise. It structures what you already know (or helps you discover what you don't).

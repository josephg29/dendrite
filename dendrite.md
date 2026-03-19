# DENDRITE
> Read all 12 dimensions. Write the prompt. Build the site.

---

## Before You Synthesize

Make sure all 12 dimension files have answers. They don't need to be perfect —
incomplete is fine, Claude will make reasonable decisions where answers are thin.
But the more you put in, the more precisely the site gets built.

---

## How to Synthesize

**Option A — You do it:**
Follow the template below. Pull answers from each dimension file and fill in
each section. Then copy the completed prompt into `dendrite-output.md`.

**Option B — Claude does it:**
Copy the Claude Synthesis Prompt below and paste it into Claude.ai.
Attach or paste the contents of all 12 filled dimension files.
Claude will return the completed Claude Code prompt.
Paste that into `dendrite-output.md`.

---

## Claude Synthesis Prompt

Copy this block and paste it into Claude.ai with all 12 dimension files:

```
I have filled out 12 website planning dimension files using the Dendrite template.
Your job is to read all of them and synthesize them into a single Claude Code prompt
that can build my site autonomously.

The output should be a single markdown document structured exactly like this:

---
# DENDRITE OUTPUT — CLAUDE CODE PROMPT

## MISSION BRIEF
[2–3 sentences synthesizing Identity + Audience + Competitive into a clear
build directive. What are we building, for who, and what makes it different.]

## TECHNICAL SPECIFICATION
[Framework, styling approach, animation library, CMS, deploy target, TypeScript yes/no,
specific package versions if mentioned. Exact enough that Claude Code can scaffold
without asking.]

## DESIGN TOKENS
[Every CSS custom property needed: colors with roles, font names with roles,
scale ratios, line-height values. Format as CSS custom properties ready to paste.]

## PAGE ARCHITECTURE
[Every page listed with its sections in order. Component names.
Enough detail that Claude Code knows exactly what to build without guessing.]

## COPY
[Real headlines, subheads, CTAs, nav labels, button text — everything from
the Copy dimension. No placeholders. If copy is missing, write it based on
the Identity and Audience dimensions.]

## MOTION + INTERACTION SPEC
[Animation library, specific behaviors for load/scroll/hover,
nav behavior, mobile nav, hover states, cursor. Reference components by name.]

## BUILD PHASES
[Ordered list of what to build first through last. Usually:
1. Scaffold + tokens + layout shell
2. Component library
3. Page assembly with real copy
4. Motion + interactions
5. Responsive pass + QA
6. Deploy]

## HARD CONSTRAINTS
[Deadline, assets to preserve, out-of-scope items, tech locks, browser support.
Claude Code treats these as non-negotiable.]
---

Do not add commentary before or after. Return only the prompt document.
Output it in a markdown code block so I can copy it cleanly.

Here are my 12 filled dimension files:
[paste files here]
```

---

## Manual Synthesis Template

If you're filling this in yourself, use this structure.
Pull answers directly from your dimension files:

### MISSION BRIEF
Pull from: Identity, Audience, Competitive
Write 2–3 sentences: what are we building, for who, and what makes it different.

→

### TECHNICAL SPECIFICATION
Pull from: Stack
List framework, styling, animation, CMS, deploy target, TypeScript, extra packages.

→

### DESIGN TOKENS
Pull from: Color, Typography
Write as CSS custom properties. Include every color with its role, every font with its role.

→

### PAGE ARCHITECTURE
Pull from: Structure
List every page with sections in order. Name components.

→

### COPY
Pull from: Copy, Identity
Real words only. No placeholders.

→

### MOTION + INTERACTION SPEC
Pull from: Motion, Interaction
Reference components by name. Be specific about timing and behavior.

→

### BUILD PHASES
Write an ordered list of build phases. Start with scaffold.

→

### HARD CONSTRAINTS
Pull from: Constraint
List everything non-negotiable.

→

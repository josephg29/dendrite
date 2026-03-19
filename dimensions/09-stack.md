---
dimension: stack
number: 09
status: empty
---

# 09 · STACK
> What to build with

---

## Why This Matters

This is the most directly executable dimension. Claude Code reads this first and scaffolds the entire project from it — framework, styling, deployment, the full dependency tree. A vague answer here means a long clarification loop before anything gets built. Be specific. If you don't have opinions on some choices, say so and Claude Code will pick sensible defaults.

---

## Questions

Answer each question below. Write as much or as little as you want —
full sentences, bullet points, single words. Claude will make sense of it.

**What framework? (Next.js, SvelteKit, Astro, Vite + vanilla, other)**
→

**What CSS approach? (Tailwind, CSS Modules, vanilla CSS, styled-components, other)**
→

**What animation library if any? (Framer Motion, GSAP, Motion One, none)**
→

**Any CMS needed? (Sanity, Contentful, Payload, MDX, none)**
→

**Where does it deploy? (Vercel, Netlify, Cloudflare Pages, other)**
→

**Any other specific packages or libraries you want used?**
→

---

## Notes


---

## Claude Interview Prompt
If you'd rather have Claude ask you these questions than fill them in yourself,
copy the block below and paste it into Claude.ai:

```
You are helping me fill out a website planning dimension called "Stack".
Your job is to interview me using the questions below — ask them one at a time,
wait for my answer, ask natural follow-ups if something is vague, then once
you have solid answers for all of them, return the completed dimension file
in a markdown code block I can paste back into Obsidian.

Questions to cover:
- What framework? (Next.js, SvelteKit, Astro, Vite + vanilla, other)
- What CSS approach? (Tailwind, CSS Modules, vanilla CSS, styled-components, other)
- What animation library if any? (Framer Motion, GSAP, Motion One, none)
- Any CMS needed? (Sanity, Contentful, Payload, MDX, none)
- Where does it deploy? (Vercel, Netlify, Cloudflare Pages, other)
- Any other specific packages or libraries you want used?

Once I've answered everything, format my answers back into this exact structure:

**What framework?**
→ [my answer]

**What CSS approach?**
→ [my answer]

**What animation library if any?**
→ [my answer]

**Any CMS needed?**
→ [my answer]

**Where does it deploy?**
→ [my answer]

**Any other specific packages or libraries you want used?**
→ [my answer]

Start by introducing yourself briefly and asking the first question.
```

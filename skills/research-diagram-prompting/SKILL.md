---
name: research-diagram-prompting
description: Use when a user wants to generate an academic/research figure with an image model (Gemini / Nano Banana, gpt-image, etc.) — architecture diagrams, method overviews, framework/pipeline figures — or asks to turn a paper's method section, abstract, or figure caption into an image-generation prompt or a rendered figure.
---

# Research Diagram Prompting

## Overview

Produce a publication-quality method diagram (or a paste-ready prompt for one) using a three-pass pipeline distilled from PaperBanana (Retriever→Planner→Stylist→Critic): **Plan** semantics, **Style** with conference aesthetics, **Critique** the rendered result. Vague specs make figures worse, not better — every element gets concrete values.

## Inputs

Need: (1) method description (section, abstract, or user's explanation), (2) figure caption or intent. If the caption is missing, draft one and confirm scope with the user — the caption bounds what the diagram includes.

## Pass 1 — Plan (semantics)

List every component the figure must show, its inputs/outputs, and the flow order. Choose one organizing metaphor (left-to-right pipeline, cycle, layered stack, hub-and-spoke, macro-micro zoom). Reasonable simplification is fine; omitting or hallucinating components is not.

## Pass 2 — Style, then compose the prompt

Read [style-guide.md](style-guide.md) for palette, shape, line, and typography defaults, and pick the domain vibe (agent/LLM = illustrative with robot avatars; CV/3D = geometric; theory = minimal grayscale + one accent).

The prompt block is **flowing prose — an art director's brief, not a spec sheet**. Image models compose one coherent scene from continuous description; a fragmented outline yields a fragmented, unstyled render. The block reads as:

- **An opening sentence or two**: "Render an image based on the following detailed description. Do not include any figure title, figure number, or caption text inside the image." plus aspect ratio (default: wide 16:9 landscape) and the global style — domain vibe, pure-white background, flat 2D vector, sans-serif typography.
- **One paragraph per zone, in reading order**: name the zone and its rough share of the canvas, then describe each element inside it with specs woven into the sentences — exact label text, shape + corner radius, pastel fill hex + a stronger same-hue border hex and pt weight (never a saturated solid fill with white text), icon or avatar, sub-labels with example micro-content. Describe each arrow in the sentence where it leaves its element: solid/dashed, color, weight, and its on-arrow label (dashed is reserved for feedback/auxiliary flow).
- **A closing paragraph**: typography (bold sans-serif module labels; math variables like τ, L, x italic serif), generous whitespace, no legend box, and the composition filling the full canvas edge to edge.

Register example — weave specs into the scene like this, not into bullet lists:

> "…at the top-right of the container, the 'Planner Agent' — a cute 2D robot holding a clipboard — sits in a rounded rectangle (corner radius 8px) with pale mint fill #E0F2F1 and a 1.5pt teal #2A9D8F border; below it hangs a small white checklist card reading '1. impute → 2. dedup → 3. normalize', and a solid dark-grey 2pt arrow curves from the Planner down to the Executor, labeled 'plan' in small italic text."

## Delivery — render it yourself, or hand off

**If your harness has a native image-generation tool** (e.g., Antigravity CLI): call it with the prompt block, look at the rendered image, and run Pass 3 yourself. Iterate up to 3 rounds or until a critique passes clean; if a re-render fails or looks worse, keep the previous best image (rollback). Deliver the final image together with the final prompt block so the user can re-render or tweak later.

**If no image tool is available** (e.g., Claude Code): deliver the fenced prompt block for the user to paste into Gemini / Nano Banana, followed by 2–3 sentences telling them to bring the rendered image back for the critique loop.

## Pass 3 — Critique (on each render)

Check in order: fidelity to the method text, in-image typos (the most common failure), caption/title leakage, correctness of any illustrative examples, clutter/flow clarity. Then revise the prompt **incrementally** — patch the affected element specs, don't rewrite — and re-render (or hand back the updated block). Stop when a check passes clean.

## Scaling with subagents

For multiple figures (or paper + several plots), dispatch one subagent per figure with this skill path and the method text; each returns its prompt block (and image, if rendering is available). Run Pass 3 yourself so critique quality stays consistent.

## Common mistakes

| Mistake | Fix |
|---|---|
| Spec-sheet prompt (ALL-CAPS headers, numbered element lists) | Flowing prose paragraphs; the model paints a scene from description |
| Saturated solid fills with white text | Pastel fill + stronger same-hue border, dark text |
| Title/caption inside the image | Preamble forbids it; captions live in the paper |
| "soft blues" / "muted palette" | Hex codes + opacity, per element |
| All arrows identical | Solid = main flow, dashed = feedback/auxiliary; label each |
| Hedged specs ("shadows or none") | Decide; every ambiguity is a coin-flip at render time |
| Rewriting the whole prompt after critique | Incremental patches preserve what already renders well |
| Endless re-render loop | Max 3 critique rounds; roll back to the best previous render |

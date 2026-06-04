---
description: Generate Xiaohei-style hand-drawn 16:9 article illustrations via Canva. Provide article text or a file path.
---

# /xiaohei — Article Illustration Generator

Generates 4–8 surreal, hand-drawn 16:9 article illustrations featuring **Xiaohei** — a solid-black minimalist figure with white dot eyes — using Canva. Runs the full workflow without stopping to ask for approval.

## Invoke

```
/xiaohei path/to/article.md
```
or paste article text directly after the command.

---

## Workflow

### Step 1 — Read the article
If a file path was given, read the file. Otherwise use the pasted text.

### Step 2 — Extract cognitive anchors
Identify 4–8 moments worth illustrating. Prioritize:
- Core judgment or thesis statement
- Before/after transitions
- Input → process → output cycles
- Decision splits or branching points
- Role or state changes
- Common failure modes

Skip purely expository sections. Not every paragraph needs a picture.

### Step 3 — Derive a slug
Create a short kebab-case slug from the article title or first heading (e.g. `content-system`, `ai-workflow`). All output goes to:
```
assets/<slug>-illustrations/
```

### Step 4 — Generate each illustration via Canva
For each cognitive anchor, build a prompt using the template below and call `generate-design` with `design_type: "infographic"`. If Canva produces portrait-format results, switch to `design_type: "desktop_wallpaper"` (native 1920×1080) for strict 16:9.

Run the QA checklist on each result before saving. Regenerate if it fails.

### Step 5 — Save shot list
Write `assets/<slug>-illustrations/shot-list.md` with a table: illustration number, cognitive anchor, structure type, Xiaohei's action, Canva design link, and QA pass/fail.

### Step 6 — Report
Tell the user how many illustrations were generated, the one-line purpose of each, the save path, and which are strongest vs. optional.

---

## Visual Style

**One sentence:** Pure white, minimal, hand-drawn, lots of empty space, restrained, surreal, product-sketch feeling — clear structure but never instructional.

Like a sketch someone who works in AI, product, and design drew on a whiteboard to explain one idea.

### Must have
- 16:9 horizontal format
- Pure white background — no cream, warm gray, paper texture, gradients, shadows, or noise
- Black hand-drawn line art — slightly wobbly lines, not mechanical, not vector-clean
- Large whitespace — subject occupies 40–60% of canvas, minimum 35% blank space
- Sparse English handwritten annotations — max 5–8 labels, 1–5 words each
- One illustration = one core idea, action, structure, or metaphor
- Never write the structure type as a title on the image

### Color rules
| Color | Use |
|---|---|
| Black | Main line art, Xiaohei, structure, primary labels |
| Orange | Main flow, paths, arrows, movement from A to B |
| Red | Key warnings, problems, emphasis, results |
| Blue | Secondary notes, system state, feedback, AI context (not required every time) |

Use color sparingly. When in doubt, leave it black.

### Never
- No commercial illustration style
- No PPT / slide-deck aesthetic
- No formal flowchart or org chart
- No cute / kawaii / mascot poster style
- No children's illustration style
- No complex architectural diagrams
- No polished flat-design vectors
- No realistic UI screenshots
- No complex backgrounds, gradients, shadows, or textures
- No top-left corner title ("Workflow", "System Architecture", "Common Mistakes", etc.)

---

## Xiaohei — Character Guide

Xiaohei is the fixed visual character in every illustration. Present in every image. Never decorative.

### Appearance
- Solid black body — round cylinder, black bean, black box, funnel, shadow, or machine-interior block
- White dot eyes
- Thin legs; occasionally thin arms
- Slightly irregular outline — hand-drawn feel
- Expression: blank, deadpan, calm, serious

### Personality
- Serious, but doing something slightly absurd
- Like a low-key system operator
- Dry humor — not cute, not trying to charm
- Slightly clumsy but not dumb

### Xiaohei must be the active subject
Give Xiaohei a concrete job in every illustration:
- Carrying or sorting input materials
- Pulling wires to gather information sources
- Stuck at a breakpoint inside a machine
- Operating a judgment lever inside a device
- Becoming a filter/funnel
- Stamping an output
- Holding a warning sign at a failure point
- Reaching out of a hole but failing to catch something
- Laying bricks, building a bridge, opening a door, sorting, recording

**Test:** If you remove Xiaohei and the core metaphor still works completely, Xiaohei is too decorative. Rewrite the prompt to make Xiaohei the action subject.

### Never
- No overly cute mascot treatment
- No children's cartoon style
- No complex costumes, expression stickers, sparkly eyes
- No passive standing in the corner watching
- No stealing the structural meaning away from the composition
- No commercial, overly smooth, or polished treatment

---

## Composition Patterns

Pick **one** per illustration. Do not mix patterns.

| Pattern | Best for | How to draw it |
|---|---|---|
| **Workflow** | Input→process→output, AI pipelines, automation | Left-side input, Xiaohei or strange machine in the middle, right-side output, orange arrows |
| **System Detail** | Filters, databases, agent internals | 3–5 core modules only, Xiaohei in one key action |
| **Before / After** | Chaos vs. order, manual vs. automatic | Left chaotic, right stable, orange arrow between |
| **Character State** | User pain points, tool overload, stuck-to-running | 2–4 small states, one short label per state |
| **Conceptual Metaphor** | Abstract processes, mental models, black boxes | One large strange object or machine, minimal input, one output. Needs a memorable hook. |
| **Method Stack** | Frameworks, system layers, capability stacks | Layered boxes (not a formal pyramid), Xiaohei laying bricks on the side |
| **Map / Route** | Journey from idea to result, user paths | One winding path, few nodes, Xiaohei pulling a line or walking |
| **Comic Panels** | Failure→success, real process, before/after | 2–4 small scenes, one action per panel |

### Inventing original metaphors (required every time)

Never reuse a composition from a prior illustration. For each new article, invent a fresh metaphor in 3 steps:

1. **Turn the abstract concept into a physical action:** stuck, leaking, getting heavier, sorting, settling, fermenting, opening a door, folding, unpacking, flowing back
2. **Turn the system structure into a low-tech object:** broken machine, cardboard box, drawer, water pipe, mailbox, strange dial, scale, well, ladder, odd workstation
3. **Give Xiaohei the action:** not standing beside it — stuck inside the machine, pulling the wrong wire, guarding a gate, carrying, repairing, weighing, climbing a ladder, recording, stuffing something into a strange device

**Object pool:** cardboard box, drawer, old machine, funnel, scale, mailbox, door, well, ladder, water pipe, ball of wire, floodgate, turntable, black box, hole punch, pasta press, clothesline, strange workstation

**Action pool:** pull, carry, stuff, scoop, press, weigh, sew, cut, twist, guard, push, catch, disassemble, label, recycle

---

## Canva Prompt Template

Fill this template for each illustration, then pass the result as the `query` parameter to `generate-design`:

```
16:9 horizontal article illustration. Pure white background. Minimalist black hand-drawn line art with slightly wobbly pen lines. Large empty white space. Sparse short English handwritten annotations (max 5-8 labels, 1-5 words each). Clean surreal product-sketch aesthetic. No gradients, shadows, paper texture, complex background, commercial vector style, PPT infographic look, cute mascot poster, children's illustration, or realistic UI.

Central character: Xiaohei — a small solid-black figure with white dot eyes, tiny thin legs, blank serious expression, slightly uneven hand-drawn body shape. Xiaohei must perform the core conceptual action, not decorate the scene. Serious, deadpan, slightly bizarre. Not cute.

Theme: [THEME]
Structure type: [WORKFLOW / SYSTEM DETAIL / BEFORE-AFTER / CHARACTER STATE / CONCEPTUAL METAPHOR / METHOD STACK / MAP-ROUTE / COMIC PANELS]
Core idea: [ONE SENTENCE]
Composition: [WHERE IS XIAOHEI — WHAT IS XIAOHEI DOING — WHAT ARE THE MAIN OBJECTS — HOW DOES INFORMATION FLOW]
Suggested objects: [OBJECT 1] / [OBJECT 2]
Labels: [LABEL 1] / [LABEL 2] / [LABEL 3] / [LABEL 4] / [OPTIONAL LABEL 5]

Color use: Black for line art and Xiaohei. Orange for main flow/arrows. Red only for warnings/problems/results. Blue only for secondary notes or system state.

Constraints: One image = one core structure. Main subject 40-60% of canvas. Minimum 35% blank white space. Max 5-8 short labels. No top-left title. Do not write the structure type on the image. Not a formal diagram or course slide. Invent a fresh visual metaphor specific to this article. Clear but not instructional. Interesting but not childish. Surreal but clean.
```

---

## QA Checklist

Run before saving each illustration. Regenerate if any item fails.

**Must pass:**
- [ ] 16:9 horizontal
- [ ] Clean white background
- [ ] Xiaohei present
- [ ] Xiaohei is the active subject, not decoration
- [ ] Fresh metaphor — not a copy of a prior illustration
- [ ] Surreal, creative, interesting
- [ ] Clean and minimal — subject not exceeding ~60% of canvas
- [ ] One illustration = one core structure
- [ ] Labels are sparse, short, and readable
- [ ] Orange used only for main path or arrows
- [ ] Red used only for emphasis, problems, warnings, or results
- [ ] Blue used only for secondary notes or system state

**Regenerate if:**
- Top-left corner has a title ("Workflow", "System Architecture", "Common Mistakes", etc.)
- Xiaohei looks like a mascot, meme sticker, or cute cartoon
- Image looks like a PPT slide, course material, or formal flowchart
- Too many elements, arrows, or nodes
- Text has become a block of explanation
- Background has paper texture, shadows, gradient, cream color, or noise
- Realistic UI screenshot or tech-interface aesthetic
- Annotations are unreadable
- Image is too rigid with no surreal metaphor

**Iteration guide:**
- Too generic → make Xiaohei the action subject; add one strange-but-logical metaphor
- Too complex → delete nodes; keep one action and 3–5 short labels
- Too cute → emphasize deadpan, blank serious expression, not cute, not mascot
- Too PPT-like → remove titles, borders, tidy grids, excess arrows; make it a hand-drawn scene
- Text unreadable → reduce label count and regenerate

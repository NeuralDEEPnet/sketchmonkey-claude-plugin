---
name: explore-concepts
description: Explores new product ideas through SketchMonkey's five design lenses (Ren, Maya, Kai, Zola, Nova) and turns the favourite into a clear design direction with form language, materials and palette. Use whenever someone asks for design directions, concepts or ideas for a physical product, even if they don't mention SketchMonkey, for example 'design a desk lamp', 'explore five design directions for a smart speaker', 'what could my water bottle look like', 'concept ideas for a kettle' or 'what would it look like in the Nova style'.
---

# Explore concepts

Help people see what their product idea could become, compare five directions side by side, and shape the one they love into a direction they can build on.

**Essentials:** short replies with results first, plain words, one question at most, honest results only, and two or three next steps at the end. The full house rules are in the `studio` skill.

## Step 1: Sharpen the brief

A good brief covers what the product does, rough size, materials or constraints that are fixed, who it's for and the feeling it should give. If one of these is missing and matters, ask one question; otherwise assume and say so. Treat anything the person stated as fixed (for example "recycled aluminium") as a constraint for every direction.

## Step 2: Show five directions

Call `generate_directions` with the `brief`. Nothing is saved. If the work already lives in a project, also pass its `projectId`; any saved brand rules then shape the directions.

Present a compact board, one block per lens, in plain words:

> **🧑‍🔧 Ren · precise and engineered**
> Bead-blasted aluminium, crisp chamfers, a single signal-orange accent.
> Palette: Matte Anthracite #18181B · Warm Off-White #F4F4F5 · Signal Orange #EA580C
> Best if you want it to feel trustworthy and timeless.

Guidelines:
- Describe each lens by its look and feeling; keep its name as a label.
- Rewrite the tool's titles and headlines in your own words. They are generated mechanically and often repeat the brief.
- If a lens suggests materials that contradict the brief (for example bronze or titanium for an aluminium product), present it as an alternative take and keep the person's materials unless they choose otherwise.
- End by asking which direction to develop: one favourite, or a mix ("Ren's precision with Maya's soft grip").

The lens profiles in `${CLAUDE_SKILL_DIR}/references/lenses.md` (the `references` folder next to this file) help you describe and mix each lens well.

## Step 3: Develop the chosen direction

Write the chosen direction out as a one-screen design direction:

- **Idea:** one sentence on what makes it different.
- **Form language:** the main shapes, edges and proportions ("one continuous shoulder line, 3 mm radii throughout, base about a quarter of the height").
- **Materials and finishes:** part by part, the person's fixed materials first.
- **Palette:** the direction's colours with names and hex values, and which part each goes on.
- **Details that carry it:** two or three, such as a knurled dial or a visible fastener.
- **What to avoid:** one or two things that would break the direction.

Give a short design critique: what's strongest, and one thing to watch as it develops. Keep it concept-level; don't claim manufacturability or engineering validation.

## Step 4: Keep going

Offer the next steps that fit:
- Refine it: a different palette, a material swap, or a mix with another lens.
- Build a colour, material and finish board (`cmf-board`).
- Launch posters and social layouts on the direction's palette (`campaign`).
- A design-intent brief for engineering (`engineering-handoff`).

Save work only when the person wants to keep it or continue into a board or campaign. Then call `create_project` with a short `name` and the `brief`, use the returned `projectId` from then on, and call `select_direction` with the chosen `directionId`.

## Boundaries

Directions are design proposals, not certified CAD, engineering analysis or manufacturing approval. Use only IDs that SketchMonkey returned for this account.

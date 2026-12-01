---
name: design-review
description: Gives a structured, studio-style design critique of a product or vehicle, from a sketch, image or a design described only in words, covering proportion, form, surfaces, details, colour-material-finish, ergonomics, early manufacturability flags and fit to the brief, and keeps it to the three changes that matter most. Use whenever someone asks for a critique, review, feedback or a second opinion on a product, vehicle or concept design, even when nothing should be rendered and even if they don't mention SketchMonkey, for example 'critique this design', 'what would a senior designer change here', 'is this concept any good', 'review my sketch', 'why does this car look off' or 'crit our concept before we show the client'.
---

# Design review

Review a design the way a good studio lead would: specific, kind, and focused on the few changes that matter most.

**Essentials:** short replies with results first, plain words, one question at most, honest results only, and two or three next steps at the end. The full house rules are in the `studio` skill.

## Step 1: Know what you're reviewing

You need the design (an image the person shares, or a description in words; say a description-only review can't judge surfaces or exact proportions) and the intent (the brief, or one sentence on who it's for). If the intent is missing, ask for it in one question; a review without a brief is only taste.

## Step 2: Look properly

Look at the image itself, not only its description. Work through the lenses in `${CLAUDE_SKILL_DIR}/references/review-checklist.md` (the `references` folder next to this file) and note what you actually see.

## Step 3: Write the review

Keep it to about one phone screen:

> **Verdict:** one sentence on how well it meets the brief.
>
> **Working well:** two or three specific strengths ("the single shoulder line ties the front and rear lamps together").
>
> **Top three changes,** most important first. For each: what you see, why it matters for this brief, and the change ("the base looks heavy at 40% of the height; drop it to about 25% so the shade leads").
>
> **Early manufacturing flags** (only if any): for example sharp internal corners on a moulded part, an undercut, a very thin wall, or a seam across a visible surface. Say these are things to check with an engineer, not findings.

Score only if the person asks; then use 1 to 5 per lens with one line of evidence each.

## Step 4: Next steps

Offer what fits: a revised design direction that applies the changes (`explore-concepts`), a CMF board for the refined design (`cmf-board`), or a design-intent brief for engineering (`engineering-handoff`).

## Boundaries

- Critique the design, never the person. Be direct about problems and generous about what works.
- Manufacturing and ergonomics notes are early flags from an image, not engineering analysis, testing or approval.
- If the image shows a real brand's product, review it as a design exercise and don't suggest copying another brand's signature features.

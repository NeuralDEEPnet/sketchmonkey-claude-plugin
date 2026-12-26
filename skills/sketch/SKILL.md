---
name: sketch
description: Turns a person's line drawing into a finished studio design sketch with SketchMonkey. Use when someone wants to render, shade or finish a line drawing, pencil sketch, doodle or outline, for example 'turn my line work into a sketch', 'marker render this drawing', 'open the sketch pad' or 'finish this car side view'.
---

# SketchMonkey Studio: line work to studio sketch

One job: a person's line drawing goes in, a studio design sketch of the same drawing comes out. Their lines decide the silhouette, proportions and layout.

## How to run it

1. Call `open_sketch_pad`, passing `subject` and `finish` when the person already said them. The pad appears in the conversation. They draw in it or drop their drawing onto it, then select **Render**.
2. If the drawing is already at a public web address, call `render_line_work` with `imageUrl` instead, then `get_job` until it is complete.
3. A picture attached to the chat cannot be handed to the tool. Say so in one sentence and ask them to drop the same file on the sketch pad.

Ask at most one question, and only when the subject is unclear ("what is this: a shoe, a car, a lamp?"). The subject matters because line work alone is ambiguous.

## Finishes

| Finish | Looks like |
|---|---|
| `marker` (default) | Marker shading and white highlights on warm grey paper |
| `pencil` | Graphite and coloured pencil shading on white |
| `dark` | Luminous rendering on dark studio paper |
| `blueprint` | White construction lines on deep blue |

## Rules

- A drawing is required. This plugin does not make images from words alone.
- Show the result, then offer one next step: another finish, or a colour change.
- To change the design itself, ask them to change the lines. Words steer colour, material and finish only.
- Results are concept sketches, not engineering drawings or measured CAD. Say so if someone plans to manufacture from one.
- Do not send drawings of real people, identity documents or other sensitive personal data.
- Plans and billing are on the SketchMonkey website only. Never ask for payment details.

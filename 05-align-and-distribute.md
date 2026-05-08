# 05 — Align and distribute

## What it does

When you have multiple objects selected, the alignment buttons in the
**right panel** (top section) snap them into relationship with each other:

- **Align left / center / right** (horizontal)
- **Align top / middle / bottom** (vertical)
- **Distribute horizontal / vertical spacing** — equalize the gaps between
  objects
- **Tidy up** (the magic-wand icon) — a one-click "make this look right"
  that aligns and distributes in one shot

Aligning a *single* object aligns it to its parent. Aligning *multiple*
objects aligns them to each other (using the bounding box of the
selection by default).

## When you'd use it vs auto layout

- **Auto layout**: the objects are *children of the same parent* and
  their layout is part of the parent's structure. Permanent.
- **Align/distribute**: a one-time tidy-up of free-form positioned
  objects. Doesn't update if you change one of them later.

In modern Figma, prefer auto layout for production layouts and
align/distribute for ad-hoc cleanup or for things outside auto layout
(decorative composition, illustration).

## Try it — three buttons, evenly spaced (no auto layout)

- [ ] On the `Components` page, somewhere outside `Resizable Demo`, drag
      out a 800×200 frame. Name it **`Align Demo`**. Don't add auto
      layout to it — that would defeat the exercise.
- [ ] Inside it, create three small frames roughly 100×40 each. Give
      them different fills so you can tell them apart. Place them messily
      at different X and Y positions inside `Align Demo`.
- [ ] Select all three (drag a marquee or Shift-click).
- [ ] In the right panel, click **Align vertical centers** (the icon
      that looks like a horizontal line through three rows). All three
      now share a Y position.
- [ ] Click **Distribute horizontal spacing**. The horizontal gaps
      between them equalize.
- [ ] Bonus: **before** doing the explicit Align + Distribute steps
      above (or after un-doing them), with the three frames still
      messily placed, find **Tidy up** (the magic-wand icon) in the
      right panel and click it. In one step it both aligns the
      selection and equalizes the gaps. Note: the Tidy up button is
      **greyed out** when there's nothing to tidy (i.e. your elements
      are already aligned and evenly distributed) — to try it again,
      manually nudge one of the frames first so they're misaligned.

## Try it — center a single object in its parent

- [ ] Inside `Resizable Demo` (from chapter 04), select the `Badge`
      circle.
- [ ] Click **Align horizontal centers** in the right panel. The badge
      centers horizontally inside the parent frame.
- [ ] Click **Align vertical centers**. Now it's smack in the middle.
      Reset its constraints to **Center / Center** if you want it to
      stay centered when the parent resizes (otherwise it'll keep
      whatever constraints you set in chapter 04 when you resize).

## Checkpoint

`Align Demo` frame has three colored mini-frames evenly distributed and
vertically centered. Say "done with 05" if you'd like a check.

## Common pitfalls

- **Alignment is greyed out.** You probably have one object selected.
  Alignment-to-parent works on a single selection; alignment-to-others
  needs at least two selected.
- **Distribute spacing produces weird gaps.** Distribute uses the
  bounding boxes of your objects; if one object has invisible padding
  (an outer frame larger than its visual content) the gaps will look
  uneven. Inspect bounding boxes.
- **You wanted spacing equality forever.** Use auto layout instead —
  alignment is a one-shot operation.

## Further reading

- [Align objects in a design](https://help.figma.com/hc/en-us/articles/360039956914-Align-objects-in-a-design)
- [Tidy up](https://help.figma.com/hc/en-us/articles/360040450253-Adjust-alignment-rotation-and-position)

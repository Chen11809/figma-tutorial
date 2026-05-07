# 04 — Constraints

## What they are

Constraints describe what happens to a child when its **parent frame
resizes**. Each child has an X-axis constraint and a Y-axis constraint:

- **Left** / **Right** / **Center** / **Left and Right (stretch)** / **Scale** — for X
- **Top** / **Bottom** / **Center** / **Top and Bottom (stretch)** / **Scale** — for Y

Roughly equivalent to CSS `position: absolute` + `top/right/bottom/left`
combinations.

## When you reach for them

**Auto layout vs constraints — when to use which:**

- **Auto layout**: the children are arranged sequentially (a row, a column,
  a stack). Most UI lists, toolbars, cards — auto layout.
- **Constraints**: the child is positioned freely inside the parent and
  needs to *stick* to a particular edge or scale with the frame.
  Hero images, full-bleed backgrounds, decorative elements pinned to a
  corner, sticky headers in a non-auto-layout frame.

In modern Figma, you'll use auto layout most of the time. Constraints come
back into play when you have a free-form composition.

Constraints are **ignored** by children of an auto layout frame — auto
layout governs their position completely.

## Try it — pin a header to the top of a resizable frame

We'll build this on the `Components` page so we don't disturb the mobile
layout.

- [ ] Switch to the `Components` page (left panel).
- [ ] Press **F**, drag a 600×400 frame somewhere on the canvas. Name it
      **`Resizable Demo`**. **Make sure it does NOT have auto layout** —
      if it does, select it and press **Shift + Alt + A** to remove.
- [ ] Inside it, draw a rectangle that runs across the full width: select
      the frame, press **R**, drag a rectangle from `(0,0)` to roughly
      `(600, 64)` of the frame. Give it a fill (any color). Rename to
      **`Header`**.
- [ ] With `Header` selected, look in the right panel for the
      **Constraints** section. Set X to **Left and right** (the icon
      with two arrows pinning both sides) — this stretches the header
      with the frame. Set Y to **Top** (the single arrow at the top).
- [ ] Now resize the `Resizable Demo` frame. Grab a side handle and drag.
      The header should stretch horizontally and stay glued to the top.
      Drag the bottom handle — header stays at the top, doesn't move.

## Try it — pin a badge to the top-right corner

- [ ] Inside `Resizable Demo`, press **O** and drag a small circle
      (~32×32) somewhere near the top-right area. Rename to **`Badge`**.
- [ ] Set its constraints: X = **Right**, Y = **Top**.
- [ ] Resize the parent frame in any direction. Badge stays at the
      top-right offset you originally placed it at.

## Checkpoint

`Components` page contains a `Resizable Demo` frame (no auto layout) with
two children: a `Header` (stretches with the frame) and a `Badge` (sticks
to top-right). Resizing the frame shows the constraints working. Say
"done with 04" and I'll verify.

## Common pitfalls

- **Constraints "don't work"** — your parent has auto layout. Auto layout
  overrides constraints. Either move the child out of the auto layout
  parent, or remove auto layout from the parent.
- **The wrong corner is being held**. Constraints are read from the
  child's *current* position in the parent — Figma uses the closest edge
  by default when you set "Left", "Right", etc. If you place the child at
  X=10 from the left and set X="Right", Figma flips the reference and
  your child snaps to 10px from the right. Verify by resizing.
- **Scale constraint** scales the child proportionally to the parent's
  resize delta. Useful for hero images. Rare for UI controls.

## Further reading

- [Set constraints in a design](https://help.figma.com/hc/en-us/articles/360039957934-Set-constraints-in-a-design)

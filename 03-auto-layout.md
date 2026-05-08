# 03 — Auto Layout

This is the single most important Figma feature for a beginner to master.
It's what separates "designs that look right" from "designs that *behave*
right when you change something."

## The mental model

Auto Layout makes a frame size itself based on its children, with explicit
**direction** (horizontal or vertical), **gap** between children, and
**padding** at the edges.

If you've used CSS flexbox, you already know it:

| Figma term | CSS equivalent |
|---|---|
| Auto layout direction (vertical / horizontal) | `flex-direction: column` / `row` |
| Gap | `gap` |
| Padding | `padding` |
| Hug contents | `width: fit-content` |
| Fill container | `flex: 1` / `width: 100%` |
| Fixed width | `width: 200px` |
| Alignment (the 9-dot grid) | `justify-content` × `align-items` |

If you haven't used flexbox: auto layout is "this frame is a row of stuff,
or a column of stuff. The stuff has gap between it. The frame has padding
around it. When stuff changes size, the frame adjusts."

## The three sizing modes

Every dimension (width, height) of an auto-layout frame, and of its
children, is one of:

- **Hug contents** — size matches what's inside (fit-content).
- **Fill container** — stretch to fill parent's available space (flex: 1).
- **Fixed** — explicit pixel value.

You'll use these constantly. Internalize them.

## Try it — make the button auto-size to its label

- [ ] Select your `Button` frame.
- [ ] Press **Shift + A** to add auto layout. The frame snaps to fit its
      children with default padding.
- [ ] In the right panel, set:
      - **Direction**: horizontal
      - **Padding**: vertical `12`, horizontal `20` (the two-input
        padding control)
      - **Gap**: `8` (will matter when you add an icon)
      - **Alignment**: center-center (the middle dot in the 3×3 grid)
- [ ] Both the Button's W and H should now read **Hug**. If not, click
      the W or H value and pick "Hug contents" from the dropdown.
- [ ] Now double-click the text to edit it. Change "Click me" to
      "Submit application" — the button should grow horizontally to fit.
      Change it to "Go" — it should shrink. **This is the win.**

## A second exercise — vertical stack

- [ ] On the `Home Screen` frame, press **Shift + A** to add auto layout
      to it (yes, frames-of-frames work).
- [ ] Direction: **vertical**, padding `24` vertical / `24` horizontal
      (both fields in the two-input padding control), gap `16`.
- [ ] **Try the "individual padding" toggle** in the auto-layout panel
      (a small icon in the corner of the padding control). The default
      view shows **two** inputs — vertical (top + bottom) and horizontal
      (left + right). Toggle it on → the control expands to **four**
      inputs so you can set top, right, bottom, left independently
      (e.g. `top: 48` for a status bar, `bottom: 24` for the home
      indicator). Toggle it off → it collapses back to **two**, and any
      asymmetry is lost (top and bottom both pick up whatever value is
      now in the vertical field). Useful when a frame's padding
      genuinely isn't symmetric (almost every real screen).
- [ ] Drag your `Button` to the top of the children list (Layers panel).
- [ ] Press **Shift + A** with `Home Screen` selected, then **R** and
      drag a 200×60 rectangle inside it. Notice it lands neatly under
      the button with the gap you set.
- [ ] Duplicate the button (Ctrl+D / Cmd+D) a few times. Watch the parent
      space them out automatically.

## Checkpoint

`Home Screen` has auto layout vertical, contains a `Button` and at least
one other child stacked under it. The Button itself has horizontal auto
layout and Hugs its text. Say "done with 03" and I'll inspect.

## Common pitfalls

- **You added auto layout but children are stacked weirdly.** Check the
  direction (horizontal vs vertical) and the alignment grid. Re-arrange
  children in the Layers panel — auto layout uses Layers-panel order to
  decide rendering order.
- **Your button shrinks to nothing.** Check that the text inside has
  width set to "Hug contents," not "Fill container" — otherwise it
  collapses when the parent doesn't enforce a width.
- **Removing auto layout**: select frame, **Shift + Alt + A**.

## Further reading

- [Explore auto layout properties](https://help.figma.com/hc/en-us/articles/5731482952599-Explore-auto-layout-properties)
- [Resize, fit, and fill in auto layout](https://help.figma.com/hc/en-us/articles/13838886929559-Resize-fit-and-fill-with-auto-layout)
- 9-minute video: [Auto Layout — Config 2022](https://www.youtube.com/watch?v=KnR1WIiEnOA) (still accurate)

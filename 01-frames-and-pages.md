# 01 — Frames, layers, and pages

## The mental model

- A **page** is a top-level division within your file. Think of pages as
  separate canvases that share the same file (e.g. one page per platform,
  or one per feature).
- A **frame** is a container on the canvas. It has size, position, and
  can hold child layers. Frames are the unit you actually design *into* —
  almost everything you build will live inside a frame.
- A **layer** is anything in the Layers panel: a frame, a shape, a text
  box, a group, a component instance. The word is loose — strictly
  speaking, every object on the canvas is a layer.

A frame is roughly equivalent to:

- An **artboard** in Illustrator/Sketch — except it can also be nested.
- A `<div>` in HTML — except it has a fixed size by default.
- A window/widget in Qt — it's a container with layout behavior.

If you're tempted to draw straight onto the canvas without a frame, don't.
Frames are how Figma knows what to clip, what to export, and where to apply
auto layout. Always design *inside* a frame.

## Frame vs Group (important)

Both contain children. The difference:

| | Frame | Group |
|---|---|---|
| Has its own size/position | Yes | No (size is the union of children) |
| Can clip overflow | Yes (toggle) | No |
| Can have auto layout | Yes | No |
| Can have constraints applied to children | Yes | No |
| What I'd default to | **This** | Rarely |

**Use frames by default.** Groups are a legacy convenience for "just bundle
these together visually."

## Try it

- [ ] In `tutorial.fig`, open the **Pages** section in the left panel
      (click the disclosure arrow next to "Page 1" if collapsed).
- [ ] Rename **Page 1** to **`Mobile`** (double-click the name).
- [ ] Press **F** to grab the Frame tool. In the right panel, you'll see a
      list of **frame presets** (iPhone, Android, Desktop, etc.).
- [ ] Click **iPhone 14 & 15 Pro** under "Phone" — Figma drops a
      375×852 frame onto the canvas. (Any iPhone preset is fine; we'll
      treat it as 375×812 conceptually.)
- [ ] Double-click the frame's name in the layer list and rename it to
      **`Home Screen`**.
- [ ] Add a second page: at the bottom of the Pages list, click the **+**
      that appears on hover. Name it **`Components`** — we'll use it later.

## Checkpoint

Your file should now have:

- Two pages: `Mobile` and `Components`
- On the `Mobile` page, one frame named `Home Screen`, ~375×812 px

Say "done with 01" and I'll verify via screenshot.

## Common pitfalls

- **You moved something and the layer disappeared.** It's probably outside
  your viewport. Press **Shift + 1** to fit *everything* in your file
  on-screen.
- **You accidentally nested a frame inside another frame.** Look at the
  Layers panel — indented = nested. Drag layers in the panel to re-parent
  them, or cut (Ctrl+X) and paste (Ctrl+V) at the page level.
- **You can't tell a Frame from a Group in the panel.** Frames have a
  "frame" icon (a rectangle outline); groups have a "group" icon (a
  cluster). Convert with right-click → "Frame selection" or
  "Group selection".

## Further reading

- [Frames in Figma](https://help.figma.com/hc/en-us/articles/360041539473-Frames-in-Figma)
- [Pages](https://help.figma.com/hc/en-us/articles/360038511293-Create-pages)

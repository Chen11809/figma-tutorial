# 02 — Shapes, text, and putting them together

## What you can draw

Figma's drawing primitives:

| Tool | Shortcut | What it makes |
|---|---|---|
| Rectangle | **R** | Rectangle (with optional corner radius) |
| Ellipse | **O** | Circle / oval |
| Line | **L** | Single straight line segment |
| Arrow | **Shift + L** | Line with an arrowhead end cap |
| Polygon | (toolbar) | Triangle by default, configurable sides |
| Star | (toolbar) | Star, configurable points |
| Pen | **P** | Custom paths (Bézier) |
| Pencil | **Shift + P** | Freeform paths |
| Text | **T** | Text layer |

For 95% of UI work, you'll only use **R**, **O**, and **T**.

## Properties (right panel)

When you select a layer, the right panel shows:

- **Position & size** — `X`, `Y`, `W`, `H`, rotation, corner radius
- **Auto layout** — see [chapter 03](./03-auto-layout.md)
- **Constraints** — see [chapter 04](./04-constraints.md)
- **Layer** — opacity, blend mode
- **Fill** — background color (or image, or gradient)
- **Stroke** — outline color, weight, position (inside/center/outside)
- **Effects** — shadows, blurs
- **Export** — export settings

You can have multiple fills and strokes stacked on one layer (the small
**+** next to the section header).

## A button is a frame with a rectangle-shaped fill and a text child

Most UI elements you'll build are: a frame, with a fill, possibly a stroke,
and child layers (text, icons) inside. Don't draw a "button" as a single
rectangle — make it a *frame* so you can add padding, auto layout, and
swap children later.

## Try it

Build a static button on the `Home Screen` frame:

- [ ] Make sure you're on the `Mobile` page and have the `Home Screen`
      frame selected (or click anywhere on it).
- [ ] Press **F**, then drag a frame inside `Home Screen`. Roughly
      120×48 is fine.
- [ ] In the Layers panel, rename it to **`Button`**.
- [ ] Give it a fill: in the right panel, click the colored swatch next
      to **Fill** and pick something — say `#4F46E5` (a blue-purple).
- [ ] Set corner radius to `8` — in the right panel's **Appearance**
      section, the rounded-corner icon (you can also independently set
      each of the four corners by clicking the small per-corner icon
      next to it).
- [ ] Press **T**, click inside the `Button` frame, type **`Click me`**.
- [ ] In the right panel under **Text**, set fill to white, font weight
      to **Medium** or **Semi Bold**, size around 16.
- [ ] Center the text by eye for now — we'll fix this properly with
      auto layout in chapter 03.

## Checkpoint

You should have a `Button` frame on `Home Screen`, blue-purple, with white
"Click me" text inside. Say "done with 02" and I'll take a look.

## Common pitfalls

- **Your text layer is *next to* the button instead of inside it.**
  The fix: cut the text (Ctrl+X), select the Button frame, paste
  (Ctrl+V). Or drag the text layer onto the Button in the Layers panel.
- **You drew a rectangle instead of a frame.** Right-click → "Frame
  selection" promotes it to a frame.
- **Your shapes look fuzzy.** Figma uses sub-pixel positioning; toggle
  **Pixel grid** off (View menu) if it's distracting, or snap with
  Shift+drag.

## Further reading

- [Shape tools](https://help.figma.com/hc/en-us/articles/360040450133-Shape-tools)
- [Text in Figma](https://help.figma.com/hc/en-us/articles/360039956434-Add-and-edit-text)
- [Fills, strokes, and effects](https://help.figma.com/hc/en-us/articles/360039956374-Fills-strokes-and-effects)

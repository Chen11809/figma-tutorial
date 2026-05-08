# 06 — Components and instances

This is where Figma starts paying off. Components let you define a UI
element **once** and reuse it everywhere, with edits to the original
propagating to every copy.

## The mental model

- A **main component** (sometimes called the "master" — Figma renamed it)
  is the canonical definition of a UI element. It has a purple diamond
  icon in the layers list.
- An **instance** is a usage of that component — a copy that links back
  to the main. Solid purple diamond icon.
- Edit the main → all instances inherit the change.
- Edit an instance → that one instance gets an **override**, but the
  link to the main is preserved. Other instances are unaffected.

The closest programming analogy:

- Main component ≈ a class definition
- Instance ≈ an instance of that class
- Overrides ≈ instance properties that diverge from the class default
- Resetting overrides ≈ "reset to default"

You'll typically:

1. Build a thing once, refining it.
2. Convert it to a component.
3. Place instances wherever you need it.
4. Edit the main to update all instances.

## Where main components live

By convention, on a dedicated **Components page** (which is why we made
`Components` in chapter 01). You can put them anywhere — Figma doesn't
care — but separating them from your screens keeps your file readable.

When you publish a file as a *library* (paid feature, or via a team),
those main components become available in other files. For now, we'll
just keep them local.

## Try it — turn the Button into a component

- [ ] Switch to the `Mobile` page. Select your `Button` frame inside
      `Home Screen`.
- [ ] **Cut it** (Ctrl+X / Cmd+X).
- [ ] Switch to the `Components` page. **Paste** (Ctrl+V) somewhere in
      empty space. The button lands on this page.
- [ ] With the Button selected, press **Ctrl+Alt+K / Cmd+Option+K**
      (or right-click → "Create component"). The icon flips to a hollow
      purple diamond. It is now a **main component**.

## Try it — place instances back on the Mobile page

- [ ] In the left panel, find the **Assets** tab (top of the panel,
      usually a small icon row). Click it. You should see your `Button`
      listed under "Created in this file" section.
- [ ] Switch back to the **Mobile** page.
- [ ] Drag the Button from the Assets panel onto `Home Screen`. That's
      an **instance**. Drag a second one. And a third. The Layers panel
      shows them with solid purple diamonds.

## Try it — edit the main, watch instances update

- [ ] Switch to `Components` page, select the **main** `Button`.
- [ ] Change its fill to a different color (try `#10B981` — green).
- [ ] Switch to `Mobile`. All three instances are now green. **This is
      the point.**

## Try it — override a single instance

- [ ] On `Mobile`, select one of the three button instances.
- [ ] Double-click into the text and change "Submit application" (or
      whatever yours says) to **"Cancel"**.
- [ ] You've added a *text override* on this instance. The other two
      buttons are unchanged.
- [ ] Now go back to the main on `Components` and change its corner
      radius to `16`. All three instances pick up the new corner radius
      — the text override on the "Cancel" instance stays as-is.

The mental model: **overrides on an instance survive changes to the
main, except for the property you overrode.**

## Resetting an override

Right-click an overridden instance and pick **"Reset instance"** to
re-sync that instance with the main, throwing away your local edits.

## Component properties — overrides with a real API

Direct overrides are ad-hoc: the consumer of an instance digs into its
nested layers and changes whatever they want. That's flexible but messy.
For anything you'd want consumers to vary *predictably*, define it on
the main component as a **component property** — a named, typed knob
that shows up in the right panel of every instance, no nested editing
needed.

There are five property types:

| Type | What it controls | Example use |
|---|---|---|
| **Text** | The string content of a text layer | Button label |
| **Boolean** | The visibility of a layer | "Show icon" toggle |
| **Instance swap** | Which *specific* component fills a fixed slot | Pick from a preset icon set |
| **Slot** | An *open* region the consumer fills with any layers | Card body, drawer content |
| **Variant** | Which variant is shown (covered in chapter 07) | Size, state |

Mental model:

- **Overrides** = "the consumer reaches inside and tweaks whatever."
- **Properties** = "I, the component author, decide which knobs the
  consumer sees, give them names, and the consumer turns those knobs
  from the right panel without ever opening the instance."

Properties are the design-system-grade pattern. Overrides are fine for
exploratory work but get unwieldy at scale.

### A quick taste — turn the button label into a Text property

(You don't have to do this exercise; chapter 07 will exercise component
properties more thoroughly via Variants. Skim and move on, or try it.)

This is a **two-step** flow: first you declare the property on the
component, then you explicitly bind a layer's content to it. The
property by itself does nothing — the binding is what makes the layer
respond to the property's value.

- [ ] **Declare the property.** Switch to the **Components** page and
      select the **Button main component itself** (the hollow purple
      diamond — *not* the text layer inside it). In the right panel,
      find the **Properties** section. Click the **`+`** next to
      "Properties" → choose **Text**. Name the property **`Label`**,
      default value **`Click me`**.
- [ ] **Bind the text layer to it.** With the Button component still
      open, select the **`Click me`** text layer inside it. In the
      right panel, find the text-content field (the box where the
      string `Click me` is shown — typically near the top, under the
      Text section). Next to that field there's a small **apply
      property** icon (looks like a hex / chip shape). Click it and
      pick the **`Label`** property from the menu. The text content
      field now shows the property name instead of a literal string.
      That's the binding.
- [ ] **Try it on an instance.** Go to `Mobile` and select any Button
      instance. In the right panel, you'll see a **Label** input —
      change it without ever entering the instance. The text updates,
      no override needed.

Conceptually:
- *Declare* = "the component now exposes a knob called Label."
- *Bind* = "the text layer's content reads its value from the Label
  knob."

The same declare-then-bind pattern works for `Boolean` (expose a child
layer's *visibility* — toggleable on the instance) and `Instance swap`
(below).

### What "Instance swap" is

Instance swap turns part of a component into a **slot** that the
consumer can fill with any component they choose. The author drops a
placeholder instance into the parent component, exposes that instance
as a property, and now consumers can pick a different component to
plug in from a dropdown — no nested editing, no overrides.

Concrete example: a Button with an icon. Instead of hard-coding which
icon ships with the Button, you put a generic `Icon` placeholder
instance inside the Button and expose it as Instance swap. Each Button
instance can then independently pick `Icon/Star`, `Icon/Heart`, or
whatever else, all from the right-panel property dropdown.

If you've used React/Vue/Qt: it's the **slot pattern** —
`<Button><Icon/></Button>` where `Icon` is whichever component you
pass in.

### Try it — give the Button a swappable icon slot

- [ ] **Make two tiny icon components.** On the **Components** page,
      create a 24×24 frame, fill it with something visible (e.g. a
      green circle drawn with the Ellipse tool, or just a colored
      square). Press **Ctrl+Alt+K / Cmd+Option+K** to convert to a
      component. Rename it **`Icon/Star`** (the slash creates a folder
      grouping in the Assets panel). Duplicate it (Ctrl+D), change the
      content (different color or shape), and rename to
      **`Icon/Heart`**.
- [ ] **Drop a placeholder into the Button.** Still on Components,
      open the Button main component. From the **Assets** panel, drag
      an instance of `Icon/Star` into the Button. Auto layout should
      slot it in next to the `Click me` text with the gap you set in
      chapter 03; if not, drag it to the top of the Button's children
      list so it appears left of the text.
- [ ] **Declare the Instance swap property.** Select the Button main
      component itself. In the right panel's **Properties** section,
      click the **`+`** → choose **Instance swap**. Name it **`Icon`**.
      Default value: the `Icon/Star` instance you just placed.
- [ ] **Bind it.** Select the `Icon/Star` instance *inside* the Button.
      In the right panel, find the **apply instance swap property** icon next to the
      instance / component name field (same shape as the Text-binding
      icon). Pick the **`Icon`** property. The instance is now bound
      to the property.
- [ ] (Optional) **Restrict the choices.** With the Button component
      selected, click the `Icon` property in the Properties section
      and add **Preferred values** — pick `Icon/Star` and `Icon/Heart`.
      Now the dropdown on instances will surface only those two.
- [ ] **Try it on an instance.** Go to `Mobile`, select any Button
      instance. The right panel has an `Icon` dropdown. Switch it from
      `Icon/Star` to `Icon/Heart`. The icon in the button swaps —
      different component, same slot.

Same two-step idea as Text:
- *Declare* = "the Button exposes a slot called Icon."
- *Bind* = "the Star placeholder instance is the layer that fills that
  slot."

Without the binding, you'd see the `Icon` dropdown on instances but
nothing would change when you switched values.

### Slot — the open-content cousin of Instance swap

A **Slot** property is a more flexible relative of Instance swap. Where
Instance swap says "pick *which component* fills this hole," Slot says
"this region is open — drop in whatever layers you want." A consumer
can fill a slot with text, frames, multiple components, or any mix.

Quick comparison:

| | Instance swap | Slot |
|---|---|---|
| Accepts | One instance of a specific component (optionally constrained to a preferred-values list) | Any layers — text, frames, multiple components, mixed groups |
| Best for | Pre-defined choices: icon picker, avatar picker | Open content areas: card body, drawer/modal content, navigation lists |
| Web/UI analogue | Typed prop expecting a component | HTML `<slot>`, React `{children}`, Vue `<slot>`, Qt Quick default property |
| Design-system trade-off | Strong constraint — consumers stay on-system | Weaker constraint — flexible but harder to enforce consistency |

Rule of thumb: if you can list the valid choices, **Instance swap**. If
you can't (or shouldn't), **Slot**.

Slot is a more recent addition to Figma and the exact UI flow for
declaring one has shifted — typically you select a frame/group inside
the main component and convert it to a slot via the **Properties**
panel (`+` → **Slot**). I'd rather punt the click-by-click steps to
[Figma's official slot docs](https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties)
than risk getting them wrong.

## Checkpoint

`Components` page has one main `Button`. `Mobile` page has three
instances of it on `Home Screen`, one of which has overridden text.
Editing the main changes all three. Say "done with 06" and I'll verify.

## Common pitfalls

- **Your pasted Button lands inside another frame** (e.g. `Align Demo`)
  instead of at the page level. Figma's `Ctrl/Cmd+V` picks a parent in
  this priority order:
  1. **The selected layer's container** — if anything is selected,
     paste goes inside its parent (or inside the frame itself if a
     frame is selected).
  2. **The frame under the viewport center** — if nothing is selected,
     Figma drops the paste at the middle of your visible canvas. If a
     frame happens to sit there, the paste lands inside it. This is
     why pressing `Esc` to deselect isn't enough — `Align Demo` keeps
     winning because it's what your viewport is looking at.
  3. **The page** — only if both selection and viewport center are
     empty.

  The reliable workaround is **right-click → "Paste here"**, which
  anchors to your **cursor position** instead of selection or viewport
  — point at empty canvas and the paste lands at page level. Otherwise
  pan the viewport so an empty area is centered before pressing
  Ctrl/Cmd+V.

  Recovery if it already happened: in the Layers panel, drag the
  misplaced layer up out of its current parent and drop it under the
  page's canvas.
- **You see hollow diamond icons in places they shouldn't be.** A hollow
  diamond means *main component*. Hollow diamonds should only live on
  your `Components` page. If one's on `Mobile`, that's the main itself,
  not an instance — undo and try again.
- **You can't drag from Assets panel.** Make sure you're on the Assets
  tab (left panel), not the Layers tab.
- **Editing an instance doesn't update the main.** Correct — that's the
  design. Only edits *to the main* propagate. Right-click the main on
  `Components` and choose **"Show in instances"** to see where it's used.

## Further reading

- [Create main components](https://help.figma.com/hc/en-us/articles/360038663154-Guide-to-components-in-Figma)
- [Use, detach, and reset instances](https://help.figma.com/hc/en-us/articles/360039150413-Detach-an-instance)
- [Component properties](https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties)

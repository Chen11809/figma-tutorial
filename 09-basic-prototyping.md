# 09 — Basic Prototyping

Up to this point everything you've built has been a static graphic. The
**Prototype** tab is where Figma graphics become *clickable* — frames
navigate to other frames, hovers swap variants, buttons change variable
values. It's how you turn a screen mockup into a clickable demo.

A loud caveat first: **a Figma prototype is not real code.** It runs
only inside Figma's Present mode (or via a shared prototype link in the
browser). Anything you build here will need to be re-implemented in
your real codebase to actually ship. The point is fast feedback —
click-throughs for stakeholders, usability tests, design reviews —
not production behavior.

## The mental model

A prototype interaction is an arrow drawn from one layer to another,
with three or four parts:

| Part | What it is | Common values |
|---|---|---|
| **Trigger** | What the user does | `On click`, `On press`, `On hover`, `While pressing`, `On drag`, `After delay`, `Mouse enter/leave`, `Key/gamepad` |
| **Action** | What Figma does in response | `Navigate to`, `Open overlay`, `Close overlay`, `Back`, `Set variable`, `Conditional`, `Open URL` |
| **Destination / effect** | Which frame to show, which variable to set, etc. | A frame, an overlay, a variable + value |
| **Animation** | How the transition looks | `Instant`, `Dissolve`, `Smart animate`, `Move in / out`, `Push`, `Slide` |

A useful rough analogy: each interaction is a one-line event handler.
`OnClick(myButton) → navigate(DetailScreen, smartAnimate)`.

## Where the controls live

The **Prototype** tab sits next to **Design** and **Inspect** /
**Dev Mode**, above the right panel. Switching to it changes the right
panel from layer properties to interaction settings, and adds two
canvas affordances:

- A small **`+`** handle on the right edge of the selected layer.
  Drag it onto another frame to create an interaction.
- A **flag** marker on each top-level frame, indicating the **flow
  starting point** — the frame the prototype begins on when you press
  play. Each "flow" can have one start; you can have multiple flows
  per file.

Run the prototype with **Shift + Space**, or click the **play (▶)
button** in the top-right of the toolbar. **Esc** exits the preview.

## Try it — click the Button to navigate to a second screen

This is a direct continuation of chapter 06's Button work. The Button
component / instances on `Home Screen` are the trigger.

- [ ] **Make a destination frame.** On the `Mobile` page, beside
      `Home Screen`, drag out another iPhone-preset frame
      (`F` → iPhone). Name it **`Detail Screen`**. Put something
      visibly different inside — a big "Details" text label, a
      different background color, a placeholder image — so you can
      tell it apart from `Home Screen` when the prototype runs.
- [ ] **Switch to the Prototype tab** (top of the right panel area).
      Notice the right panel now shows interaction-related sections
      and the canvas now shows the `+` handle and starting-flag
      affordances.
- [ ] **Wire the interaction.** Back on `Home Screen`, select one of
      your Button instances. Grab the `+` handle on its right edge,
      drag it across to `Detail Screen`, and drop. A blue arrow
      appears between them, and an interaction popup opens.
- [ ] **Configure it.**
      - **Trigger**: `On click` (it's the default)
      - **Action**: `Navigate to`
      - **Destination**: `Detail Screen` (auto-filled)
      - **Animation**: try `Smart animate` for a polished morph, or
        `Instant` for the simplest case.
- [ ] **Set the starting frame.** Select `Home Screen`. In the
      Prototype panel (or via the small flag icon next to the frame's
      title), set it as the **Flow starting point**. The flag marker
      appears on the frame's top-left.
- [ ] **Run it.** Press **Shift + Space**, or click ▶ in the toolbar.
      A presentation window opens at `Home Screen`. Click the wired
      Button — it transitions to `Detail Screen`. Press **Esc** to
      exit.

## Try it — wire a back button

A common follow-up: from `Detail Screen`, return to `Home Screen`.

- [ ] On `Detail Screen`, place a small text or icon labeled
      **`Back`** in the top-left. (Quickest: press **T**, type
      "← Back", set fill to a visible color.)
- [ ] In Prototype tab, select the Back element, drag the `+` handle
      back to `Home Screen`. (Alternative: skip the drag, set
      **Action: Back** instead — Figma will navigate to whatever the
      previous frame in the navigation stack was, regardless of
      origin. `Back` is friendlier when you have multiple entry
      points.)
- [ ] Run the prototype again, click the button, then click Back —
      you bounce between the two frames.

## Hover state via variants (preview)

If you have variants on your Button (chapter 07), you can wire a
**hover state** purely in the Prototype tab — no code, no second
component:

1. With the variant component set selected, switch to Prototype.
2. From the `Default` variant's `+` handle, drag to the `Hover`
   variant. Trigger: **On hover**, action: **Change to**, destination:
   `Hover` variant. Animation: `Instant` (or `Smart animate` for a
   smooth fill-color transition).
3. Run the prototype and hover the button — it switches.

Figma auto-handles the "back to default on mouse leave" — you don't
need a second arrow for that.

## Other useful actions to know exist

- **Open overlay** — show a frame as a modal/popover on top of the
  current screen. Used for menus, dialogs, dropdowns. The original
  frame stays visible underneath.
- **Close overlay** — dismiss the topmost overlay.
- **Back** — return to the previously-visited frame in the navigation
  stack. Symmetric with browser back.
- **Set variable** — change a variable's value (chapter 08) on a
  trigger. Combine with **Conditional** actions to build real
  state-driven flows: "if `count > 0`, navigate to Cart; else navigate
  to Empty State."
- **Open URL** — open a link in the browser. Useful for prototypes
  that demo external sign-in flows.

## Limits worth flagging

- **Not exported as code.** The interactions live in the Figma file
  only. Sharing a prototype link works; sharing functioning behavior
  with a developer requires the developer to re-implement.
- **No real data, no async.** No fetch, no input validation, no
  server. Variables can simulate state, but only what you wire by
  hand.
- **Interactions are file-scoped.** Copy a component into another
  file and the interactions don't come along.
- **Wire on the main component for inheritance.** If you want every
  instance to share an interaction (e.g. every Button hover-flips to
  its hover variant), set the interaction on the **main component**,
  not on each instance — same rule as fills, padding, etc.

## Checkpoint

`Mobile` has two frames: `Home Screen` (with the button-instance flow
starting point flag) and `Detail Screen` (with a Back element). The
Button on `Home Screen` is wired to navigate to `Detail Screen` on
click; the Back element returns. Prototype runs end-to-end with Shift
+ Space. Say "done with 09" if you'd like a check.

## Common pitfalls

- **The `+` handle isn't appearing.** You're on the Design tab.
  Switch to **Prototype**.
- **Pressing play does nothing / opens the wrong frame.** No flow
  starting point is set, or it's set on a different frame. Select
  the frame you want as the start and toggle the flag.
- **Wired the interaction on an instance instead of the main
  component, then duplicated the instance and the duplicate has no
  interaction.** Move the interaction up to the main component:
  select the main, wire the interaction there, and every instance
  inherits it.
- **Smart animate "doesn't animate."** Smart animate matches layers
  by **name** between source and destination frames. If your two
  frames have differently-named layers for the things that should
  morph (e.g. one has a layer called `card`, the other `card-large`),
  Smart animate has nothing to match and falls back to a hard cut.
  Rename for consistency.

## Further reading

- [Guide to prototyping in Figma](https://help.figma.com/hc/en-us/articles/360040314193-Guide-to-prototyping-in-Figma)
- [Triggers and actions](https://help.figma.com/hc/en-us/articles/360040450213-Trigger-actions-when-prototyping)
- [Smart animate](https://help.figma.com/hc/en-us/articles/360039818874-Smart-animate-prototypes)

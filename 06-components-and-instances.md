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
      listed under "Local components".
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

Right-click an overridden instance and pick **"Reset all overrides"** to
re-sync that instance with the main, throwing away your local edits.

## Checkpoint

`Components` page has one main `Button`. `Mobile` page has three
instances of it on `Home Screen`, one of which has overridden text.
Editing the main changes all three. Say "done with 06" and I'll verify.

## Common pitfalls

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

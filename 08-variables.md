# 08 — Variables

Components reuse *layout*. Variables reuse *values* — colors, spacing,
font sizes, booleans, strings. They're the foundation of a design system
and the closest Figma equivalent of CSS custom properties (or design
tokens).

## The mental model

A variable is a **named value** that you bind to properties of layers.
Change the variable, and every layer bound to it updates. Sound familiar?
It's the exact pattern as the Components system — one definition, many
usages — applied to *values* instead of layouts.

Variables come in four types:

| Type | Example | What you bind it to |
|---|---|---|
| **Color** | `brand/primary = #4F46E5` | Fills, strokes |
| **Number** | `radius/md = 8` | Corner radius, spacing, font size, opacity |
| **String** | `copy/cta = "Submit"` | Text content |
| **Boolean** | `state/loading = true` | Layer visibility, instance properties |

Variables also support **modes** — like CSS media queries. The same
variable, `brand/primary`, can resolve to different values in `Light` mode
vs `Dark` mode. (Multiple modes per collection require a paid plan; the
free tier allows one mode per collection, which is still useful.)

Variables vs the older **Styles** system: Styles are the previous
generation (Color Styles, Text Styles, Effect Styles). Variables
supersede them for color/number/etc. — Styles still have a role for
multi-property text and effects bundles. For new work, prefer Variables.

## Try it — define a brand color variable

- [ ] In the right panel, with nothing selected, look for the
      **Local variables** section (it's the section showing file-level
      properties when nothing is selected). Click the small icon to
      open the **variables panel**. (If you can't find it: click any
      empty canvas area, then look for "Variables" in the right panel —
      or right-click and choose "Local variables".)
- [ ] In the variables panel, create a new collection called
      **`brand`** (the dropdown at the top, "Create collection").
- [ ] Inside the collection, click **+ Create variable** → **Color**.
- [ ] Name it `primary` (Figma supports forward-slash naming for
      grouping — the full name becomes `brand/primary`).
- [ ] Set its value to your button's current color, e.g. `#10B981`.

## Try it — bind the button's fill to the variable

- [ ] Switch to the `Components` page, select the **Default** variant of
      your Button main component.
- [ ] In the right panel, click the **Fill** color swatch to open the
      color picker.
- [ ] In the color picker, click the small **variables / library**
      icon (looks like four dots in a square, or a chip with a link icon
      — Figma has updated this UI a few times). Pick `brand/primary`
      from the list.
- [ ] The fill is now bound to the variable — you'll see a small chip
      with the variable name instead of a raw hex code.
- [ ] Now change `brand/primary` in the variables panel to a different
      color, say `#EC4899` (pink). Every layer bound to it updates,
      including all your button instances on `Mobile`.

## Try it — a number variable

- [ ] In the variables panel, create another collection called
      **`radius`** (or add to `brand` if you prefer one collection).
- [ ] Inside it, create a number variable `md = 8`.
- [ ] On the Default Button variant, click the **corner radius** field
      and bind it to `radius/md` the same way (the variable picker icon
      next to the input).
- [ ] Change `radius/md` to `4`, then `16`. Watch the button update.

## A note on modes (paid feature)

If you have a paid Figma plan, you can add a second mode to your `brand`
collection — say `Light` and `Dark` — and give `brand/primary` a different
value per mode. Frames can then be set to a particular mode (right panel,
when a frame is selected), and all bound variables resolve through that
mode. This is how design systems handle theming.

On the free tier, you'll have one mode, which is still enough to gain the
"change in one place, update everywhere" benefit.

## Checkpoint

You have at least one variable (`brand/primary`) bound to your Button
main component's fill. Changing the variable updates the button
everywhere. Say "done with 08" — final check before next-steps.

## Common pitfalls

- **The variable bind icon is hard to find.** Figma keeps moving it.
  Look for a 4-dot square, a chip icon, or a "..." menu near the value
  field. If desperate: right-click the property → "Apply variable".
- **Your variable doesn't show up in the picker.** Variables must be in
  a collection. Empty collection = nothing to pick.
- **A bound property "broke" after you deleted a variable.** Figma
  preserves the last resolved value, but the binding is gone — re-bind
  manually.
- **You bound a number variable to a font size and it works, but design
  feels weird.** Variables encourage *systematizing* — pick a small
  scale (e.g. radii: 4 / 8 / 12 / 16) and stick to it.

## Further reading

- [Guide to variables](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma)
- [Use variables, modes, and themes](https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables) — for when you upgrade and want theming.

# 07 — Variants

A real Button has more than one form: primary vs secondary, default vs
hover vs disabled, small vs medium vs large. **Variants** are how Figma
groups these all under a single component, with named axes you switch
between via dropdowns on each instance.

## The mental model

- A plain main component has **no variants** — it's one fixed thing.
- A **component set** is a collection of related main components
  combined into one, with one or more **variant properties** ("axes")
  that let an instance pick which one to show.
- The properties are key-value: `Size = Small | Medium | Large`,
  `State = Default | Hover | Disabled`. With two properties you get a
  matrix; with three a cube; with four a hypercube. Don't go wild.

Programming analogy:

- A component set is roughly an **enum-keyed lookup table** of components.
- An instance picks one row by setting its variant properties.

## How variants are stored

Figma represents a component set as a single dashed-purple-bordered frame
on the canvas, containing each variant as a child main component. The
children's names use a pattern like `Size=Medium, State=Default`. Figma
parses those names into the property dropdowns automatically — so naming
matters.

## Try it — add a State axis to your Button

We'll start with one axis (`State`) and one extra value (`Hover`), then
add `Size` afterward.

- [ ] On the `Components` page, select your main `Button`.
- [ ] In the right panel, find the **Add variant** button (a small "+"
      next to the Properties section, or right-click the Button →
      "Add variant"). Click it.
- [ ] Figma creates a duplicate next to the original, both wrapped in a
      dashed purple boundary. That boundary is the **component set**.
- [ ] In the Layers panel, you'll see the two children with names like
      `Property 1=Default` and `Property 1=Variant2`. Click the property
      name in the right panel and rename `Property 1` → **`State`**.
      Rename `Variant2` value → **`Hover`**.
- [ ] Now select the **Hover** child of the set (just that one) and
      change its fill to a darker shade of the original — e.g. if your
      Default is `#10B981`, make Hover `#059669`. The Default variant
      stays as it was.

## Try it — add a Size axis

- [ ] Select the component set itself (click its dashed purple
      border).
- [ ] In the right panel under Properties, click the **+** next to
      "Variant" — Figma adds a second axis. Rename it **`Size`** with
      default value **`Medium`**.
- [ ] You now have two variants — `Size=Medium, State=Default` and
      `Size=Medium, State=Hover`.
- [ ] Select one of them and duplicate (Ctrl+D / Cmd+D). The duplicate
      will pick a fresh value name. Rename it via the property dropdowns
      in the right panel to `Size=Small`. Resize it: smaller padding
      (`vertical 8, horizontal 14`), smaller font (`14`).
- [ ] Repeat to make a `Size=Large` variant with bigger padding and
      font.
- [ ] You should end up with at least 4 variants in the matrix, perhaps
      6 if you make Hover variants for each size. Keep the layout in the
      set tidy — Figma doesn't auto-arrange, but you can use Tidy Up
      from chapter 05.

## Try it — use the variants on the Mobile page

- [ ] Switch to `Mobile`. Select one of the existing button instances.
- [ ] In the right panel under "Properties," you should now see the
      `State` and `Size` dropdowns. Change `Size` from `Medium` to
      `Large`. The instance updates.
- [ ] Try `State = Hover` on another instance.

## Checkpoint

Your `Button` is now a component set with at least two axes (`State` and
`Size`). At least one button instance on `Mobile` is set to a non-default
variant via the property dropdowns. Say "done with 07".

## Tip — variants vs separate components

Don't variant-ize *everything*. Two rules of thumb:

- If two things differ in **what they are**, they should be separate
  components (Button vs IconButton vs LinkButton).
- If they differ in **how they look or behave** but represent the same
  conceptual element, they're variants of one component.

When in doubt: start with separate components and merge them into a set
later.

## Common pitfalls

- **You renamed a property and the instances broke.** Renames cascade,
  but only if you rename via the right-panel UI, not by editing the
  layer name string directly. Use the property panel.
- **You can't see the property dropdown on instances.** The instance's
  parent component set must have variant properties defined. If you
  only have one main and never added variants, there are no dropdowns.
- **The variant set looks like a mess of overlapping rectangles.** It
  doesn't auto-layout. You can manually arrange them in a grid. Some
  designers add a frame inside the set with its own auto layout to
  visualize the matrix.

## Further reading

- [Create and use variants](https://help.figma.com/hc/en-us/articles/360056440594-Create-and-use-variants)
- [Component properties](https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties) — variants are one of four property types (variant, boolean, instance swap, text). The others are worth knowing about once variants click.

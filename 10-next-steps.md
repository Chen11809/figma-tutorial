# 09 — Next steps

If you've made it through chapters 00–08, you have working knowledge of:

- Pages, frames, layers
- Shapes, text, fills, strokes
- **Auto layout** (the 80/20 of Figma productivity)
- Constraints
- Align and distribute
- **Components and instances** (the 80/20 of design-system productivity)
- Variants
- **Variables** (the 80/20 of design-token productivity)

That's enough to build real screens. From here, the productive directions
are roughly:

## 1. Build something real

Take a small slice of an app or website you use daily — say, a settings
page or a product card — and rebuild it in Figma. Use components for
anything that repeats. Use auto layout for everything that's a list or
stack. Use variables for at least your colors and a couple of spacing
values. You'll learn more in two hours of doing this than in a month of
watching tutorials.

## 2. Component properties beyond variants

Variants are one of four component property types. The others:

- **Boolean** — show/hide a child layer based on a true/false toggle on
  the instance. Great for "with icon / without icon" patterns where a
  full variant axis is overkill.
- **Instance swap** — let the consumer of an instance pick which child
  component to drop into a slot. Great for icon slots, avatar slots.
- **Text** — expose a text layer's content as a property. The instance
  shows a clean text input in the right panel instead of forcing the
  user to navigate into the component.

[Component properties docs](https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties)

## 3. Deeper prototyping

Chapter 09 covered the basics — `On click → Navigate to`, hover
variants, the `Back` action, Smart animate. The prototype model has
more under the hood:

- **Conditional logic** — `if/else` branches on a click, driven by
  variable values. Combined with `Set variable`, this is enough to
  fake real state machines (login flows, cart counts, multi-step
  wizards) inside Figma.
- **Scroll behavior** — sticky headers, parallax sections, horizontal
  scrolling carousels, all configured per-frame in the Prototype tab.
- **Drag interactions** — swipe-to-delete, drawer pulls, slider
  controls.
- **Component-level interactions** — wire interactions on the main
  component so every instance inherits them (don't repeat yourself
  per instance).

[Guide to prototyping](https://help.figma.com/hc/en-us/articles/360040314193-Guide-to-prototyping-in-Figma)
covers all of the above.

## 4. Dev Mode

If you want to hand a design off to a developer (or to yourself, in code),
**Dev Mode** (toolbar toggle) gives a read-only view with measured
distances, CSS/Swift/Android snippets, exportable assets, and the same
MCP tools we've been using. Worth understanding even as a designer
because it's how your work gets shipped.

[Dev Mode overview](https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode)

## 5. Libraries and design systems

Once you have a file with components and variables you'd reuse across
projects, **publish** it as a library (paid feature on team plans). Other
files in your team can then consume those components and variables. This
is what people mean when they say "we have a design system in Figma."

[Publish library](https://help.figma.com/hc/en-us/articles/360041051154-Publish-styles-and-components-from-libraries)

## 6. Plugins and the community

Figma's [Community](https://www.figma.com/community) has free template
files, icon sets, and plugins. A few worth trying early:

- **Iconify** — drop in icons from open icon sets.
- **Unsplash** — placeholder images.
- **Content Reel** — placeholder text/avatars.
- **Figma to Code** (various) — varying quality, but good for getting a
  feel for design-to-code translation.

## 7. Channels worth following

- The official [Figma YouTube channel](https://www.youtube.com/@Figma) —
  Config talks are gold.
- [Joey Banks](https://www.youtube.com/@joey_banks) — practical Figma
  technique videos, well-shot.
- [Femke van Schoonhoven](https://www.youtube.com/@FemkevanSchoonhoven) —
  design + Figma tutorials with strong fundamentals focus.

## When to step away from Figma

Figma is great for visuals and component-system work. It's *not* great for:

- Implementing real interactivity (use code)
- Production-grade animation (use Lottie / native code / Rive)
- Documents with rich text content (use a doc tool)
- Any deeply-data-driven UI (use code with placeholder data, then
  generate Figma mocks if needed)

A common failure mode is staying in Figma when you should be writing code.
The design exists to inform the build, not to *be* the build.

---

That's it. The `tutorial.fig` you've built is yours to keep, modify, or
throw away. The mental models port to whatever your real work ends up
being.

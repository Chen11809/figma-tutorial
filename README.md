# Figma for Beginners — Hands-On Tutorial

A short, opinionated walkthrough of the Figma features you'll actually use:
**frames, layers, pages, shapes, auto layout, constraints, alignment,
components & instances, variants, and variables.**

You read each chapter, then build the matching exercise in your own
`tutorial.fig` file. The tutorial is concept-first — the *what*, *why*, and
*when* of each feature — and links out to Figma's official docs for the
exact click-by-click UI steps, since those change occasionally.

## Audience

You've heard of Figma, maybe poked at it for ten minutes, and now want to
understand the building blocks well enough to be productive. Designer or
developer — both work.

## Prerequisites

- **Figma Desktop** installed (the web app works too, but Desktop has
  better keyboard handling and is what this tutorial assumes). Download:
  <https://www.figma.com/downloads/>.
- A free Figma account.
- ~60-90 minutes total.

## Companion Figma file

The author's working `tutorial.fig`, built alongside these chapters,
lives here:

<https://www.figma.com/design/dr8RbOJ0XLieLPyYK8odsE/tutorial?node-id=0-1>

Use it as a "this is what mine looks like" reference if any chapter
leaves you uncertain about a result. The tutorial is designed for you
to build your own file from scratch — that's where the learning
happens — so resist the urge to skip ahead by copying it.

## How to use this

1. Read chapters in order. They build on each other.
2. After each chapter's **Try it** section, build that thing in your
   `tutorial.fig` file.
3. When a chapter ends with a **Checkpoint**, that's a natural moment to
   say "done with chapter N" in our chat — I'll look at your file via the
   Figma MCP, give feedback, and you can move on.
4. The **Common pitfalls** boxes flag the things people get stuck on.

## Chapters

| # | Topic | What you'll build |
|---|-------|-------------------|
| 00 | [Setup](./00-setup.md) | A new `tutorial.fig` file, basic canvas nav |
| 01 | [Frames and pages](./01-frames-and-pages.md) | A 375×812 mobile frame on a "Mobile" page |
| 02 | [Shapes, text, and grouping](./02-shapes-text-and-grouping.md) | A static button — rectangle + label |
| 03 | [Auto layout](./03-auto-layout.md) | A button that resizes with its label |
| 04 | [Constraints](./04-constraints.md) | A header that pins to the top of a resizable frame |
| 05 | [Align & distribute](./05-align-and-distribute.md) | Three buttons evenly spaced |
| 06 | [Components & instances](./06-components-and-instances.md) | A reusable Button component |
| 07 | [Variants](./07-variants.md) | Button with `Size` and `State` axes |
| 08 | [Variables](./08-variables.md) | A `--brand` color variable bound to your button |
| 09 | [Basic prototyping](./09-basic-prototyping.md) | Click-through navigation between two frames |
| 10 | [Next steps](./10-next-steps.md) | Where to go from here |

## A note on UI specifics

Figma ships UI updates monthly. If a menu path or panel name in this
tutorial looks slightly different in your version, trust your eyes and the
official Figma docs. The mental models in this tutorial don't change.

Keyboard shortcuts (which are stable) are preferred over menu paths
throughout. On macOS, replace `Ctrl` with `Cmd`.

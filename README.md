# MDeco

**A dress-up viewer for Markdown.**

MDeco is an experimental tool for changing the *look* of Markdown without making the Markdown itself messy.

Plain Markdown goes in. A decorated view comes out.

## Origin

The idea started from seeing a heavily customized Obsidian note that had gone far beyond the plain Markdown editor we remembered: highlights, custom fonts, colored blocks, collapsible sections, CSS-driven decorations, and a page that looked almost like a personal website.

That raised a simple question:

> What if people could enjoy that kind of Markdown decoration without learning a pile of CSS, HTML, themes, and app-specific customization?

At first, the idea was to "decorate Markdown text" itself. But stuffing decoration into the source would quickly turn clean Markdown into HTML/CSS-heavy markup.

So the current direction is different:

**Keep the source Markdown clean. Treat decoration as a rendering layer.**

## Initial concept

MDeco is primarily a **dress-up Markdown viewer**, not a new Markdown syntax.

Basic flow:

1. Paste Markdown or open a `.md` file.
2. Choose a visual template.
3. See the same Markdown rendered in a different style.
4. Switch templates freely without modifying the source text.

The document stays the same. Only its clothes change.

## Theme ideas

The first themes do not need elaborate naming. Rough categories are enough:

- かわいい 1 — pastel / soft
- かわいい 2 — diary / stationery
- かわいい 3 — playful / personal-site feeling
- Simple
- Academic / paper
- Technical document
- Dark
- Cyber

And one important mode:

- **おまかせ** — choose a theme, or controlled variations inside a theme, automatically

The aim is not uncontrolled random styling that breaks readability. "Random" should stay within a coherent visual system.

## MVP

The smallest useful version could be only:

- Markdown input area or file open
- rendered preview
- several built-in themes
- theme switcher
- "おまかせ" button

No account system. No collaboration. No complicated editor features.

The first question is simply whether **Markdown dress-up is fun and useful enough on its own**.

## Possible later directions

If the viewer itself works, possible extensions include:

- export rendered Markdown as HTML
- export as an image
- copy or download the applied CSS
- user-created themes
- theme packs
- Obsidian-compatible theme/snippet output
- GitHub README-oriented presets
- print / paper styles
- controlled per-document variation while preserving readability

These are not MVP requirements.

## Design principle

MDeco should avoid turning Markdown into a complicated proprietary format.

The preferred model is:

```text
Markdown source
      ↓
    MDeco
      ↓
Theme / decoration layer
      ↓
Rendered view
```

The source remains ordinary Markdown wherever possible.

## Current status

**Concept / research phase.**

Next step: investigate existing Markdown viewers, theme systems, Obsidian customization, README generators, Markdown-to-HTML tools, and other adjacent products to find out whether this is genuinely distinct or merely a nicer wrapper around existing tools.

# Currant

A diagram editor for mapping out ideas, in a single HTML file. Double-click to start a bubble, then branch off it to connect the next thought.

There's nothing to install, no account and no build step. Your diagrams stay in your browser unless you save or export them.

## Getting started

Download [`index.html`](index.html) and open it in a browser, or clone the repo:

```bash
git clone https://github.com/Aiden-Jun/currant.git
```

Then:

1. Double-click the canvas to make a bubble and type in it.
2. Press `Tab` to branch off a linked bubble, or drag from a bubble's edge dots to connect it yourself.
3. Click **Export** when you're ready to use it somewhere else.

You can also start from a template: dialectic, argument map, Venn diagram, square of opposition, hermeneutic circle, Plato's divided line, mind map or decision flow.

## Features

- **Shapes:** bubbles, thought clouds, speech bubbles, boxes, diamonds, triangles and hexagons
- **Connectors:** arrows and lines that stay attached when you move a shape, with optional labels
- **Freehand:** pen, highlighter and eraser
- **Images:** drop, paste or pick a file
- **Styling:** colors, fonts, a hand-drawn look and five paper backgrounds
- **Layout:** dot grid, snapping, alignment, grouping and layers
- **Export:** PNG up to 4×, SVG, or copy as an image, with a transparent background if you want one

## Saving your work

Currant autosaves the current diagram in your browser. It keeps one diagram at a time, and clearing your browser data removes it.

To keep a diagram or move it to another computer, click **Save**. That downloads an editable `.diagram.json` file, which you can bring back with **Open** or by dropping it on the canvas.

## Shortcuts

On Windows and Linux, use `Ctrl` in place of `⌘`.

| Action | Keys |
| --- | --- |
| New linked bubble | `Tab` |
| Edit text / finish | `Enter` / `Esc` |
| Select / pan | `V` / `H` |
| Bubble / box / arrow / text | `B` / `R` / `A` / `T` |
| Duplicate | `⌘D` |
| Group / ungroup | `⌘G` / `⇧⌘G` |
| Undo / redo | `⌘Z` / `⇧⌘Z` |
| Bring to front / send to back | `]` / `[` |
| Fit to view | `1` |
| Save / open / export | `⌘S` / `⌘O` / `⌘E` |

Press `?` in the app for the full list.

## Development

All the HTML, CSS and JavaScript is in `index.html`, with no dependencies. Edit the file and reload the page to see your changes.

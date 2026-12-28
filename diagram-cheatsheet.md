# Inline diagram cheat sheet

Read this instead of the visualization tool's `read_me`. It is the subset needed for flowcharts, region diagrams and sequence diagrams. Do not call `read_me`; it is 60k characters and this covers everything the rules below need.

Tool: the MCP tool whose name ends in `show_widget` (usually `mcp__visualize__show_widget`). If it is deferred, load it with ToolSearch `select:<full name>`. Pass `widget_code` (raw `<svg>`), a snake_case `title`, and 1-2 short `loading_messages`. Prose goes in the response, never inside the SVG.

## Skeleton

```svg
<svg width="100%" viewBox="0 0 680 H" role="img" xmlns="http://www.w3.org/2000/svg">
<title>Short name</title><desc>One sentence of what it shows.</desc>
<defs><marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
...
</svg>
```

- Width is always 680. Never change it. Safe area x 40..640, y 40..(H-40). H = bottom of last element + 20. No negative coordinates.
- One `<svg>` per tool call. One diagram per message.

## Pre-built classes (already loaded, no `<style>` block)

- Text: `class="th"` 14px medium for titles, `class="t"` 14px regular, `class="ts"` 12px for subtitles and edge labels. Every `<text>` must carry one of these. Only these two sizes.
- `class="box"` on a `<rect>`: neutral box, auto light/dark.
- `class="c-blue" | c-teal | c-amber | c-green | c-red | c-purple | c-gray` on a `<g>` or shape: colored fill + stroke, text inside auto-adjusts. Put it on the innermost `<g>` that directly holds the rect and text; nested groups lose the fill.
- `class="arr"` on `<line>`, `<polyline>`, `<path>`: arrow line. Add `marker-end="url(#arrow)"`. Polylines and paths need `fill="none"`.
- `class="node"` on a `<g>`: hover effect, use with `onclick`.

## Node

```svg
<g class="node c-blue" onclick="sendPrompt('Explain webhooks.controller.ts handleInvoice in this diagram')">
  <rect x="247" y="40" width="185" height="56" rx="8" stroke-width="0.5"/>
  <text class="th" x="339.5" y="63" text-anchor="middle">webhooks.controller.ts</text>
  <text class="ts" x="339.5" y="81" text-anchor="middle">handleInvoice()</text>
</g>
```

- Every node is clickable and sends "Explain <node> in this diagram".
- Title = real file or class. Subtitle = method or a 5-word-max note.
- Box width = max(title_chars x 8, subtitle_chars x 7) + 24. Height 48-56. rx 8. stroke-width 0.5.
- Text does not wrap. If a label does not fit, shorten it or widen the box.

## Layout math

- 3 boxes per row: width 185, gap 22, x = 40, 247, 454.
- 4 boxes per row: width 126, gap 16, x = 64, 206, 348, 490 (inside a region) or width 130, gap 20, x = 50, 200, 350, 500.
- Rows 130 apart (56 box + 74 gap) when arrows connect rows.
- Max 12 nodes. More than 6 nodes: group into regions.
- Arrows: horizontal `<line>` between neighbours, from box edge + 0 to next box edge - 2. Row-to-row: `<polyline>` with an L or U route. Before drawing any line, check it does not cross another box's interior; detour if it does.
- Edge labels: `class="ts"`, placed beside the line, never on it. Keep them 1-2 words. Prefer putting the info in the target's subtitle.

## Regions (more than 6 nodes)

```svg
<g class="c-teal"><rect x="40" y="176" width="600" height="96" rx="12" stroke-width="0.5"/><text class="th" x="56" y="196">Backend: apps/api</text></g>
```

Region rect first, label top-left inside, then neutral `class="box"` nodes inside it with 24px padding. Use one ramp per region: client blue, backend teal, data amber, external purple. Two regions can sit side by side (widths 300 + 284, x 40 and 356).

## Colors that carry meaning

- Plans and before/after: existing parts `class="box"` (neutral), new or changed parts one accent ramp, usually `c-amber`. Add a one-line legend as prose, not in the SVG.
- Flows: color by layer (see regions). At most 2 ramps per diagram if the colors mean something.

## Sequence diagram (order and timing matter)

- Participants: boxes across the top (y=40, height 40), one per service or file, max 5. Width from label as above.
- Lifelines: dashed `<line class="leader">` from each box bottom to H-40.
- Messages: horizontal `<line class="arr">` between lifelines, top to bottom in time order, 44px apart. Label with `class="ts"` just above the line, text-anchor middle at the midpoint.
- Return or async messages: same line with `stroke-dasharray="4 3"`.
- A failure point: `c-red` small rect on the lifeline at that y, with a 2-3 word `ts` label.

## Checklist before sending

1. viewBox height fits the lowest element + 20.
2. No rect extends past x=640. Row widths computed, not guessed.
3. Every text has a class. Every arrow has marker-end and, for polyline/path, fill="none".
4. No line crosses a box it does not connect.
5. Every node has onclick with sendPrompt.
6. No emoji, no icons, no rotated text, no gradients.

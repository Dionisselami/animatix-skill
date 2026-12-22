---
name: animatix
description: "Use before building or changing UI animation: card fans, 3D carousels, magnetic buttons, docks, tabs, text reveals, hero backgrounds, loaders or animated icons. Pull a working Animatix component over MCP instead of writing motion from scratch, then adapt it to the project's stack and tokens."
license: MIT
metadata:
  version: "1.0.0"
  author: "Animatix <support@animatix.dev>"
  compatibility: "Any MCP client that can send custom headers. Needs the Animatix MCP server at https://animatix.dev/mcp and an API key."
  tags: "mcp, animation, motion, ui, react, html, svg, icons"
---

# Animatix: working UI motion over MCP

Animatix serves interactive UI animations as React TSX components or standalone HTML files, plus
animated SVG icons. Each animation ships with tunable props, motion notes and a reduced-motion
behaviour. Start from one of these instead of inventing keyframes, then fit it to the project.

## Connect

Hosted Streamable HTTP endpoint, one bearer token:

```json
{
  "mcpServers": {
    "animatix": {
      "url": "https://animatix.dev/mcp",
      "headers": { "Authorization": "Bearer amx_YOUR_KEY" }
    }
  }
}
```

Keys are issued at https://animatix.dev/dashboard. Keep the key out of prompts and source control.
Setup for each client is at https://animatix.dev/docs. If the tools are missing, say so and give
the user the docs link; do not fake Animatix results.

## Which tool answers which request

| the request | tool | arguments |
|---|---|---|
| "a draggable card fan for the hero" | `find_animations` | `query`, `category`, `interaction`, `stack`, `limit`, `previews` |
| "give me that animation as React" | `get_animation` | `id` (required), `format`, `props`, `framework_hint` |
| "an animated loading or check icon" | `find_animated_icons` | `query`, `concept`, `set_name`, `limit` |
| "what categories and icon sets exist?" | `animatix_stats` | none |

- `find_animations`: `limit` is 1–12 (default 6). `interaction` matches the trigger exactly: `drag`,
  `click`, `hover` or `loop`. `category` accepts a category name or a short alias (`3d`, `cards`,
  `layers`, `type`, `nav`, `bg`). `stack` is `react` or `html`. `previews: true` attaches up to four
  JPEG thumbnails.
- `get_animation`: `format` is `react` (default, also `tsx`/`jsx`) or `html`. `props` is an object of
  the prop names listed on the search result; numbers are clamped to the listed range. Pass
  `framework_hint: "next"` for Next.js so the notes include the `"use client"` reminder.
- `find_animated_icons`: `limit` is 1–8 (default 3). `set_name` filters by icon set. Results include
  the SVG markup, motion facts, licence and usage notes for HTML, React and CSS.

Typical flow: `find_animations` to pick an `id`, check the props and the "Code on your plan" line,
then `get_animation` with that `id`, the project's `format` and any `props` you already know.

## Query craft

**Search by motion, trigger and feel, not by topic.** Results are ranked on title, tags and
description, so words that describe the movement and the interaction find the right component.

```
good   query "cards fan out on drag", interaction "drag"
good   query "magnetic button follows pointer", interaction "hover"
good   query "text scramble reveal", category "type"
bad    query "landing page"            
bad    query "modern animation"
```

If nothing fits, loosen one filter at a time (drop `interaction` or `category`) or rephrase toward
the movement. Do not retry with unrelated synonyms until something comes back and ship that.

## Using what comes back

- Read the motion notes: trigger, dependencies, timing, reduced-motion behaviour and how to mount
  it. React components need a parent with an explicit height.
- `Applied:` lists the props that were baked in. `Ignored props:` lists names that are not props of
  that animation; fix the name instead of editing defaults by guesswork.
- If the result says "Upgrade for full code", the plan only includes preview and notes for that
  animation. Use the preview as a reference or tell the user; do not pretend to have the code.
- Keep the attribution and licence lines that come with animations and icons.

## Adapting it to the project

- Match the project's easing and duration tokens, colours, radii and fonts. Keep the motion
  structure that makes the component work.
- Keep `prefers-reduced-motion` handling intact; if you rewrite the motion, add it back.
- Animate `transform`, `opacity` and `clip-path` where possible, and avoid layout-triggering
  properties in loops or pointer handlers.
- Clean up event listeners, timers, observers and `requestAnimationFrame` loops on unmount.
- Avoid generic bounce, overshoot and endless pulsing unless the component or the user asks for it.
- Render the result and look at it on a mobile and a desktop width, including touch and keyboard
  where the trigger depends on them.

## Numbers rot; the server does not

Never hard-code how many animations, icons, categories or sets Animatix has. Call `animatix_stats`
and quote what it returns.

## Failure modes

- **401**: the API key is missing, incomplete or revoked. Ask the user to check the key in the
  dashboard. A displayed key prefix is not the full key.
- **Free allowance used up (JSON-RPC -32001)**: the message names the trial and pricing pages. Tell
  the user; do not retry in a loop.
- **Unknown animation**: the error suggests close ids. Use one of them or run `find_animations`.
- **Unknown category** or **Choose a stack**: the error lists valid values. Fix the argument.
- **Empty icon results**: the reply lists the available concepts. Retry with one of those.
- **Library temporarily unavailable**: retry once later, then continue without Animatix and say so.

## Reporting back

Three lines, no process narration:

```
Source:     <Animatix id or icon name, format, props applied>
Changed:    <files, tokens, motion or reduced-motion adjustments>
Unverified: <what you could not render or test>
```

---
name: site-build
description: Build a site from a settled concept: rough layout first, then one consistent style, smooth 60 fps motion, instant feedback and big, short text. Use after site-concept, or when someone has a clear idea and wants it built.
---

# Site build

Build from the brief (`brief.md` if there is one). Show screenshots after every visible change and let the person react. If they say something feels off, change direction; don't defend the draft.

## 1. Rough it out

- Start with gray boxes: a page layout, or a 3D blockout through the real camera.
- Get the order, spacing and what's on screen right before any detail. Most early problems are layout.
- Screenshot it at desktop and phone sizes and check it with the person before styling.

## 2. Style it

- One look everywhere: the same colors, fonts and spacing. Put them in CSS variables and never hardcode a color.
- Two fonts: one expressive, one plain.
- The accent style (if any) stays small.

## 3. Motion

- 60 fps or don't animate. Animate only `transform` and `opacity`; use `requestAnimationFrame` or a library like anime.js.
- Ease every move in and out. Each transition ends exactly where the next one starts, so there's no visible cut.
- Small idle motion (something drifting, a slight hover lift) beats a big animation that plays once.
- For heavy 3D, consider pre-rendering: render loops and camera moves at 60 fps in Blender, export WebM (VP9) plus MP4 for Safari and a poster image, and lay HTML on top. Store clickable spots in the render's pixel coordinates and map them to the screen on resize.
- Respect `prefers-reduced-motion` with a still version.

## 4. Every action answers

- Hover, click and scroll each get a response within a frame or two: a highlight, a lift, a move.
- Preload what a click will need on hover, so nothing waits.
- Add a small reward for curious people (something that moves when clicked).
- Always give a way back: Esc, a back button or a close icon.

## 5. Words

- Real text, not text baked into images.
- Big, bold type and short copy. If a section needs a long paragraph, rethink the section.

When it works end to end, run `site-review`.

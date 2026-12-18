# Arkanoid in JavaScript

**A brick breaker on an HTML5 canvas, in one file of plain JavaScript.** Written to learn the basics of a
game loop: drawing every frame, moving things, and resolving collisions.

> A learning project.

## How it plays

Move the paddle with `←` and `→`. The ball breaks one brick per hit; break all 78 (6 rows of 13) to win.
If it falls past the paddle, the game ends, and either way the page reloads two seconds later.

## How it works

- **One loop.** `requestAnimationFrame` clears the canvas, draws ball, paddle, bricks and score, then
  resolves collisions and moves.
- **Brick collisions look one frame ahead.** For each brick, the point closest to the ball's next position
  is compared with the radius. If the ball was already level with the brick, the hit is from the side and
  it bounces horizontally; otherwise vertically. Only one brick breaks per frame, so a ball never bounces
  twice in the same step.
- **The paddle aims.** The bounce angle depends on where the ball lands: from the centre (straight up) to
  either end (60°), and the speed stays the same, about 2.12 px per frame.

## Run it

No build and no dependencies: open `index.html` in a browser.

## Project layout

```
index.html      The canvas
src/app.js      The game: loop, drawing, collisions, input
src/style.css   Page and canvas styles
```

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/seal-dark.svg" />
  <img src="docs/img/seal-light.svg" alt="Seal: Arkanoid in JavaScript, handbuilt by Ymid, HTML5 canvas, plain JavaScript, no dependencies, 2024. Serial: 78 bricks, bounce angle equals hit point times 60 degrees, speed 2.12 pixels per frame" width="880" />
</picture>

<sub>The serial is the game's physics as `src/app.js` sets it: the brick grid, the paddle's bounce law and
the ball's speed, `hypot(1.5, 1.5)`.
Each tick of the ring is a brick, with a long one opening each column. By [Ymid Ortega](https://github.com/YmidOrtega).</sub>

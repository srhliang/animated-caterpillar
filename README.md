# Animator

A CS 61A web app for **program-generated drawings**. You write a small Gleam `draw` function in the browser; the app evaluates it and animates the resulting paths on a canvas.

Built with [Gleam](https://gleam.run/) + [Lustre](https://hexdocs.pm/lustre/), targeting JavaScript.

## Run locally

Requires Gleam `>= 1.14.0`.

```bash
gleam dev
```

Then open [http://localhost:8000](http://localhost:8000).

Useful checks:

```bash
gleam test -- q1          # keep this compiling
gleam test -- q1 q9 q10 q11 q12
```

## What you can do

### Code editor

Edit a `draw` function on the left. Changes re-run the interpreter and update the canvas. Inline errors appear when the program fails; a successful run clears them and redraws.

Starter shape:

```gleam
fn draw(shape_slider: Int) -> List(Path) {
  [Path(Line(Point(0, 0), Point(100, 100)), 0, 10, 2)]
}
```

### Canvas controls

| Control | Role |
| --- | --- |
| **Drawing select** | Switch among saved drawings, or **+ New Drawing** to name a new one |
| **Shape** (0–100) | Passed into `draw` as `shape_slider` so geometry can respond to the slider |
| **Speed** (−2…2) | Animation rate: `1` normal, `0` pause, negative reverse |
| **Caterpillar Mode** | Optional game extension (off by default) |

Drawings are stored in the browser (`localStorage`) so edits survive a reload.

### Drawing language (brief)

`draw` returns a `List(Path)`. Each path has a shape, a time window, and a stroke thickness:

```gleam
Path(shape, start, end, thickness)
```

- **World:** a 1000-wide box centered at the origin (canvas maps that box to the view).
- **Time:** `start` / `end` are in tenths of a second. The stroke reveals from empty at `start` to complete at `end`.
- **Built-ins:** constructors (`Point`, `Line`, `Path`, …), integer ops, comparisons, `random`, and a subset of `gleam/list` helpers (see the in-app **Built-ins** panel).

Bundled examples include `fan`, `square_spiral`, `string_art`, and `tree`.

## Caterpillar Mode

Optional extension (see `extension.txt`). When enabled:

1. Paths still **reveal over time** using the same animation clock and speed slider.
2. A faint full outline shows where the level is headed.
3. **Apples** spawn only on already-revealed parts of the drawing.
4. Steer a red-headed green caterpillar with **WASD** or arrow keys (ignored while the code editor is focused).
5. Eat apples to grow and score; hit a wall or yourself to end. Toggle the mode or hit **Restart** to play again.

Your Gleam code (plus shape/speed) is the level designer.

## Project layout

| Path | Role |
| --- | --- |
| `src/app.gleam` | UI model, update, view |
| `src/evaluator.gleam` | Interpreter core |
| `src/parser.gleam` | Parse draw programs |
| `src/builtins.gleam` | Built-in functions |
| `src/shape.gleam` | `Point` / `Line` / `Path` |
| `src/render.gleam` | Bridge to the canvas |
| `src/canvas.mjs` | Animation loop + Caterpillar Mode |
| `src/data.gleam` | Drawing library ↔ `localStorage` |
| `src/examples.gleam` | Starter drawings |
| `extension.txt` | Problem 12 extension write-up |
| `test/` | Graded tests (do not edit) |

## Notes

- Caterpillar Mode defaults to **off** so normal animation grading stays unchanged.
- Do not modify `test/`; Gradescope runs its own copy.
- For agent/course constraints while working on this repo, see `AGENTS.md`.

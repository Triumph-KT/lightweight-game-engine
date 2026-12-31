# Metrics

Counts from 2026-12-31 on the source tree; measurements from the project's own documents. The documents do not name the
machine for the C-interface and rendering figures, so none is claimed here.

## Size
| Measure | Value |
|---|---|
| Commits | 231 (2026-07-28 to 2026-12-22): 47 in July, 164 in August, 2 in November, 18 in December |
| Crates | 28 in the engine, content-creation and studio systems |
| Rust lines: crates / game and demo code / tools / examples | 216,702 / 48,170 / 41,681 / 2,385 |
| Test attributes: crates / games / tools / examples | 3,485 / 567 / 705 / 5 (grep count, includes ignored) |
| C interface | 301 functions in the header, 290 reachable by name |
| Language access | Python, Go, C#, GDScript, C and C++ through the C interface, Rust natively, and a JavaScript part over sockets |
| Ember Duel | about 2,000 lines of Rust, 10 unit tests, 6 costumes, 5 tools, 3 levels |

## Cost of crossing a language boundary
| Call | Go | Python |
|---|---|---|
| Typed entry point, set a body's position | 0.096 us | 2.5 us |
| Call by name with JSON | 5.1 us | 19.5 us |

A round trip to a separate part program costs about 55 us; at 60 Hz a frame is 16.5 ms, so 300 calls would fill it.
The generated layer is therefore for breadth and the typed layer is kept for per-frame calls.

## Multi-language game
One example game (18 lanterns, 3 wolves, 3 lives) is played by four processes in three language runtimes. Three runs gave
the same result line (`frames 4706, lives 1, won, score 180`) to the frame, and replacing the rules part (JavaScript to C#)
gave the same score, lantern order and frame count.

## Streaming test, headless (the demo game)
14 outdoor levels, 4,016 m walked, 53,714 frames, 162 chunk crossings, zero seam failures, no change in reachability.

| Frames | Median | 95th percentile | Worst |
|---|---|---|---|
| Streaming (35) at shipping radii | 1.4 us | 4.3 us | 18.1 us |
| Crossing (162) | 0.3 us | 0.5 us | 1.4 us |
| Quiet (53,679) | 0.2 us | 0.3 us | 11.8 us |
| Streaming, stress radii (522) | 0.8 us | 2.5 us | 33.8 us |

Worst streaming frame 18.1 us is 0.109% of a 60 Hz frame. At shipping radii nothing streams, because every level is smaller than
the visible radius; the stress run (1,092 bodies streamed in and 1,115 out, peak 80% residency, 37 frames of work held back) proves the
machinery. The graphics-upload half is not measured.

## Rendering
The demo game renders 60 fps at 160 draws and 42,000 triangles in the window (summer daylight); other levels 144 to 217
draws, 38,924 to 57,958 triangles, 13 to 29 lights (hardware not recorded in the document).

## Process
Fixes and evidence are tracked in a written completion contract; each defect found while using the tools got a fix and a
test before work moved on.

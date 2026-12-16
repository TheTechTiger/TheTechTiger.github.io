# MOTION — TheTechTiger motion design system

Read this file in full before designing, generating or animating anything for this brand.
Every colour, font, timing and motion value comes from here. The file sets the look, not the ambition.

## 1. Colours (hex and job)
| Hex | Job |
|---|---|
| `#07111F` | Base background. Always behind everything. |
| `#040A14` | Vignette and deepest shadow. Never the only background. |
| `#0A1929` | Mid-stop in the background gradient. |
| `#22D3EE` | Primary accent: circuit traces, leading edges, focus. |
| `#34D399` | Secondary accent: live nodes, "built and working" signals, caret. |
| `#FBBF24` | Sparse data packets only. Never a large area. |
| `#E8F1FF` | Primary type. Off-white, not pure white. |
| `#8AA0B8` | Secondary type and quiet labels. |
Two accents maximum in one frame (cyan + green). Amber appears as dots, never as a block.

## 2. Type
- Font stack: `"DejaVu Sans Mono", "Liberation Mono", monospace`. No decorative fonts, no emoji as design elements.
- Hero name: bold, tracking 9% of font size, size = `min(H × 0.22, W × 0.09)`.
- Subtitle: medium, size = `min(H × 0.072, W × 0.030)`.
- Absolute minimum label size: 20px at 1200px-wide output. If it fails at 200px preview, increase it.
- At most five words on screen at once: the name plus `IoT // AI // AUTOMATION`.

## 3. Timing (8-second seamless loop)
- `0.00–1.60s` assemble: right-angled traces draw in from both edges, staggered 35ms per trace, ease-out cubic.
- `1.20–2.30s` type: the name appears one character at a time, last character glitches.
- `2.15–2.90s` subtitle fades up, underline grows with ease-out-back, caret blinks at 2Hz.
- `3.00–6.00s` hold: data packets travel along traces, nodes breathe at 2.2Hz, one scanline crosses the frame. Hold never shorter than 1.2s.
- `6.00–7.60s` release: traces retract and type fades. Last frame equals the first frame.
- Frame rate: source 24fps; GIF deliverable 8fps at 800×200; MP4 deliverable 16fps at 1920×1080.

## 4. How things move
- Every frame is a pure function of time via `window.seek(seconds)`. Seeded values only — no `Math.random()` at render time.
- Circuit traces are orthogonal, never diagonal, and always converge toward the centre without crossing the type block.
- Easing: ease-out cubic for entrances, ease-out-back for the underline only. Nothing linear.
- Exactly one thing holds focus at a time: assemble → type → packets.
- Reduced-motion users see the held frame at `t=4.0`, no animation.

## 5. Texture and finish
- Fine 9-cell grid at 10% opacity, a slow breathing radial glow, a faint scanline sweep, and a soft vignette.
- 1px edges, no heavy drop shadows on type. Glow is subtle: blur ≤ 3% of frame height.
- Flat, code-drawn, no photographic texture, no fake UI.

## 6. Five things motion must never do
1. Never flicker unpredictably or use unseeded randomness.
2. Never push the name or subtitle outside the frame or let traces cross the letterforms.
3. Never change the exact words or invent numbers.
4. Never blow out the cyan glow until text edges disappear.
5. Never reuse a real product's interface, logo or icon as decoration.

## 7. One example, shot by shot
- Shot 1 (0.0): empty navy field, faint grid, nothing moving fast.
- Shot 2 (0.8): four traces per side have drawn in, each ending in a small glowing node; no text yet.
- Shot 3 (1.8): `AKHILESH` is typed, last letter glitching once; packets begin to move.
- Shot 4 (4.0): full name, cyan underline, slate subtitle with a green caret; one amber packet crosses a trace; grid breathes.
- Shot 5 (7.6): everything has faded back to the empty field. Loop closes.

## Self-check before publishing
Render stills at 0.8s, 1.8s, 4.0s and 7.0s. Judge each at full size and again at 200px wide. Fix overlap, cut-off type or drift from this file; keep the earlier version until the fix passes.

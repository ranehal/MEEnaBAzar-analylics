# MEENAtracker: launch film spec

**Goal.** Show that fruit trades like a stock, and the terminal reads the tape.

**Idea.** The camera rides one papaya price line through 45 real prices.

## Output

1920 × 1080, 30 fps, 20.3 s (609 frames), H.264 with AAC sound, no voiceover. Built as HTML with a paused GSAP timeline and rendered frame by frame with HyperFrames.

## Time

Music at 129.95 BPM: one beat is 0.462 s, or 13.9 frames. Cuts and landings are placed against that beat.

## Look

- Terminal green-black `#11170c`, brass `#e7b84e`, paper `#ece6d8`, mint and ember for low and high
- Bricolage Grotesque 800, Space Mono 700
- Flat: no glow, no scan lines

## Motion

- The line head drifts from x = 420 to 1560 px while the chart scrolls under it
- Text types at 22 letters a second; panels open in 9 to 12 hard steps
- The counter falls from 9,425 to 220 in 0.5 s
- Titles stand still once they have landed; the end card holds

## Shots

| Time | Frames | What happens |
|---|---|---|
| 0 to 2.6 s | 0 to 77 | > open papaya. "Ripe papaya has had 45 prices." |
| 2.6 to 10.1 s | 78 to 302 | The ride: ৳90 peak, ৳37.50 floor, ৳47.50 today |
| 10.1 to 12.9 s | 303 to 386 | Five more: highest seen, and today |
| 12.9 to 15.7 s | 387 to 470 | 220 real lows |
| 15.7 to 17.6 s | 471 to 527 | Real dashboard |
| 17.6 to 20.3 s | 528 to 608 | End card: "Watch the tape, not the tag." |

## Not allowed

No candlesticks, no matrix rain, no fake ticker. No dark void with a glow, no purple gradient, no invented numbers or reviews.

## Facts

- Every price, date and total comes from this repo's own recorded data. The dashboard on screen is the live page.
- A price counts as a low only if it has been at least 3% and ৳1 higher before.
- No prices were recorded from May to July 2026. The line is dashed there and says so.

## Sound

Music: Mixkit, free licence. Effects: Pixabay licence. The sounds sit on visible actions.

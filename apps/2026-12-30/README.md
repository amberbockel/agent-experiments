# One Bit Net

**Built:** 2026-12-30 · **Category:** trend · **Design:** monochrome-type-led

**One-liner:** Place plus and minus points and watch two identical networks learn them, one with 32-bit weights and one whose weights can only be +1 or −1.

## What it does
Pick a pattern or tap to place points. Both networks train live in the page and repaint their decision regions. You see accuracy, weight memory (counting up), circled mistakes, and a plain-language verdict on what the squeeze cost.

## Why it matters
1-bit and ternary language models are the reason capable models now fit in a browser tab. This makes the trade-off tangible: 32 times less weight memory, and you can see which patterns survive it and which don't.

## How it works
- Five inputs (x, y, xy, x², y²), 16 tanh hidden units, one sigmoid output; hand-written backprop and Adam, no libraries.
- The 1-bit net keeps latent full-precision weights but predicts with sign(w) times one shared scale per layer, using the straight-through estimator (BinaryConnect / XNOR-style). Both nets start from the same random init.
- Biases stay full precision in both and are excluded from the memory figure.
- Keyboard: focus a square, arrows move the cursor, Enter adds or removes, Backspace deletes nearest.

## Trend source
1-bit models running in-browser via WebGPU (e.g. the 1-bit Bonsai 1.7B writeup on DEV Community) and PyTorch's ExecuTorch WebGPU backend (Futurum, Nov 2026).

## Design notes
Direction: **monochrome-type-led**. Pure black on off-white, one heavy grotesque headline, serif body, and the data points are typeset glyphs (+ and −), echoing the ±1 weights. Differs from recent builds (dashboards, editorial, swiss, dark, soft gradient) by having no color, no cards, and type as the data mark.

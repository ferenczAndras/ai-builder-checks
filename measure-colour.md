# Measure colour, don't eyeball it

Ask a model to rebuild a design from a screenshot and its colours drift toward the ones it has seen most. The authors
of [zanwei/design-dna](https://github.com/zanwei/design-dna) (MIT) show a brand pink, `#ff90e8`, read as the far more
common `#ec4899`: a colour difference (ΔE) of about 29, clearly another colour. A near-black background became pure
black. The rebuild looked "close" and was wrong.

The fix is to stop asking anyone, human or model, to read a colour by eye.

## 1. Measure the palette

Cluster the picture's real pixels (k-means), merge the near-duplicates that anti-aliasing makes, and keep for each
colour its exact hex, its share of the picture and its role (background, text, accent). Save it beside the design
tokens, with the picture it came from and the number of clusters used.

## 2. Build from the measured values

Use the hexes, never a description of them ("a warm pink").

## 3. Grade the rebuild

Render it, measure it again with the same number of clusters, and compare colour by colour and by share. Design DNA
uses ΔE as the straight distance in Lab space (CIE76) and passes a rebuild when:

- the mean ΔE is at most 5,
- no single colour is further than 20,
- no colour's share of the picture drifts by more than 0.35.

Write PASS or FAIL with the numbers. A FAIL is fixed before anyone judges the look, so the taste discussion is about
taste, not about a colour that was simply misread.

## Where this helps

- Rebuilding a brand from its logo or an old site.
- Checking that a render, a template or a slide still matches the brand's tokens.
- Any time a model is asked to "match this".

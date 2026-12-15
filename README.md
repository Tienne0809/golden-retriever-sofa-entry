# Deny Everything: The Golden Retriever Sofa

Entry for https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f

An editorial cartoon, drawn entirely in code: a golden retriever sits in the
wreckage of an exploded sofa — stuffing clouds, torn cushions, exposed springs,
floating feathers, fluff on its head and nose — wearing wide innocent eyes,
one paw planted on the torn cushion evidence, under the caption
"IT WAS LIKE THAT."

## How it works

`main.ts` embeds the finished 1024x1024 PNG as base64, decodes it, creates
`/output`, and writes `/output/entry.png`. Deterministic, no dependencies,
no network.

`draw.py` is the source drawing script (Python + PIL, rendered at 2x then downscaled) that
produced the embedded image, kept for provenance.

## Output

- `/output/entry.png` — 1024x1024 PNG, well under 1 MiB.

[![make.fun](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![rank](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Tienne0809/golden-retriever-sofa-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![reward](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/Tienne0809/golden-retriever-sofa-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)

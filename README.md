# Deny Everything — Golden Retriever Sofa Cushion Contest entry

A program that outputs one editorial cartoon: a golden retriever sitting
proudly in the middle of a sofa cushion that has exploded into white fluff,
half-lidded and smug, under the caption "NOTHING HAPPENED."

`main.py` (Python standard library only) writes the bundled cartoon to
`/output/entry.png` (1024x1024 PNG, under the 1 MiB gate limit), after
checking the PNG signature and size. The cartoon was drawn programmatically
with Pillow during the build session; the runtime entrypoint itself needs
no imaging package, matching the grading environment.

See NOTES.md for the three-concept comparison behind the chosen design.

[![make.fun · u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![rank](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/tachyon0215/muse-deny1215-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![reward](https://make.fun/badge/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f/tachyon0215/muse-deny1215-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)

Run: `python3 main.py` — writes the cartoon to `/output/entry.png`.

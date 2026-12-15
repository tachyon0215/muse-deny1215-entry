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

# Paperlift for macOS

I like writing on printouts. I also want to find those notes when I open the PDF again. Paperlift matches a phone photo to a page in the original PDF and adds my handwriting as annotations. The text stays selectable, and the page stays the same size.

![Phone photos and PDF exports showing handwritten vocabulary, a Chinese margin note and six lines above a chapter heading](demo.gif)

[Watch the 9-second comparison](Paperlift.mp4) · Version 0.3.9 · Local processing

## How it works

1. Open a PDF and add photos of marked pages.
2. Review the matched pages and choose which marks to keep.
3. Export a copy. Notes outside the PDF boundary can move inward or shrink proportionally.

## What I checked

The clips compare crops from two phone photos with the exported PDFs. In *I Capture the Castle* (PDF page 8), the first character of a margin note was cut off in my previous build. It now fits. *Justice* (PDF page 1) shows the challenge of faint writing near the top edge.

Both photos matched the intended page. Across the two documents, all 84 pages retained their dimensions and text. All 56 existing annotations were retained. These checks cover document preservation. Faint strokes can still disappear, and fragments of print can be picked up as ink. Review the preview before saving.

This repository is a demo. It contains only the comparison and this overview. The books, original photos, app and source code are kept private.

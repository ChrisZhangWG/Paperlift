<img align="right" src="images/Paperlift.png" width="112" alt="Paperlift icon">

# Paperlift for macOS

I prefer to print out research papers and read them with a pen in hand. By the time I finish, the margins are full of notes. When I open the PDF on my computer, none of them are there.

I built Paperlift because I was tired of copying those notes back by hand.

Take a photo of a marked-up page. Paperlift finds the matching page in the original PDF and adds your handwriting and highlights as annotations. The text stays selectable and the page size stays the same.

![Full-page comparison of a simulated marked-up printout and the actual PDF export, with two highlights, two margin notes and an underline](images/full-page.png)

*The full page, before and after.* On the left is a simulated printout. On the right is the PDF exported by Paperlift. Both highlights, both margin notes and the underline are back on the page.

[Watch the 9-second comparison](Paperlift.mp4) · Demo recorded with 0.3.9 · Local processing

## Import and review in 0.3.13

The interface is now in English. Drop the original PDF on the left and photos of your marked pages on the right. Either order works. Each side has its own path field, so you can paste a whole set of photo paths at once.

![Paperlift showing separate drop areas and path fields for one PDF and multiple photos](images/import.png)

In Finder, select the photos and press **⌥⌘C** to copy their paths. Paste them into **Photo paths** and click **Add**.

The review window shows the matched page and each mark Paperlift found. Hold Space to compare with the photo. Uncheck anything you want to leave out before saving.

![Reviewing two sample photos in Paperlift, with individual controls for handwriting and highlights](images/review.png)

## Matching tilted pages

Paperlift can use the paper edges to correct a tilted photo when the first match is weak. It checks the printed text before accepting the page and goes back to the full photo to pick up notes near the edges. Local alignment also helps with curved paper.

I tested two phone photos with an extra 27° of rotation and a 15% change in edge width. Version 0.3.10 could not find either page. Version 0.3.11 found both and exported the notes. This was a controlled test on the same two photos. Very blurry strokes and black ink directly over printed letters can still be hard to separate.

## What you get

### Handwriting in your own words

The vocabulary notes below the last paragraph stay in my handwriting. The phone photo is on the left and the exported PDF is on the right.

![Handwritten English vocabulary and Chinese notes below a paragraph, on paper and in the PDF](images/notes.png)

### Highlights you can select

The yellow and green marks become native PDF highlights over the original text. I ran two simulated sample pages through Paperlift and verified four highlight annotations in the exported PDF. The text on both pages stayed unchanged.

![Simulated yellow and green highlighter strokes on the left and the actual PDF annotations over the same words on the right](images/highlights.png)

### Notes that fit the margin

This note ran past the PDF boundary. Paperlift moved it inward so the first character fits without stretching the handwriting or changing the page size.

![A phone photo and PDF export showing the complete handwritten note in the left margin](images/margin.png)

<details>
<summary>Watch the handwriting comparison inline</summary>

![Phone photos and PDF exports showing vocabulary, a margin note and six lines above a chapter heading](demo.gif)

</details>

## How it works

1. Open a PDF and add photos of marked pages.
2. Review the matched pages and choose which marks to keep.
3. Export a copy. Notes outside the PDF boundary can move inward or shrink proportionally.

## What I checked

The clips compare crops from two phone photos with the exported PDFs. In *I Capture the Castle* (PDF page 8), the first character of a margin note was cut off in my previous build. It now fits. *Justice* (PDF page 1) shows the challenge of faint writing near the top edge.

Both photos matched the intended page. Across the two documents, all 84 pages retained their dimensions and text. All 56 existing annotations were retained. These checks cover document preservation. Faint strokes can still disappear, and fragments of print can be picked up as ink. Review the preview before saving.

This repository contains the demo images, video and overview. The books, original photos, app and source code are kept private.

# Awesome Image Text Editing

A curated list of tools for editing, reading, matching, and redacting text that is already in an image.

## Contents

- [Online editors](#online-editors)
- [Open-source libraries](#open-source-libraries)
- [Font identification and matching](#font-identification-and-matching)
- [Redaction](#redaction)
- [Tutorials and guides](#tutorials-and-guides)
- [Related awesome lists](#related-awesome-lists)
- [Contributing](#contributing)
- [License](#license)

## Online editors

- [Photopea](https://www.photopea.com/) — Use it when the wording is still a live layer, or when you want to repaint the pixels around a line yourself.
- [Canva](https://www.canva.com/) — Use Grab Text when you want image lettering turned into a text box and restyled from Canva's font library. That feature is part of Canva Pro.
- [TypeWeld](https://typeweld.com/) — Edit text online directly in an image, keeping the original font and color.
- [Adobe Express](https://www.adobe.com/express/) — Use it to place or restyle type in a browser layout. It fits a new design better than a line that is already flattened into a photograph.
- [Cleanup.pictures](https://cleanup.pictures/) — Brush over a line you want gone and fill that spot from the surrounding picture.
- [Clipdrop Cleanup](https://clipdrop.co/cleanup) — Paint out a word, a mark, or a small object when the goal is removal rather than a rewrite.

## Open-source libraries

- [Tesseract](https://github.com/tesseract-ocr/tesseract) — Read the words in an image on your own machine. It does not draw replacement lettering back onto the picture.
- [tesseract.js](https://github.com/naptha/tesseract.js) — Run Tesseract in the browser or in Node.js when the image should stay on the client.
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) — Detect and read text in photographs, including Chinese and other scripts.
- [EasyOCR](https://github.com/JaidedAI/EasyOCR) — Call a Python library when you need the text from a picture and support for many writing systems.
- [docTR](https://github.com/mindee/doctr) — Find text blocks on a page or a photo and read them, aimed at document images.
- [IOPaint](https://github.com/Sanster/IOPaint) — Run a self-hosted brush that fills in the area you mask, including a line of text. The repository is archived, so do not expect new releases.

## Font identification and matching

- [WhatTheFont](https://www.myfonts.com/pages/whatthefont/) — Upload a picture of lettering when you need the closest faces you can license from MyFonts.
- [Fontspring Matcherator](https://www.fontspring.com/matcherator) — Crop the letters in a logo or a photo and search Fontspring's catalog for a similar typeface.
- [Font Squirrel Matcherator](https://www.fontsquirrel.com/matcherator) — Match a picture of text against Font Squirrel's catalog of free fonts.
- [WhatFontIs](https://www.whatfontis.com/) — Upload a sample when you want to compare it with a large mix of free and commercial fonts.

## Redaction

- [Blur text in an image](https://typeweld.com/blur-text-in-image) — Cover a name, an email, or another private line when you still need the photograph.
- [Flameshot](https://flameshot.org/) — Blur or black out part of a screenshot before you share it. Linux and Windows.
- [ShareX](https://getsharex.com/) — Capture a Windows screen and blur or pixelate the text you do not want to publish.

## Tutorials and guides

- [Tesseract documentation](https://tesseract-ocr.github.io/tessdoc/) — Install Tesseract and read an image from the command line.
- [Photopea Learn](https://www.photopea.com/learn) — Short lessons for selecting and retyping text that is still a layer in the browser editor.
- [OpenCV inpainting tutorial](https://docs.opencv.org/4.x/df/d3d/tutorial_py_inpainting.html) — Reconstruct a masked area in Python, the usual first step when lettering has to be erased before anything new is drawn.
- [Superstorm PSD layer guide](https://huanghe0932-rgb.github.io/superstorm-psd/#split) — Follow the Windows example to turn clear lettering on a flat AI poster into editable Photoshop type layers with local OCR, then move the subject separately.

## Related awesome lists

- [Awesome OCR](https://github.com/kba/awesome-ocr) — Engines, file formats, and datasets for reading text from images.
- [Awesome deep text detection and recognition](https://github.com/hwalsuklee/awesome-deep-text-detection-recognition) — Papers and code for finding and reading text in photographs.
- [Awesome scene text recognition](https://github.com/chongyangtao/Awesome-Scene-Text-Recognition) — Research on reading text that appears in everyday scenes.

## Contributing

Open a pull request with one entry per tool. Use the same shape as the list above: the name, a working link, and one sentence that says when someone should use it. Add the entry to the category it actually belongs in.

Before you submit, check that the link opens and that the project is still maintained or clearly marked when it is not. Do not add badges, star counts, or affiliate links.

## License

This list is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The tools it links to keep their own licenses.

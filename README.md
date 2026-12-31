# Book finder
One page, `index.html`, with no build step or server. It calls Open Library, Gutendex, the Internet Archive, Crossref and OpenAlex from the browser.
Host it on any static host. Shops, libraries, languages and example searches are lists near the top of the script (`SHOPS`, `LIBS`, `LANG`, `PRESETS`).
The shortlist, read list and typed prices are stored in the visitor's own browser.

The Cite tab builds reference lists (APA, MLA, Chicago, Harvard, IEEE, Vancouver, BibTeX, RIS), exports Word and PDF, reads references out of PDF, Word and text files on the device, and keeps contacts in the visitor's browser. Emails open in the visitor's own mail app.
`lib/` holds Mozilla's pdf.js 4.10.38 (Apache 2.0, see `lib/PDFJS-LICENSE`).

`lib/scan/` powers "Scan a book": zxing-wasm 2.1.2 (MIT) reads barcodes and Tesseract.js 5.1.1 (Apache 2.0) reads cover text. Both load only when a photo is taken, and photos never leave the device.

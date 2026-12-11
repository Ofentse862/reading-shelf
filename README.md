# My Reading Shelf

A personal reading tracker that looks like a real bookshelf. Every book you have read stands on a wooden shelf as a spine, and its thickness comes from the page count.

## What it does

- **Four views:** the shelf (reading now, read, want to read), face-out covers, a list, and a year-by-year record with page totals.
- **Arrange by:** most recent, author, title, colour, thickness or your rating.
- **Add by typing:** a title, author or ISBN is searched in Open Library and Goodreads at once. Records from both are merged and ranked, and study guides and summaries are pushed down. ISBN-10 and ISBN-13 checksums are validated, and ISBN-10 is converted to ISBN-13.
- **Second attempt:** when nothing matches well, Claude reads the query like a librarian (typos, half-remembered titles, plot descriptions), suggests better searches and the search runs again.
- **Add by photo:** the page scans for an ISBN barcode first, using the browser's BarcodeDetector. If none is found, Claude reads the cover and returns the title, author and the cover's colour. The catalogues then confirm the match, and the photo becomes the book's cover.
- **Per book:** status, a 1 to 5 rating, start and finish dates, format, page count, spine colour and notes.
- **Backup:** copy the shelf as JSON, and load it back from a file.

## How it runs

It is one HTML file with no build step, written to run as a Claude artifact. On Claude it uses these capabilities:

- `db` and `user` to keep the shelf in your account
- `mcp` with the Firecrawl connector to reach Open Library (`firecrawl_scrape` on its search API) and Goodreads (`alexandria_library_read`, provider `goodreads-com`)
- `sample` with images, so Claude can read cover photos and repair weak queries

Opened as a plain web page, it still works as a shelf saved in `localStorage`, and you add books by hand.

## Notes

- Google Books was left out because its API refused requests made through the Firecrawl proxy.
- Catalogue cover images are not shown, because artifact pages cannot load remote images. Covers are drawn from the title unless you photograph your own copy.
- Each search uses about 6 Firecrawl credits.

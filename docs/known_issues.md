# Known issues

What is known to be wrong or missing and not planned, a line each, until the user takes one up.

- **`tools/docs.ern` reads a table directly under a paragraph's line as the paragraph's text.** Ernest's `Markdown` begins a table only after a blank line or another block (report Appendix G.2), where GitHub draws one, so the table's words count toward the paragraph's 150 and a path in it is reported at the paragraph's first line.
- **A pixmap that foreign code made may fault with a cause §5 and §12 do not give.** `toPpm` of one in a format of fewer than three bytes a pixel copies it into an `Rgb` pixmap by `create`, which faults with `the pixmap's bytes reach 2 GiB` where that copy reaches it, and `show` of one wider or higher than 16,777,216 faults with `a width or height is beyond 16777216`. No pixmap the library makes meets either.

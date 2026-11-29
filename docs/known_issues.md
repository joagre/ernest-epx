# Known issues

What is known to be wrong or missing and not planned, a line each, until the user takes one up.

- **`tools/docs.ern` reads Markdown by its own rules, but for code spans and fences.** A backtick escaped by `\` still opens or closes a span, a span runs on into a heading or a list item that follows its line with no blank line between, a line that begins with three backticks and holds another opens a fence where CommonMark reads a span, and an indented code block is read as prose, so the checker can pass over a path or check one that is code. It waits for Ernest's `Markdown.parse` to give each block its line, the template's ask, which Ernest's plan holds as its feedback 320.
- **A pixmap that foreign code made may fault with a cause §5 and §12 do not give.** `toPpm` of one in a format of fewer than three bytes a pixel copies it into an `Rgb` pixmap by `create`, which faults with `the pixmap's bytes reach 2 GiB` where that copy reaches it, and `show` of one wider or higher than 16,777,216 faults with `a width or height is beyond 16777216`. No pixmap the library makes meets either.

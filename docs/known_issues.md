# Known issues

What is known to be wrong or missing and not planned, written down so that nothing known goes unsaid: each line a corner a program must be built on purpose to meet, or a fact of the repository's own tests and tools. What a first user meets is not here, since it is fixed when found, or planned.

The lines stand under headings by what meets them, and a new line goes in its family; lines that say one thing are one. A line leaves by its kind. Where the design is silent or promises more than the code does, a sentence of the design states what the code does, the lines of that kind taken in one item. A misleading help or error text is mended, those lines in one item. A defect of the code is taken by the next item that changes that code, whose brief carries its family's lines, as [`agents.md`](agents.md)'s *The brief* says. A defect of Ernest's or of OTP's goes when it is mended there, and a line decided not built stays as the decision. A release reads every line against the code, as [`release.md`](release.md)'s *The readers* says.

## The repository's own tests and tools

- **`tools/docs.ern` reads a table directly under a paragraph's line as the paragraph's text.** Ernest's `Markdown` begins a table only after a blank line or another block (report Appendix G.2), where GitHub draws one, so the table's words count toward the paragraph's 150 and, on a first reader's page, its last sentence's 35, and a path in it is reported at the paragraph's first line.

- **`make` in GitHub's source download of a tag stops with `erl/epx is empty: git submodule update --init`, which needs a checkout.** The download carries no `.git` and an empty `erl/epx`, where the README clones with `--recursive`. The template's commits after its `v0.15.2` name `git clone --recursive` there, and have `make test` refuse a tree without `.git` before it builds.

## What `make release` carries

- **A port program or any other executable under `priv/` is carried with its debug information.** `release` strips each `.so` alone, so a NIF loses its debug information and such a file keeps it. A path of the checkout that such a file names is refused as a NIF's is.
- **A `CC` given on make's command line reaches each Erlang application's make without the map.** Make passes it down over the environment's, so what the application builds names the checkout's paths, and `release` refuses them.
- **A checkout at a path short enough to stand in a compiled file by chance, such as `/b`, is refused for a path it does not carry.** `release` refuses a file of the stage's `ebin/` or `priv/` that holds the path's bytes anywhere, and a short path can stand in a file's code or data.

## A pixmap that foreign code made

- **`fillArea` on a pixmap of 2 GiB or more that foreign code made may crash the node.** epx's fill of an area computes the address of its first pixel in an `int` (`epx_bugs.md` 40): `fillArea` near the far corner of a 4096 by 140000 `argb` pixmap crashed the VM. §4 bounds the library's own pixmaps below 2 GiB, and nothing checks one that foreign code made.

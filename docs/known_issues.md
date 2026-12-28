# Known issues

What is known to be wrong or missing and not planned, written down so that nothing known goes unsaid: each line a corner a program must be built on purpose to meet, or a fact of the repository's own tests and tools. What a first user meets is not here, since it is fixed when found, or planned.

The lines stand under headings by what meets them, and a new line goes in its family; lines that say one thing are one. A line leaves by its kind. Where the design is silent or promises more than the code does, a sentence of the design states what the code does, the lines of that kind taken in one item. A misleading help or error text is mended, those lines in one item. A defect of the code is taken by the next item that changes that code, whose brief carries its family's lines, as [`agents.md`](agents.md)'s *The brief* says. A defect of Ernest's or of OTP's goes when it is mended there, and a line decided not built stays as the decision. A release reads the lines against the code, as [`release.md`](release.md)'s *The readers* says.

## What `make release` carries

- **A port program or any other executable under `priv/` is carried with its debug information.** `release` strips each `.so` alone, so a NIF loses its debug information and such a file keeps it. A path of the checkout that such a file names is refused as a NIF's is.
- **A `CC` given on make's command line reaches each Erlang application's make without the map.** Make passes it down over the environment's, so what the application builds may name the checkout's paths, and `release` refuses a path that is left once it has stripped the file.
- **A checkout at a short path, such as `/src` or `/code` in a container, may be refused for a path it does not carry.** `release` refuses a file of the stage's `ebin/` or `priv/` that holds the path's bytes anywhere, and a short path can stand in a file's code or data: `/src` stands in a NIF that names its source `libsodium/src/libsodium/sodium/codecs.c`. A clone at a longer path does not meet it.
- **The strip alone keeps the checkout's path out of epx's NIF.** epx's own Makefile sets `CC`, which wins over the environment's, so the option `-ffile-prefix-map` never reaches epx's C, and a NIF that `make` built names the checkout. `release` strips the NIF, and refuses one that still names the path.

## A checkout's path

- **Some target fails where the path of a checkout or of an unpacked archive holds a `'`, a `"`, a backtick or a `$`.** The recipes write the path between quotes, so the shell stops with a syntax error or reads another path.
- **A checkout whose path holds a space cannot build epx.** epx's own `make` takes the application's name from the path without quotes, and stops with `No rule to make target`. The option that keeps the path out of what the C compiler writes, `-ffile-prefix-map`, would be split at the space too.

## A run by hand

- **`make format` under an `ern` before 0.16.0 is not refused, and may lay the modules out in that `ern`'s own layout.** Such an `ern` lays out each module it can read, and ends with an error where it cannot read one. Where the two layouts differ, `make test` under the release `package.conf` names refuses the modules, with the command that lays them out again.
- **A run at the checkout's top without `--libs-dir erl` finds no `priv/` of epx's, where the checkout's directory is neither `epx` nor begins with `epx-`.** epx finds its `priv/` by its application's name alone, and the host takes the root package's directory's name, up to its first `-`, for the application's (report §11.9), so in the clone `ernest-epx` epx's on_load fails, and the run faults after the host's warning. Ernest keeps the host's rule, as ernest-language/ernest#143 decided. Every target that runs at the checkout's top passes `--libs-dir erl`. epx stands under `erl/` as a submodule, so the line stays until epx itself takes the `priv/` beside its module's `ebin/` where `code:priv_dir` answers `{error, bad_name}`.

## A pixmap that foreign code made

- **`fillArea` on a pixmap of 2 GiB or more that foreign code made may crash the node.** epx's fill of an area computes the address of its first pixel in an `int` (`epx_bugs.md` 40): `fillArea` near the far corner of a 4096 by 140000 `argb` pixmap crashed the VM. §4 bounds the library's own pixmaps below 2 GiB, and nothing checks one that foreign code made.

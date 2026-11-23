# Epx

*The Importance of Being Ernest, a Trivial Comedy for Serious People*

Epx is a 2-D library for [Ernest](https://ernest-lang.org): pixmaps and their pixels, lines, ellipses and polygons drawn with a graphics context, and a window that shows a pixmap on the screen. It stands over [epx](https://github.com/tonyrog/epx), the pixel library for Erlang.

![Six pictures the examples draw: Whitted's glass and mirror spheres, a flock of boids, a clock face, the Sierpinski gasket, the Mandelbrot set, and the Boing ball above a mirror floor](assets/collage.png)

The six pictures are what the six programs of [`examples/`](examples/README.md) draw, the flock the last of its 200 steps, Whitted's spheres with sixteen samples where `make examples` takes one; [`assets/README.md`](assets/README.md) says how a picture is made from a program's output.

The gasket is this function, from [`examples/sierpinski.ern`](examples/sierpinski.ern):

```ernest
fn subdivide(pixmap : Epx.Pixmap,
             window : Optional(Epx.Window),
             x : Int,
             y : Int,
             side : Int) : Unit =
    if side == 1 then {
        Epx.putPixel(pixmap, x, y, Epx.rgb(shade(x), shade(y), 255 - shade(x)));
        match window {
            Some(shown) -> Epx.Window.showArea(shown, pixmap, x, y, 1, 1)
          | None -> Unit
        }
    } else {
        let half = side / 2;
        subdivide(pixmap, window, x + half / 2, y, half);
        subdivide(pixmap, window, x, y + half, half);
        subdivide(pixmap, window, x + half, y + half, half)
    }
```

A pixmap is changed in place, so the three calls write one pixmap and `subdivide` answers `Unit`. The window is there when the program is run with the word `show` after its file: the gasket then grows on the screen in the order the recursion draws it.

To draw all six, with what *Building* names in place:

```
git clone --recursive https://github.com/joagre/ernest-epx.git
cd ernest-epx
make examples
```

`make examples` builds the library and every example and runs each, writing its picture to `build/examples/<program>.ppm`, which an image viewer opens. On a machine with a screen the word `show` after the file shows the picture in a window as well, and the ray tracers take a count of workers first; [`examples/README.md`](examples/README.md) gives that line for each.

The window shows a pixmap on the screen and takes nothing back from it, nothing of epx's events. Epx is a library and not a program: a program adds it to its load path, as *Using it* says.

Its modules are `Epx`, over pixmaps and the drawing functions, `Epx.Gc`, over the graphics context they draw with, and `Epx.Window`, over the window that shows a pixmap. Their pages stand in the release's archive as `docs/man/epx.md`, `docs/man/epx/gc.md` and `docs/man/epx/window.md`, and in a checkout under `build/`, once `make doc` has written them. The release is 0.2.0.

## Using it

A program outside this repository puts the library's build on its load path when it is compiled and when it is run, and the `ebin`s of epx and of tree_db, which epx's application depends on, when it is run, `<repo>` standing for this repository's path once `make` has built it:

```
ern build --load-path <repo>/build main.ern
ern run --load-path <repo>/build --libs-dir <repo>/erl main.erc
```

`main.ern` is a module whose `export fn main() : Unit` is the program's entry point, as Ernest's guide has it; without the `export`, `ern run` finds no `Main.main`.

The archive `make release` writes, built on Linux x86-64 with the NIF compiled there, is a package as Ernest's report §11.9 has one: `epx-<version>/` holds `package.conf`, `VERSION`, `src/` and `build/`, and epx's and tree_db's compiled Erlang in one `ebin/`, with epx's `priv/` beside it. A program names it by an entry of its own `package.conf` and puts the archive under its `lib/`; `ern unpack` unpacks it there, `ern build` builds it, and a run loads it with no option. The archive of 0.2.0, published beside its tag, https://github.com/joagre/ernest-epx/releases/download/v0.2.0/epx-0.2.0.tar.gz, was built on `ern 0.5` and holds the layout before, `build/` beside `lib/epx/` and `lib/tree_db/`.

## Building

It needs [Ernest](https://ernest-lang.org) on your `PATH`, the release `package.conf` names or a later one, `ern 0.11.0`; `make` says so where an earlier is found. `ERN=path/to/ern make` names another `ern`: its directory stands first on `PATH` for everything the build starts, so whatever names `ern` by its name, a test or an example's shell, runs that one too. A file not called `ern` is not reached this way.

```
make            # builds: lib/ filled, each package and then the library compiled
make test       # the layout, every module's tests, test/ and the examples where they exist,
                # then the documents and the design's citations,
                # refusing any paragraph past 150 words, any comment or
                # text a user reads that names the project's history,
                # any command whose description stands without its #,
                # and any Ernest block of the README that no module holds
make examples   # each program of examples/ built and run, what it writes under build/examples/
make release    # the archive, build/epx-VERSION.tar.gz, and its checksum beside it
```

Clone with `--recursive`: epx and tree_db are git submodules under `erl/`, which `make lib` builds there by their own `make`, its NIF among it, each with its `ebin` and `priv`, which the tests and the examples take by `--libs-dir erl`. epx's NIF needs a C compiler and the X11 and xcb headers, and epx's own `make` prints warnings from its C and Erlang sources, which are expected. `make doc` writes the modules' pages under `build/`, `make format` lays the modules out, and `make clean` removes what the build and `make lib` wrote, and leaves each archive under `lib/`.

## The documents

In the repository, `docs/README.md` says what each document is.

The tests live in the modules they test, which `make test` runs; `tools/` holds the checker of the documents, and [`examples/`](examples/README.md) programs that use the library, which `make examples` builds and runs, and `make test` before its check of the documents.

## License

Epx is released under the Zero-Clause BSD license, 0BSD, the terms in [`LICENSE`](LICENSE). epx itself is under the MIT license, carried with its notice in [`THIRD_PARTY_LICENSES`](THIRD_PARTY_LICENSES).

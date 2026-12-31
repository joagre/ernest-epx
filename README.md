# Epx

*The Importance of Being Ernest, a Trivial Comedy for Serious People*

Epx is a 2-D library for [Ernest](https://ernest-lang.org): pixmaps and their pixels, lines, ellipses and polygons drawn with a graphics context, and a window that shows a pixmap on the screen. It draws no text, and it writes a picture as a PPM file but reads none. It stands over [epx](https://github.com/tonyrog/epx), the pixel library for Erlang.

The module pages stand at [ernest-lang.org/packages/ernest-epx/](https://ernest-lang.org/packages/ernest-epx/). Each page there names its release, and `make doc` writes this checkout's under `build/doc/`.

![Six pictures the examples draw: Whitted's glass and mirror spheres, a flock of boids, a clock face, the Sierpinski gasket, the Mandelbrot set, and the Boing ball above a mirror floor](assets/collage.png)

The six pictures are what the six programs of [`examples/`](examples/README.md) draw. The flock is at the last of its 200 steps. Whitted's spheres are traced with sixteen samples a side, 256 rays a pixel, where `make examples` traces one ray a pixel. [`assets/README.md`](assets/README.md) says how a picture is made from a program's output.

The gasket is this function, from [`examples/sierpinski.ern`](examples/sierpinski.ern):

```ernest
fn subdivide(pixmap : Epx.Pixmap, x : Int, y : Int, side : Int) : Unit =
    if side == 1 then
        Epx.putPixel(pixmap, x, y, Epx.rgb(shade(x), shade(y), 255 - shade(x)))
    else {
        let half = side / 2;
        subdivide(pixmap, x + half / 2, y, half);
        subdivide(pixmap, x, y + half, half);
        subdivide(pixmap, x + half, y + half, half)
    }
```

A pixmap is changed in place, so the three calls write one pixmap and `subdivide` answers `Unit`. Given the word `show` after the file it writes, the program shows the finished gasket in a window too.

To draw all six, once what *Building* names is installed:

```
git clone --recursive https://github.com/joagre/ernest-epx.git
cd ernest-epx
make examples
```

`make examples` builds the library and every example and runs each, writing its picture to `build/examples/<program>.ppm`, which an image viewer opens. On a machine with a screen, the word `show` after the file shows the picture in a window as well. The ray tracers take their counts between the file and `show`: the workers, and then for Whitted's spheres the samples a side. [`examples/README.md`](examples/README.md) gives that line for each.

The window shows a pixmap on the screen, and nothing comes back from it: no key, no click and none of epx's other events reach the program. Epx is a library and not a program: a program adds it to its load path, as *Using it* says.

Its modules are `Epx`, over pixmaps and the drawing functions, `Epx.Gc`, over the graphics context they draw with, and `Epx.Window`, over the window that shows a pixmap. The last release is 0.9.0.

Each module has a page, and a manual page that says the same:

- In the release's archive the pages are `docs/modules/epx.md`, `docs/modules/epx/gc.md` and `docs/modules/epx/window.md`. The manual pages stand under `docs/man/`: `man -M docs/man Ernest.Epx.Gc` reads one.
- In a checkout `make doc` writes the pages under `build/doc/` and the manual pages under `build/man/`: `man -M build/man Ernest.Epx.Gc` reads one.

## Using it

A program outside this repository finds the library in one of three ways: by its load path, installed beside `ern`, or as a package that the program's `package.conf` names.

### By the load path

The program puts the library's build on its load path when it is compiled and when it is run. A run needs epx, the Erlang library this one stands over, too: `--libs-dir` names the directory that holds it. Below, `<repo>` stands for this repository's path once `make` has built it:

```
ern build --load-path <repo>/build main.ern
ern run --load-path <repo>/build --libs-dir <repo>/erl main.erc
```

`main.ern` is a module whose `export fn main() : Unit` is the program's entry point, as Ernest's guide has it. `examples/sierpinski.ern`, whose function stands above, is such a program whole: it draws into a pixmap and writes it as a PPM image to the file named after `main.erc`, and with no file named it prints how it is used. Without the `export`, `ern run` refuses it: `Main.main is a function Main keeps private; an entry point is an exported fn of no parameters whose result is Unit`.

### Installed

`make install`, in a checkout or in the unpacked archive, builds the library and, by `ern install`, adds it to the installation of the `ern` that runs, with its manual pages and its license notices. `ern install epx-0.9.0.tar.gz` does the same with the release's archive, not unpacked. A program with no `package.conf` of its own then loads the library with no option:

```
ern build main.ern
ern run main.erc
```

Once the library is installed, the two commands of *By the load path* are refused, the first with `Epx is the package epx's` and the second with `both hold the application epx, and the host loads one`. `man Ernest.Epx.Gc` and the like read the pages where `man` reads Ernest's own, and `make uninstall`, or `ern uninstall epx` where there is no checkout, takes the library and its pages out.

### As a package

The program's `package.conf` names the release's archive by its name, its version, its URL and its digest. Its `ernest` names the least Ernest release the program is written for, which cannot be earlier than the library's:

```
{
  "ernest": "1.0.0",
  "packages": [
    {
      "name": "epx",
      "version": "0.9.0",
      "url": "https://github.com/joagre/ernest-epx/releases/download/v0.9.0/epx-0.9.0.tar.gz",
      "sha256": "<the 64 hexadecimal digits of epx-0.9.0.tar.gz.sha256>"
    }
  ]
}
```

The digest is published beside the archive, and the first `curl` below prints it. You download the archive to the program's `lib/` yourself, since `ern unpack` reads no network. `ern unpack` checks the digest and unpacks the archive there, `ern build` builds it before the program, and a run loads it with no option. With the module `main.ern` in the program's `src/`:

```
mkdir -p lib
curl -L https://github.com/joagre/ernest-epx/releases/download/v0.9.0/epx-0.9.0.tar.gz.sha256
curl -L -o lib/epx-0.9.0.tar.gz https://github.com/joagre/ernest-epx/releases/download/v0.9.0/epx-0.9.0.tar.gz
ern unpack
ern build src
ern run build/main.erc
```

The archive of 0.9.0, published beside its tag with its checksum, is https://github.com/joagre/ernest-epx/releases/download/v0.9.0/epx-0.9.0.tar.gz, built with `ern 1.0.0`, the release its `package.conf` names and the least that builds it. A release of Ernest with a higher major number, 2.0.0 or later, may refuse it or change what it does.

The archive is a package as Ernest's report §11.9 has one. Its directory, `epx-<version>/`, holds `package.conf`, `VERSION`, `src/` and `build/`, and epx's compiled Erlang in `ebin/`. Beside `ebin/` stands epx's NIF, `priv/epx_nif.so`, the one file of epx's `priv/` the library loads. There `make examples` builds and runs the examples, with epx's `ebin` at the archive's top on the load path.

### The machines the archive serves

The published archive is built on Linux on x86-64 with the NIF compiled there. That NIF loads on Linux on x86-64, with glibc 2.33 or later and the X11 and xcb libraries, on Debian and Ubuntu the packages `libx11-6` and `libxcb1`. Neither `ern unpack` nor `ern install` checks the machine. On any other machine, `ern unpack`, `ern build` and `ern install` succeed without a word. When the program runs there, the host warns that the NIF did not load, and each call that reaches the C faults.

Where epx's C builds, a checkout of the release's tag serves another machine. `make install` there enters the library into the installation. Or `make release` there writes an archive for that machine, `build/epx-<version>.tar.gz`, and its digest beside it. You copy that archive to the program's `lib/`. The program's entry then names that archive's digest and leaves out the URL, since the archive is published nowhere.

## Building

It needs [Ernest](https://ernest-lang.org) on your `PATH`: `ern 1.0.0`, the release this repository's `package.conf` names, or a later one with the same major number. A release of Ernest with a higher major number may refuse the library or change what it does. Before you use one, wait for a release of the library written for it. `ERN=path/to/ern make` names another `ern`, and its directory stands first on `PATH` for everything the build starts. In a checkout, `make test`, `make format`, `make install` and `make release` need git too, and `make release` needs `sha256sum` and `strip`. The repository has a submodule under `erl/`, so it is cloned with `--recursive`.

Where only root may write, as under `/usr/local`, run `make` as yourself first, then `sudo env PATH="$PATH" make install`, so that nothing in the checkout is compiled again and its files stay yours. Run `make uninstall` as `sudo env PATH="$PATH" make uninstall`. `env PATH="$PATH"` gives root your `ern` and `erl`, which its own `PATH` may lack. Where you built with `ERN=path/to/ern`, each `sudo` line ends with the same `ERN=path/to/ern`.

```
make            # builds: epx under erl/ by its own make, then the library compiled
make lib        # lib/ filled by ern unpack, and each Erlang application ERL_DEPS names built by its
                # own make
make test       # in a checkout: the check of the layout, every module's tests, test/ and the examples
                # where they exist, a build and a run of a program that depends on this one, and
                # the check of the documents
make examples   # each program of examples/ built and run, what it writes under build/examples/
make doc        # the module pages under build/doc/, and the manual pages under build/man/man3/
make format     # lays every module out, as make test checks
make probe      # in a checkout, on a display: the maintainer's check that no message epx sends
                # about a window reaches the program that opened it (docs/design.md §11)
make release    # in a checkout: make test, then the archive, build/epx-VERSION.tar.gz, and its
                # checksum beside it; needs an ern from a release, not a development build, and every
                # change committed
make install    # builds, then enters the library, its manual pages and its license notices
                # into the installation of the ern that runs, by ern install
make uninstall  # takes the library and its pages out of that installation, by ern uninstall
make clean      # removes what the build wrote, and leaves the archives under lib/
```

Each target that builds the library stops under an `ern` older than the release `package.conf` names, with a line that names both releases.

In a checkout between releases, `VERSION` names the release the checkout works toward, with `-dev` after it, `0.9.1-dev`. `make install` there installs the build as that version. `make release` refuses there, since another program's `package.conf` can name only a release.

`make release` carries the packages under `lib/` and what is built under `erl/` as they stand. It does not check that each package there is one `package.conf` names, or that git tracks each source under `erl/`. An archive to publish is therefore made in a fresh clone.

epx is a git submodule under `erl/`, which `make lib` builds there by its own `make`, its NIF among it. That takes Erlang's compiler and its C headers, a C compiler, and the X11 and xcb headers. On Debian and Ubuntu, install `make`, `gcc`, `libx11-dev` and `libxcb1-dev`. Erlang's compiler and headers come with an Erlang built from source. Where Erlang is from Debian's or Ubuntu's packages, the headers are `erlang-dev`.

epx's own `make` may print warnings from its C and Erlang sources, which are expected. On a machine without `pkg-config` it also prints `pkg-config: not found`, also expected: epx then builds no Wayland backend. It builds one only where `pkg-config` finds Wayland's headers and `wayland-scanner` is on `PATH`.

The tests and the examples take epx's `ebin` and `priv` by `--libs-dir erl`. Without it, a program under the checkout, run from the checkout's top, finds another copy of epx: the checkout is a package, whose own `ebin/`, which `make lib` lays out there, stands on the load path of such a run. epx then looks for its NIF by the name of the directory that holds that `ebin/`. It finds the NIF where the name is `epx` or begins with `epx-`, and not in the `ernest-epx` that `git clone` makes. There a call faults with `epx's on_load function failed`, once the host has written why.

`lib/` holds the packages `package.conf` names, and it names none. The module pages are CommonMark, and the manual pages roff. `make clean` also removes the archive `make release` wrote, and the `ebin/` and `priv/` that `make lib` laid out at the top from `erl/`. It leaves what epx's own `make` built under `erl/`.

## The documents

In the repository, `docs/README.md` says what each document is. [`CHANGES.md`](CHANGES.md) says what each release changes, and what a user of the release before must change.

The tests live in the modules they test, which `make test` runs. In the repository, `test/` holds two modules of tests that run programs end to end, with the checkout as their working directory, and `make test` runs them too. `two_nodes.ern` runs a program on two nodes. `no_backend.ern` opens a window where epx has no backend that shows one. `tools/` holds the checker of the documents, which `make test` runs last. [`examples/`](examples/README.md) holds programs that use the library, which `make examples` builds and runs, and which `make test` runs before its check of the documents.

Report a security hole privately, through the *Security* tab of [the repository](https://github.com/joagre/ernest-epx), *Report a vulnerability*, and not in an issue.

## License

Epx is released under the Zero-Clause BSD license, 0BSD, the terms in [`LICENSE`](LICENSE). epx itself is under the MIT license. [`THIRD_PARTY_LICENSES`](THIRD_PARTY_LICENSES) carries its notice, and those of the code epx holds that is not its own.

# Changes

Each release's note, newest first, from the release after 0.2.0 on. Between releases, the first section says what the next release will change. In the repository, `docs/release.md` says what a section holds and when it is written.

## 0.9.1, unreleased

- `make test` ends with the line `make test passed` where it passes: `docs/build.md`, *Test*.

## 0.9.0, 2026-12-31

The ninth release, built with `ern 1.0.0`, from Ernest's archive `ern-1.0.0.tar.gz`, where 0.8.0 was built with `ern 0.17.1`. The library's functions do what 0.8.0's did, and epx is pinned at its `1a7089a`, as in 0.8.0. What changes is the Ernest the library is written for, and what the pages say.

**Moving from 0.8.0.** What a program or an operator of 0.8.0 changes:

- Ernest is installed anew: `ern 1.0.0`, the least release that builds the library. A program of `ern 0.17` changes as Ernest's own notes say, in the `CHANGES.md` installed under `share/doc/ernest/`: README, *Building*.
- A program that names the library in its `package.conf` names `1.0.0` or a later release as its `ernest`, or `ern build` refuses it: Ernest's report §11.9.
- Where the library is installed beside `ern`, install it again, by `ern install epx-0.9.0.tar.gz`, or by `make install` in a checkout of `v0.9.0`. A new installation of Ernest has no library, and one made over an older installation keeps the old library, which `ern build` refuses: README, *Installed*.
- Where a program takes the library from a checkout by its load path, check out `v0.9.0` there and run `make` again. `ern build` refuses the build that stands there from before with `compiled by ern 0.17.1, and this is ern 1.0.0`, or the like: README, *By the load path*.

The other changes, each where it is read:

- The page now says that a window the program names no more may leave the screen at once, as in 0.8.0. A program names its window after its wait, as a call of `close` there does: `Epx.Window`'s page, *A window's life*.
- An `Antialiased` line lies up to half a pixel beside its place, a defect of epx's that 0.8.0 has too: `Epx.Gc.Style`'s page, and design §8.
- The page now says how `scale` takes the source's pixels, and which it leaves out, as in 0.8.0: `scale`'s page, and design §4.
- `drawPolygon` may crash the node where the host has no memory for the polygon's points, a defect of epx's that 0.8.0 has too. Where it has none for a fill's rows, the polygon draws nothing: `drawPolygon`'s page, and design §10.
- `make` takes an `ERN` that begins with `~`, and where no `ern` can be run it names the releases that build the library: the Makefile's comments.
- `make release` has `ern unpack` take the archive it wrote, and removes one that Ernest refuses: the Makefile's `release`.

## 0.8.0, 2026-12-28

The eighth release, built with `ern 0.17.1`, from Ernest's archive `ern-0.17.1.tar.gz`, where 0.7.0 was built with `ern 0.16.0`. The library's functions do what 0.7.0's did, and epx is pinned at its `1a7089a`, as in 0.7.0. What changes is who may write the archive's files once root has unpacked it, what the pages promise of a window, the notices the archive carries, and the Ernest the library is written for.

**Moving from 0.7.0.** What a program or an operator of 0.7.0 changes:

- Ernest is installed anew: `ern 0.17.0`, the least release that builds the library, or `ern 0.17.1`, which built the archive. A program of `ern 0.16.0` changes as Ernest's own notes say, in the `CHANGES.md` installed under `share/doc/ernest/`: README, *Building*.
- Where root unpacked an earlier archive of the library with `tar`, another user of the machine may be able to change its files. The next `make` that root runs there then runs what they changed, as root. The files belong to the user and the group the archive names. Where the machine has none of that name, they belong to the archive's numbers: user 1000 and group 1001, or 1001 for both in 0.1.0's. The owner may write the files, and so may each member of the group. What to do stands below. Files that `ern unpack` wrote belong to the user who ran it, and need nothing.

**Where root unpacked an earlier archive.** `ls -l` in the directory shows the owner and the group. Where the owner, or any member of the group, is a user you would not let act as root:

1. Run nothing in the directory, and remove it.
2. Where root installed the library from there, take it out with `ern uninstall epx`, by the `ern` of the installation that holds it.
3. Install this release.

Nothing shows for certain whether a file was changed. Where root has run `make` in the directory, any such user may have acted as root on the machine.

The other changes, each where it is read:

- Every file of the archive is root's, by number, and only its owner may write it: the Makefile's `release`.
- Under `use Epx.Window` the type is written `Window`, and the examples write it so. `Epx.Window` written whole is accepted too: `Epx.Window`'s page.
- The pages no longer promise that a window out of sight keeps its picture. On some desktops a window that was covered or minimized is white until something is shown in it again, and one pixel is enough. A window keeps its size from its first `show` on, and one closed while it is minimized may come back: `Epx.Window`'s page, *Out of sight* and *Bounds*, `close`, and design §11.
- Where `Epx.Window.open` finds no backend that shows a window, the caller's line on standard error no longer ends by naming the callee. The causes are as they were: `open`.
- The pages say what else they left out: where `scale` crashes the node, that a triangle with no fill writes each corner's pixel twice, what the end of the display does to a program, and that a node opens epx's backend once: `scale`, `drawTriangle`, and `Epx.Window`'s *The backend* and *The display*.
- `make install` and `make uninstall` refuse a `DESTDIR`, as they refuse a `PREFIX`, since `ern install` writes into the installation of the `ern` that runs: the Makefile's head.
- `make install` enters a library that every user may read, whatever mask the checkout was made under: the Makefile's `install`.
- `make test`, `make install`, `make release` and `make format` refuse a checkout where git tracks a symbolic link, a submodule outside `erl/`, or a file under `src/`, `examples/` or `assets/` whose name holds a character the shell could read as its own. The refusal names each such file. In the repository, `docs/build.md` says more.
- With no `ern` that can be run, `make` names the release it needs, Ernest's site and `ERN=`. Before, it ended in `make: ern: No such file or directory`: the Makefile's `lib`.
- After this release, `VERSION` in a checkout between releases ends in `-dev`, and `make release` refuses there: README, *Building*.
- The README says where to report a security hole, gives the commands for each way to use the library, and names Erlang's headers among what the build takes: README, *Using it*, *Building* and *The documents*.
- The archive and the installation carry the notices of the code that epx holds and that is not its own: libschrift's, Wings 3D's and xdg-shell's. Every earlier archive holds code of the first two and lacks their notices: `THIRD_PARTY_LICENSES`.

## 0.7.0, 2026-12-23

The seventh release, built with `ern 0.16.0`, from Ernest's archive `ern-0.16.0.tar.gz`, where 0.6.0 was built with `ern 0.15.0`. The library's functions do what 0.6.0's did, and epx is pinned at its `1a7089a`, as in 0.6.0: what changes is the Ernest it is written for, how it is built and tested, and what its pages say.

**Moving from 0.6.0.** What a program or an operator of 0.6.0 changes:

- Ernest is installed anew, `ern 0.16.0`, the release `package.conf` names, and a program of `ern 0.15.0` changes as Ernest's own notes say, in the `CHANGES.md` installed under `share/doc/ernest/`: README, *Building*.
- In a checkout where `sudo make install` ran after `make`, root owns the `ebin/` and `priv/` at the top. Remove both as root once, `sudo rm -rf ebin priv` there, then run `make` as yourself before the next `sudo env PATH="$PATH" make install`; from now on `make lib` writes them only where they change, so the checkout's files stay yours: README, *Building*.

The other changes, each where it is read:

- `make test` refuses before its build, under `make -j` too, in a tree without `.git` or where git does not answer; 0.6.0's refused only once it had built the library. `make release` refuses where git does not answer, with `make release in a checkout asks git which files it tracks, and git did not answer`, where 0.6.0's ended in the shell's `git: not found`. Both are in README, *Building*, and the Makefile's head.
- `make test` where a module is not laid out names it with the command that lays it out, `ern format: src/epx.ern: not in the layout; ern format src/epx.ern lays it out`: README, *Building*.
- `make lib` in a tree without `.git` whose `erl/epx` is empty, as GitHub's download of a tag leaves it, names `git clone --recursive`, where it named `git submodule update --init`, which needs a checkout: the Makefile's head.
- `make test` runs the program it builds that depends on the library, which loads each of epx's Erlang modules through `lib/epx`, so that one missing from the top `ebin/`, or the NIF from the top `priv/`, fails it: the Makefile's head.
- `make format` runs in an unpacked archive, where it named `tools/`, which the archive does not carry: README, *Building*.
- *Building* says where an older `ern` stops, one from 0.14.0 on at `make lib`, and what `make format` does under an `ern` before 0.16.0, and its table lists `make lib`, `make format` and `make clean`: README, *Building*.
- The README says that neither `ern unpack` nor `ern install` checks the machine the archive's NIF needs, and that elsewhere the host warns that the NIF did not load: README, *Using it*.
- The README links the module pages at [ernest-lang.org/packages/ernest-epx/](https://ernest-lang.org/packages/ernest-epx/), where it linked `/projects/`: README, after its opening.
- Where the library is installed, or is a package the program names, a run that gives epx's `ebin` by `--libs-dir` is refused, `both hold the application epx, and the host loads one`, as `ern 0.16.0` refuses it, where the pages named the refusal of the library's build alone: `Epx`'s page, README, *Using it*.
- The examples name `Epx.Window` and `Epx.Gc` by a `use`, and so do the pages' examples that name one at more than one site, as Ernest's style guide has it (report §4.2), and `Epx.Window`'s page says that the type is still written `Epx.Window` under `use Epx.Window`: each example's code, the pages of `Epx`, `Epx.Gc` and `Epx.Window`.
- The pages say that, before the first call that faults for want of epx's NIF, the host writes why the NIF did not load. They said it wrote it first, and a reader could take that as before each such call: design §5, `Epx`'s page.

## 0.6.0, 2026-12-20

The sixth release, built with `ern 0.15.0`, from Ernest's archive `ern-0.15.0.tar.gz`, where 0.5.0 was built with `ern 0.14.0`. The library's functions do what 0.5.0's did, and epx is pinned at its `1a7089a`, as in 0.5.0: what changes is how the library is built, installed and packed, and what its pages say of what faults.

**Moving from 0.5.0.** What a program of 0.5.0 changes:

- Ernest is installed anew, `ern 0.15.0`, the release `package.conf` names, and a program of `ern 0.14.0` changes as Ernest's own notes say, in the `CHANGES.md` installed under `share/doc/ernest/`: README, *Building*.

The other changes, each where it is read:

- `make release` in an unpacked archive refuses before anything else, `make release runs in a checkout of the repository; this directory has no tools/`, where it ran `make test` and stopped at that one's refusal: the Makefile's head.
- `make release` in a tree that holds `tools/` and no `.git` refuses first, `make release runs in a checkout of the repository; this directory has no .git`, and `make test` refuses once it has built the library, `make test runs in a checkout of the repository; this directory has no .git`, where both ran every test before the checker of the documents failed: README, *Building*, and the Makefile's head.
- `make release` refuses first where `PATH` finds no `sha256sum`, where it failed at its last step: README, *Building*, and the Makefile's head.
- `make install` in a checkout refuses where git does not list the files it tracks, before anything is staged or installed, where it handed `ern install` a tree without the library's sources: README, *Building*, and the Makefile's head.
- The README names the machines the archive's NIF loads on, Linux on x86-64 with glibc 2.33 or later and the X11 and xcb libraries, and says that elsewhere the library is built from a checkout, by `make install` or by `make release` for that machine: README, *Using it*.
- In a checkout, `make` lays epx's compiled Erlang and its NIF out at the top, in `ebin/` and `priv/`, as the archive holds them, so that a checkout linked under a program's `lib/epx` loads epx, where its first call faulted with `no module epx on the load path`; `make clean` removes them. A run of a program under the checkout, started there without `--libs-dir erl`, then takes that `ebin/`, and unless the checkout's directory is `epx` or begins with `epx-`, its first call faults with `epx's on_load function failed` after the host's reports, where it faulted with `no module epx on the load path`: README, *Building*, and design §5.
- The archive's NIF carries no debug information, which made up three quarters of its size, and neither it nor epx's modules name the directory that built them; `make release` needs `strip`: README, *Building*.
- The README says where the module pages stand on Ernest's site, [ernest-lang.org/packages/ernest-epx/](https://ernest-lang.org/packages/ernest-epx/): README, after its opening.
- `make install` enters the library's license notices, `LICENSE` and `THIRD_PARTY_LICENSES`, into the installation with it, which `ern 0.15.0` copies with a package: README, *Using it*.
- The pages say that a NIF the host cannot load faults the first call as a missing one does, with `epx's on_load function failed` in the cause, the host writing why first: design §5, `Epx`'s page.
- The pages say how `toPpm` and `Epx.Window.show` fault on a pixmap that foreign code made: one wider or higher than 16777216 with `a width or height is beyond 16777216`, and for `toPpm` one in any format but `Rgb` whose copy in `Rgb` reaches 2 GiB with `the pixmap's bytes reach 2 GiB`. `toPpm`'s *Errors* names the pixels' bytes where the host cannot allocate them, where it named the file's, and says that a program out of memory for the file's bytes ends at once, as Ernest's report §10 has it, where it said a call faults there: design §5 and §12, `toPpm`, `Epx.Window.show`.
- `Epx.Window.open` under `xcb` where no X server answers may crash the node with nothing on standard error, which the pages said as ending it with no fault: design §11, `Epx.Window`'s *The backend*.
- A process killed during a call of the library's ends only once epx's function returns, and other processes' alarms and the program's end may wait for it, as Ernest's report §12 has it from 0.15.0: design §2, `Epx`'s *A call's cost*.
- The examples' opening comments run each example once `make examples` has run, since their lines write under `build/examples/`, which it makes; after `make` alone each failed with `not found`: each example's opening comment.
- *Using it* says that its two lines are refused once the library is installed, with `Epx is the package epx's`, since the installed library loads with no option: README, *Using it*.
- The README says that a program names an archive it built itself by the archive's own digest, under its `lib/`, its entry leaving out the URL: README, *Using it*.

## 0.5.0, 2026-12-13

The fifth release, built with `ern 0.14.0`, from Ernest's archive `ern-0.14.0.tar.gz`, where 0.4.0 was built with `ern 0.13.0`, and the first whose `make install` enters the library's manual pages with it. The library's functions say what 0.4.0's said, the type of the fill's style named anew, and epx is pinned at its `1a7089a`, as in 0.4.0.

**Moving from 0.4.0.** What a program of 0.4.0 changes:

- Ernest is installed anew, `ern 0.14.0`, the release `package.conf` names, and a program of `ern 0.13.0` changes as Ernest's own notes say, its `CHANGES.md`, installed under `share/doc/ernest/`: README, *Building*.
- `Epx.Gc.setFillStyle` takes and `Epx.Gc.fillStyle` answers an `Option(Style)`, as Ernest 0.14.0 names the type 0.13.0 called `Optional`: §7, §8.

The other changes, each where it is read:

- `make install` enters the library's manual pages into the installation with the library, where `man Ernest.Epx.Gc` and the like read them, and `make uninstall` takes them out: README, *Using it*.
- The ray tracers run their workers with `Process.runEach` and show their rows with `Option.forEach`, where they spawned each worker monitored, received a `Down` for each and matched on the window: their first comments.
- The archive's `ebin/` holds epx's `.beam` files and its `.app` file alone, where 0.4.0's held epx's `.gitignore` too.
- `EPX_BACKEND` names any backend epx was built with, `xcb` among them on Linux, as epx always did, where the page said that a name other than `x11`, `wayland`, `fb` and `none` opened none; under `xcb`, where no X server answers, `open` may end the node with no fault: §11, `Epx.Window`'s *The backend*.
- In an unpacked archive an example runs with `--load-path build` alone, as `examples/README.md` now shows in full, where it said to add `--load-path ebin`, which every run there has already.

## 0.4.0, 2026-12-06

The fourth release, built with `ern 0.13.0`, from Ernest's archive `ern-0.13.0.tar.gz`, where 0.3.0 was built with `ern 0.12.0`, and the first that `make install` enters into the installation of the `ern` that runs. The library's functions and their pages say what 0.3.0's said; epx is pinned at its `1a7089a`, as in 0.3.0.

**Moving from 0.3.0.** What a program of 0.3.0 changes:

- Ernest is installed anew, `ern 0.13.0`, the release `package.conf` names, and a program of `ern 0.12.0` changes as Ernest's own notes say, its `CHANGES.md`, installed under `share/doc/ernest/`: README, *Building*.

The other changes, each where it is read:

- `make install`, in a checkout or the unpacked archive, enters the library into the installation of the `ern` that runs, by `ern install`, and a program with no `package.conf` of its own then loads it with no option; `make uninstall` takes it out: README, *Using it*, *Building*.
- In a checkout `make doc` writes the manual pages under `build/man/man3/`, which `man -M build/man` reads: README.
- An example that cannot write its picture says why in words, `sierpinski: /x/y.ppm: not found`, where it wrote `Io.NotFound`, and ends with status 1, as its first comment says.

## 0.3.0, 2026-11-29

The third release, built with `ern 0.12.0`, from Ernest's archive `ern-0.12.0.tar.gz`, where 0.2.0 was built with `ern 0.5`, and the first whose archive is a package a program names in its own `package.conf`. epx is pinned at its `1a7089a`, which holds the fixes this library sent it. Each § names a section of the design, `docs/design.md`, which the repository and the archive hold.

**Moving from 0.2.0.** What a program of 0.2.0 changes:

- Ernest is installed anew, `ern 0.12.0`, the release `package.conf` names, and a program of `ern 0.5` changes as Ernest's own notes say, its `CHANGES.md`, installed under `share/doc/ernest/`: README, *Building*.
- The archive is named in the program's `package.conf`, with its name, `epx`, its version and its digest, as the README shows, and put under its `lib/`, where `ern unpack` unpacks it; a program run from a clone takes epx by `--libs-dir <repo>/erl`, where it stood under `lib/`: README, *Using it*.
- A window's close button reaches no process: 0.2.0 sent `{epx_event, Window, close}` to the process that opened the window, and a program that waited for it waits for good, and closes its window with `close` on a cue of its own, as the examples do on Enter: §11.
- `open` faults where epx opens the backend `none`, with `epx opened no backend that shows a window`, where it made a window that showed nothing: §11, §12.
- A window keeps the size it was given, and the window manager offers no resize: §11.
- What the drawing functions draw changes where 0.2.0 drew it wrong, by epx's fixes, so that a picture 0.2.0 drew may differ at those pixels: a line holds both its ends, and so does a polygon's edge; a filled triangle and a filled polygon cover their edges, each pixel once; and an ellipse and a rounded rectangle are the pixels whose centers they cover, with a border of one width all round: §9.

The other changes, each where the design holds it:

- `subPixmap` takes a rectangle of a pixmap as a pixmap that shares its pixels: §2.
- A pixmap a living process drops is freed at a collection of that process, which its pixels do not bring nearer: §2.
- A clip that another process sets meanwhile may be read half set, and a function may then write or read outside the pixmap, in the node's memory, which may crash the node: §2, §4.
- `copyTo` and `copyArea` write as from a copy of the source where the two pixmaps share pixels: §4.
- A scroll by 0 and 0 copies the common area, where it wrote nothing, and what a scroll between two pixmaps by both amounts writes is stated, where it was not: §4.
- A call with epx's NIF missing faults with a cause such as `foreign function epx:pixmap_create/3: epx's on_load function failed`, and one given a pixmap or a context the host has freed with epx's `badarg`: §5, §10.
- `Antialiased` smooths the edge of an ellipse's or a rounded rectangle's fill where the border's width is 0: §8.
- A drawing function may read a key more than once, so that one draw may hold both values of a key another process sets meanwhile: §9.
- `close` takes the window off the screen once the backend has drawn what was shown before it: §11.
- `EPX_BACKEND` names `x11`, `wayland`, `fb` or `none` in lower case, any other value, the empty one and a name epx was not built with among them, being `none`: §11.
- Two first shows of one pixmap at once fault in the second or, rarely, in neither: §12.

# Findings

The release review of 0.4.0, at `7e1ff80` on `ern 0.13.0`: K, the cold reader, and C, the code reader, over the diff since `v0.3.0` and each declaration 0.13.0's notes touch, run as `full_review.md` says. A line each until it is done, dropped or planned; each reader's whole list stands below.

- **C1.** §2 says the library starts no process of its own, and §11's `open` starts one. §2 says the library keeps none, the opener ending before `open` answers; the design's sentence on the user's word.
- **C2.** `test/no_backend.ern` says it runs `opened` on a node of its own, and it starts no node. Say a program of its own.
- **C3.** `examples/README.md` says the unpacked archive's `--load-path ebin` twice, and neither says it holds only with the archive's top under its own name. Say it once, with the name.
- **K2.** The README's `make clean` leaves out that it removes the archive `make release` wrote. Say so.
- **K5.** `Epx`'s page names `ern run` and `ern test` as taking epx by `--libs-dir`, and not `ern shell`. Name it.
- **K6.** §9's and `drawRoundedRectangle`'s sentence on a radius above half its side is hard to parse. Split it: a radius above half its side is that half; the design's sentence on the user's word.
- **K7.** `Epx.Window`'s *The first show* reads as a fact where it is a rule for the program. Say it as §12 does.
- **K9.** The README says epx's `make` prints warnings from its C and Erlang sources; the C ones depend on the compiler. Say it may.
- **K8.** `sudo make install`, where Ernest's installation needs root, runs the whole build as root in the checkout. To the template, which owns `make install` and the README's line.
- **C5.** The template's comment over `ERL_DEPS` calls the application of the program's name tracked, where here it is epx's submodule, as the template's README allows. To the template.
- **CE3.** The report's *node*: a program started with `--config-dir` in the glossary and §8.3, any running program in §3.11 and the pages. To Ernest, by its Feedback form.
- **KE7.** `ern install` carries no manual pages of the package, so after `make install` `man Ernest.Epx` finds nothing. To Ernest, by its Feedback form.

Answered by the template's `v0.13.2`: K1, O1. Dropped on the user's word, each with its reason in the log's *The release review of 0.4.0*: K3, K4, C4, what K wanted and could not find, KE1, KE2, KE3, KE4, KE5, KE6, KE8, CE1, CE2.

## K, the cold reader

K1. make release fails on a fresh clone with ern 0.13.0 (README:86; Makefile:377 `mv $$pages/modules/index.md`; comment Makefile:213): 0.13.0's ern doc writes `_index.md`. `mv: cannot stat 'stage/epx-0.3.0/docs/modules/index.md'`. A checkout with a stale index.md gets past it, and the archive carries the stale README.md and `_index.md`. Fix: the template's Makefile first.

K2. README:94 "`make clean` removes what ern built…" also deletes the release archive and checksum line 86 says make release writes under build/. Fix: say it removes build/, the archive among it.

K3. A checkout of main presents itself as 0.3.0: README:39 "The last release is 0.3.0", VERSION 0.3.0, but package.conf names 0.13.0 and src/epx.ern differs from the published 0.3.0, so make release writes a different epx-0.3.0.tar.gz and make install enters it as epx 0.3.0. Fix: a README sentence that a checkout between releases builds and installs under the last release's version.

K4. README:43-48 (*Using it*) gives options for a checkout only; for an unpacked archive used in place they appear only in examples/README.md:7 and :36, `--load-path ebin` in place of `--libs-dir erl`; the examples' first comments in the archive give `ern run: erl: no such file or directory, which --libs-dir names`. Fix: add `ern run --load-path <archive>/build --load-path <archive>/ebin main.erc` to *Using it*.

K5. The shell is never mentioned: Epx page (epx.md:15-18) "which `ern run` and `ern test` take by `--libs-dir`"; `ern shell --load-path <repo>/build --libs-dir <repo>/erl` and `:load Epx` works, found from `ern shell --help`. Fix: add "and `ern shell`, where `:load Epx` puts it in scope".

K6. Epx page, drawRoundedRectangle (epx.md:1187-1191): "each corner a quarter of an ellipse of radii `radiusX` and `radiusY`, a radius above half its side, `radiusX` the width's and `radiusY` the height's, being that half, 2.5 for a side of 5" is hard to parse; radii 100 on a 7 by 7 rectangle drew the 7 by 7 ellipse, as meant. Fix: "A radius above half its side, `radiusX` against the width and `radiusY` against the height, is that half, 2.5 for a side of 5."

K7. Window page, *The first show* (window.md:44-47): "A pixmap is shown for its first time by one process before any other shows it." reads as a fact about the library; it is a rule for the caller (raytracer.ern: "which two processes must not do at once"). Fix: "Show a pixmap for its first time from one process before any other shows it."

K8. README:52 does not say what happens where the installation is not writable: Ernest's message is clear (`ern install: …/lib/ernest/build/package: permission denied; run ern install as a user who may write there`), but `sudo make install` runs epx's build as root in the checkout; epx's make copies `priv/epx.a` and `priv/epx-config` again on every run. Fix: "where the installation needs root, run `make` first, then `sudo env PATH="$PATH" make install`."

K9. README:92 "epx's own make prints warnings from its C and Erlang sources": 15 Erlang warnings, no C ones, likely by compiler. Fix: "may print".

Wanted and not found: reading an image into a pixmap (no fromPpm, no PNG); output but PPM; text; input from the window; a wait until a show is on the screen; the size and place the window manager gave; an open polyline or arcs; manual pages after make install (KE7).

Ernest's: KE1, interpolation takes only a name or a field, `let errorText = Io.errorText(error);` at 6 example sites; ask a call inside `\{…}`. KE2, `List.length` gets no hint of `List.size`. KE3, a type's own operator takes two values of the type (§4.8), `fn scaled` 3 times. KE4, `Float.sqrt` and `Float.pow` answer `Optional`, a `None -> fault` arm at 5 sites. KE5, the shell's `:doc` with piped input shows headings plain and emphasis and code spans as written. KE6, a write into a missing directory says the file is `not found`. KE7, `ern install` carries no manual pages. KE8, `Io.show(pixmap)` prints the host's term, and a library over a foreign type has no way to give it a readable text.

Worked: a fresh clone's make in 22 s; make doc and `man -M build/man`; make examples, five pictures pixel-identical to assets/ and the clock by its time; make test (142, 50 and 2 cases); make format; make clean; a clone without `--recursive` told `git submodule update --init`; `ERN=`; *Using it*'s commands; the private main's message word for word; the faults without epx's ebin and NIF word for word; make install and uninstall from the checkout and the archive into its own copy of Ernest, programs then built, run, tested and loaded in the shell with no option.

Also worked: the project route with its own archive and digest; the published 0.3.0's checksum, and the archive working on 0.13.0 by the README's package.conf, its pages read by `man -M`; in its archive make examples and make install, make test refused clearly; 66 cases of the pages' claims; the 17 operations by hand; `open`'s fault paths for `EPX_BACKEND` none, bogus, empty, `X11` and `wayland`, and `DISPLAY=:77`; every example's usage and exit statuses; the ray tracers byte-identical across worker counts; the scheduler claims of tens of milliseconds.

Not checked: what a window shows, the framebuffer, earlier erns, memory and collection, the races, whitted16's picture, Debian's package list.

## C, the code reader

Read the diff `v0.3.0..7e1ff80` over `src/`, `test/`, `examples/`, `package.conf`, `.gitignore`, `.github/` and the Makefile's values and `probe`, and each declaration 0.13.0's notes touch. make test passed in its clone. Defects in the area: none.

O1. make release fails at 7e1ff80 on ern 0.13.0: `mv: cannot stat 'stage/epx-0.3.0/docs/modules/index.md'`; with `_index.md` it passes and the archive is whole; the stale name stands at Makefile:213 and docs/build.md:17 too, all the template's; the failed run leaves `stage/epx-0.3.0/`.

C1. design:58 (§2) "The library starts no process of its own", design:261 (§11) "`open` makes the window in a process of the library's own", window.ern:160 spawns it; §1 says "what it starts is §2's and §11's". Fix: narrow §2's sentence, or name §11's opener as the exception.

C2. test/no_backend.ern:6 "runs this module's `opened` on a node of its own", :42 "run to its end on a node of its own"; `ranWith` runs `ern run` without `--config-dir`, and report §8.3 says such a program is no node. Fix: "in a program of its own".

C3. examples/README.md:7 and :36 both say the unpacked archive's `--load-path ebin`, and line 7 is one sentence with a semicolon and two colons. It holds only while the archive's top keeps its name, since epx loads its NIF by `code:priv_dir(epx)` (erl/epx/src/epx.erl:352): in the staged tree renamed `unpacked`, every example faults with `foreign function epx:pixmap_create/3: epx's on_load function failed`, the host writing `{error,bad_name}`. `Epx`'s module doc leaves out the same condition. Fix: say it once, at line 36, with "the archive's top under its own name".

C4. test/two_nodes.ern:174 `let stderr = String.fromUtf8Lossy(nodes.a.stderr)` beside `nodes.b`: the name does not say whose. Fix: `stderrOfA`.

C5. The Makefile's values and `probe` hold, since the package shares its name with the Erlang application; the template's comment over `ERL_DEPS` calls `erl/NAME` "the program's own Erlang, tracked", here epx's submodule.

Ernest's: CE1, a hole takes only a name or a field (§2.5), so 14 bindings in the diff turn one-expression arms into blocks, and 6 sites keep `"…: " <> Io.errorText(error)` where 11 bind; ask a hole that holds a call. CE2, style.md:35 "No string holds holes alone, and a line end beside a hole is text." could not be applied with certainty to two_nodes.ern:175-177, and no tool checks it. CE3, the glossary and §8.3 say a program without `--config-dir` is no node, and §3.11 ("A foreign type is bound to its node") and the pages that follow it say node of any program; ask one sense.

Counted changed: `toPpm` and its callers, the module doc; no_backend's `ranWith`, `noBackend`, `opened`; two_nodes' `startedRelay`, `freedForPeer`, `compared`, `ranOnTwoNodes`, `listening`, `rest`, `listed`, `publicKey`, `configuration`, `ranOn`, `succeeded`, `configured`, `stopped`; the examples' `write` and `render`. By 0.13.0's notes: a fault standing in a mailbox and `callForever`'s causes, `Epx.Window.open`, `answerOpen`, `makeWindow` (re-run, the cause reaching `open` unchanged and written twice on standard error as the page says), two_nodes' `observed`, `writtenWhileHeld`, `faultedOnceFreed`, `holdUntilRead`, `handOverAndEnd`, `handOver`, `untilPainted`, `relaying`, no_backend's `opened`, the `Process.run` tests `shared` and `subPixmapOutlives`, the examples' `start` and `awaitWorkers`, `animate`, `live` and their `reader`s; `compare`, none; lambdas bound by `let`, gc.ern 1284 and 1286; `Io.show` of a foreign value, none shown; `Os` and the `Forever` forms, `listening`, `rest`, `ranOn`, `succeeded`, `ranWith`, no `Forever` form; `ern config` writing `created` on standard error, `configured` reads standard output; §4.2's child on parent, builds; `ern doc`'s `_index.md`, O1; `ern format`, `--check` passes.

# Findings

The release review of 0.9.0, 2026-12-31, at `f150ad1`, on Ernest 1.0.0 with epx at `1a7089a`. K read its whole area and C the diff from `9563339`, with each declaration that the notes of 0.17.1, 0.17.2 and 1.0.0 touch. S did not run, since the library takes no input from another party. Each line gives a verdict, and leaves when its work is done, dropped, planned or a known issue. The readers' whole lists stand below the lines.

## Decided by the user

- **K2**: an `Antialiased` line lies up to half a pixel beside its place, a defect of epx's. Design §8 and the pages say what is drawn, and the report is `epx_bugs.md` 57. The pin stays, and the fix goes to epx on the user's word.

## To fix, the tests, by an agent

- **C1**: no test holds that a triangle with no fill writes a corner twice.
- **C2**: no test holds that `create` takes a pixmap just below 2 GiB.

## To fix, the design and the pages, by the session

- **K1**: a window the program names no more may leave the screen at once, also before a wait.
- **K3**: `scale` takes a pixel at its place from the top left, and halves the source first only where both sides fall to half. Design §4 gains it.
- **K4, K5, K8, K12**: the window page's sentence on a first `show` that changes the size, where its examples run, `:load` in the shell, and "usually", which a run did not show.
- **C3**: `drawPolygon`'s page on the tables the host cannot allocate.
- **C5**: design §12 says what `open` faults with where the process that makes the window is killed.

## To fix, the code, by the session

- **C4, C6, C7**: two comments that fix the size at `open`, one broken in its middle, and a heading with nothing under it.
- **C8, C9, C11**: two arms with one body, one check written two ways, and the aliases among the module's types.

## To fix, the other documents, by the session

- **K7, K9, K11, K13**: the README, the page of `Epx` and `examples/README.md`.
- **K6, K10**: `CHANGES.md`. **K7**'s number goes with the release's commit.

## Ernest's, each searched on its tracker before it is filed

- **K16**: the help for an `if` with no `else` does not name `else Unit`.

## Dropped

- **C10**: `coordinateLimit` is named alike in each module that bounds a coordinate, decided at 0.5.0, and the comment above `atMost` says that it raises a value below 0 to 0.
- **C12**: Ernest's 13, whose verdict is agreed with. **C13**: the form Ernest's guide teaches. **C14** follows from a `foreign fn` having one type.
- **C15**: `Process.run` answers a `Reason`, the type every end of a process has. **C16**: `Test.faults` in a list says it. **C17**: the refusal names the form to write. **C18**: each example is a program whole.
- **K14**, **K15**: each line names both releases and what to do. **K17**: both stamps are right, decided at 0.7.0.

## K, the cold reader

Cold read of Epx at `f150ad1` with Ernest 1.0.0. Every README command block I ran worked, and almost every claim held. The two worst findings:
- A window vanishes at once if the program never names it again (K1).
- `Antialiased` lines are drawn off their true place (K2).

Page line numbers are those of `make doc`'s output, `build/doc/`. My programs are under `the reader's own directory` (p1 to p6).

### Defects

**K1. A window the program does not name again is gone at once, with no message.**
- Place: `build/doc/epx/window.md:50-54`, *A window's life*: "A window lives while a process of its node holds it ... A process that drops it and lives on lets it go at a collection of its own, which a process that waits does not run."
- What is wrong: with the binding `window` still in scope and the program waiting in `Io.readLine`, the window was not on the screen. The words "a process that waits does not run" one led me to expect the opposite.
- Program, `p5/drop.ern`: `let window = Window.open(100, 100, 320, 200); Window.show(window, pixmap); Io.println("shown"); let _ = Io.readLine(); ... Io.println("end")`.
- Seen: ten captures from 0.15 s on, in two runs, were all black. The same program ending in `Window.close(window)` (`p5/held.ern`) showed its window from the second capture on, both times.
- Fix: say "a `let` that is not named again does not hold the window: name it after the wait, as `close` does".

**K2. An `Antialiased` line is drawn up to half a pixel off, one end at half strength, and differs when its ends are swapped.**
- Place: `build/doc/epx/gc.md:118-120`: "a pixel the line passes through is blended by how near it passes".
- `p4/aa.ern`, white on black, `drawLine(p, c, 0, 0, 6, 6)`, which passes exactly through seven pixel centers:
  ```
  255   0   0 ...
    0 127 126   0 ...
    ...
    0   0   0   0   0   0 127 126     (x = 7 is lit, past the end at 6)
  ```
- From 0,1 to 16,2, row 0 is lit above both ends, `0 94 78 62 46 30 14`. The end pixel is 143, with 110 in the row above it.
- `p4/lines.ern`, value of the far end pixel: 131 for 0,0 to 200,3 (122 above it), 127 for 0,0 to 1000,999, 206 for 0,0 to 4000,1234. The start pixel is always 255.
- The offset I measured fits (1 - 2 × slope) / 2 pixel: right only near slope 1/2, worst for nearly flat and nearly diagonal lines.
- `Solid` lines were right in 500 random cases.
- Fix: mend it in epx, or have `Antialiased` and `drawLine` say what is drawn.

**K3. `scale` down does not mix "those it covers".**
- Place: `build/doc/epx.md:735-737`: "scaled down, from those it covers".
- `p6/scales.ern`, one row's red channel:
  - `[0, 90, 255, 0, 90, 255]`, 6 by 6 scaled to 2 by 6, gives `[0, 0]`. Each target pixel covers 0, 90 and 255, a mean of 115.
  - The same to 2 by 2 gives `[45, 150]`, not two equal values.
  - `[10, 20, ... 80]`, 8 by 8 to 5 by 5, gives `[10, 26, 42, 58, 74]`.
- Scaled up, it is anchored at the top left and not centered: `[0, 255, 0]` to 12 gives `[0, 64, 128, 191, 255, 191, 128, 64, 0, 0, 0, 0]`.
- Fix: say it samples, halving the source first where both sides fall to half or less, and that a picture scaled up shifts toward the top left.

**K4. A window resized before its first `show` stays white after it, and the page's and examples' windows show only once.**
- Place: `window.md:93-97`: "Where that `show` changes the size, the window may be white until the next one. So show a pixmap soon after `open`."
- What is wrong: showing soon is not the cure; a second `show` is. The page's first example shows once, and so do `mandelbrot.ern`, `sierpinski.ern` and `clock_face.ern` with `show`.
- `p5/resized.ern`: I resized the window to 500 by 400 with `xdotool` before the first `show`. It went back to 320 by 200 and stayed white; the second `show` brought the picture. I expect the same under a tiling window manager, but did not see it.
- Fix: say "call `show` twice", or have the first `show` draw again after the resize.

**K5. The window page's examples fault where a reader would try them.**
- Place: `window.md:107-109`: "the examples below are tried by hand on a machine with a screen".
- Pasted into `ern shell` after `:load`, the first shows `press Enter to close`, then `fault: the shell holds the terminal; run the program with ern run to give it the keyboard`. Three of the page's five examples wait on `Io.readLine`. Inside a `main` run by `ern run`, the first two worked.
- Fix: say they go in a program's `main`, run by `ern run`.

**K6. A CHANGES line points where nothing is said.**
- Place: `CHANGES.md:14`: "`make` takes an `ERN` that begins with `~`, and where no `ern` can be run it names the releases that build the library: README, *Building*."
- Both behaviors are true (I ran them), but README has no `~` and says nothing of the message.
- Fix: point at the Makefile's `lib`, or add the sentence to *Building*.

### Clarity

**K7. The README's package block will be refused if only the version is raised.** `README.md:75`, `"ernest": "0.17.0"`. With a trial 0.9.0 archive I got `ern build: package.conf: written for ern from 0.17.0, and epx 0.9.0 from 1.0.0; write "ernest": "1.0.0"`. Fix: raise that line with the release, and say that the program's `ernest` is at least the library's. Only `CHANGES.md` says so now.

**K8. The Epx page names `ern shell` but not `:load`.** `epx.md:15-18`. With both options given, `Epx.create` is `unknown name Epx.create` until `:load Epx`, and `use Epx.Gc` fails until `:load Epx.Gc`. Fix: one sentence.

**K9. *By the load path* has no `main.ern` that runs with its commands.** `README.md:56` offers `examples/sierpinski.ern` as "such a program whole". Run as that block writes it, with no file named, it answers `usage: sierpinski file.ppm [show]` and status 2. Fix: give a five-line `main.ern`, or add the file name to the command.

**K10. CHANGES 0.9.0 leaves out what a user of 0.8.0 asks first.** Its lines are true. Missing:
- That the functions and epx are unchanged. 0.8.0's section says this of 0.7.0, and the two versions' pages differ only in layout.
- That a program on the load path needs `make` run again in the checkout. Otherwise: `compiled by ern 0.17.1, and this is ern 1.0.0`.

**K11. What the library lacks is not said.** I looked for text drawing (chart labels) and for reading an image file, and found neither function nor sentence. Fix: a line in README's opening.

**K12. "Usually" does not match what I saw.** `window.md:226-229`: "the second of them usually faults ... Rarely neither faults". Eight processes showing one new pixmap, 3000 times, gave 3 faults; two processes, 300 times, gave none. Fix: "may fault".

**K13. Sentences I read twice.**
- `README.md:98`: "`ern 1.0.0` builds it too. An Ernest release with a higher major number may refuse it". 1.0.0 is itself a higher major number than the 0.17.0 just named. Say "higher than 1".
- `README.md:145`: "Without that option, a program under the checkout that is run from the checkout's top takes the `ebin/` that `make lib` lays out there". It does not say why (the checkout is a package). `examples/README.md` does, for the archive.
- `README.md:41`: "...`build/doc/` and `build/man/man3/`, which `man -M build/man Ernest.Epx.Gc` and the like read". "Which" seems to take in both directories. A small command block would do.
- `epx.md:42-44`: "through an adapted address, whose function captured the pixmap and runs on the pixmap's node". "Adapted address" is not explained, and the report's section is named only sentences later.
- `examples/README.md`, the `boids.ern` row: "how far that protects a frame, and each frame's due time on the clock, so that a late frame waits for nothing and delays none after it". Too much for a table cell.

### Ernest's

**K14.** `ern build: no module Epx, which Main names: .../epx.erc: compiled by ern 0.17.1, and this is ern 1.0.0; ern build compiles Epx again`. The module is there, so "no module" misleads, and the advice does not say where to run it. Fix: "Epx is built by another ern", and name the directory.

**K15.** `written for ern from 0.17.0, and epx 0.9.0 from 1.0.0`. I read "from 0.17.0" as an origin. Fix: "0.17.0 or later".

**K16.** An `if` without `else` in a statement gets `help: every if is an expression; give the other branch a value`. It could say `else Unit`.

**K17.** A host warning has two times in two zones on one line: `2026-12-31T18:27:37.536Z =WARNING REPORT==== 31-Dec-2026::19:27:37.536606 ===`.

### What I ran and found true

- **Building:**
  - `make`, `make examples`, `doc`, `test`, `format`, `clean`, `install`, `uninstall`, and `probe` on the headless display all worked.
  - So did `-j8`, a relative `ERN` and one with `~`.
  - `make release` in a throwaway clone refused `-dev` and uncommitted files, then wrote an archive.
  - Under a copy of `ern 0.17.2`, the targets that build the library stopped with a line naming both releases.
- **Three ways to use it:**
  - Load path, installed (from the checkout, the unpacked archive and the `.tar.gz`) and package (the published 0.8.0) all worked, with every refusal README quotes.
  - A wrong digest, a missing archive, a renamed archive directory, a missing NIF and a missing `ebin` answered as written.
  - `git clone --recursive` from GitHub works; its `main` is still at `d65853b`.
- **Examples:**
  - All six ran. Every picture but the clock's, which shows the time, equals its asset exactly, `whitted16.png` among them.
  - Every `show` and `live` command worked under Xvfb and openbox.
- **Own programs:**
  - 47 calls at and past the named bounds gave the pages' causes.
  - All 17 `Operation`s matched on one pixel pair, and the blends, fades and shadows on 3000 random ones.
  - 1500 random cases each of `copyArea`, of `scroll`, and of ellipses and rounded rectangles together matched models of my own.
  - Clip, sub-pixmap, line width, polygon and triangle claims, `toPpm`, and the refusal to send a pixmap to a peer held.
- **Windows:** no server, `none`, `X11`, the empty value, `xcb` with no server (it crashes, as said), a 16-bit display and a display that ends all behaved as the page says.

**Not done:** the `sudo` lines, another machine, a Wayland build, the framebuffer, a tiling window manager, a minimized or covered window, faults from failed allocation, and a second node by hand (only `make test`'s).

**Seen by accident:** part of the older sections of `CHANGES.md`, and `make test`'s output naming its cases. I opened nothing in `docs/`, `src/`, `test/`, `tools/`, `probe/`, `erl/` or `CLAUDE.md` (which the session handed me).

The clone's tracked files are unchanged, and the processes I started are stopped.

## C, the code reader

Review of `9563339..f150ad1`, C's area. Lines are at `f150ad1`. I found no wrong pixel and no wrong fault. The list is three gaps between design, docs and tests, three small comment or silent-design points, some clarity items, and Ernest's.

### Defects

**C1. A new design sentence has no test: a triangle's corner is written twice.**
- Place: `docs/design.md:225` ("the pixel at a corner is written twice, by each of the two edges that meet there"), repeated in the doc at `src/epx.ern:1475-1477`.
- The code keeps the sentence. With `Blend`, no fill and alpha 128 white on black, my program printed: `triangle corners 191 191 191, edge 127` and `polygon corners 127 127 127, edge 127`.
- No test sees it. In a copy I made `drawTriangle` call `drawPolygon`, which writes each corner once: `149 cases, 0 failed`.
- `polygonWrites` (`src/epx/gc.ern:1323`) covers polygons only. The unfilled triangle in `filledCovered` (`gc.ern:1412`) is drawn with the default `Solid` line.
- Fix: add a blended, unfilled triangle to `polygonWrites`, its corner against `pointBlended(context, 2)` and an edge pixel against `pointBlended(context, 1)`.

**C2. Nothing tests that `create` accepts a pixmap just below 2 GiB.**
- Place: `src/epx.ern:2646` (`refused`) and 2677 (`create's height at a width of 42`). Design §4, line 97: "A pixmap's bytes are below 2,147,483,648".
- The test only shows the refusal at the limit. With `byteLimit` halved to 1073741824 in a copy: `149 cases, 0 failed`.
- `Epx.create(42, 16777215, Epx.Rgb)`, 128 bytes short of the limit, works: it printed `42 by 16777215`, 0.3 s for the whole run.
- The gap is older than the base, but `refused` was rewritten in this range.
- Fix: one more case, `sized(create(42, 16777215, Rgb))` answers `42 by 16777215`.

**C3. `drawPolygon`'s doc leaves out a silent failure the design now states.**
- Place: `src/epx.ern:1526-1563`. Design §10, line 240: "A filled polygon whose rows' tables the host cannot allocate draws nothing."
- epx's C does this (`erl/epx/c_src/epx_poly.c`, `if ((xs == NULL) || (sp == NULL)) { ... return; }`). The doc block says nothing of it, while `scale`'s doc does state its out-of-memory case.
- Checked by reading only; I did not provoke the allocation failure.
- Fix: one sentence in the doc block.

**C4. Two comments in `makeWindow` say the size is fixed at `open`. The design says it is not until the first `show`.**
- Place: `src/epx/window.ern:201-202` ("The window made on the screen, epx's application started first, its size fixed") and 215-216 ("The size hints ... which the window manager reads as a window it may not resize (design §11)").
- Design line 253: "epx sends the window manager these with the first `show` or `showArea` ... until then the window may be resized."
- `xprop` on Xvfb with openbox, after `open`: `WM_NORMAL_HINTS: not found.` After the first `show`: minimum and maximum size `200 by 150`.
- Fix: "its size hints set, which epx sends with the first `show`", in both places.

**C5. `open` has a fault no section states.**
- Place: `src/epx/window.ern:197`, `| Left(reason) -> fault(Io.show(reason))`.
- Per report E.21, `Process.run` answers only `Fault(cause)` or `Killed`, so this clause means that the library's process was killed, and `open` then faults with the cause `Killed`.
- Design §11 speaks only of "a fault of that process's", and §12 ends "Nothing else faults."
- Read, not provoked.
- Fix: a sentence in §12 and in the doc. Or, if it is held not to come, a cause that says why, as the style's rule on a case that cannot come asks.

**C6. A comment is broken mid-line.**
- Place: `examples/raytracer.ern:222-226`: "`None` for no file, a word after" / "the count other than `show`, or a count that is not a whole number above" / "0."
- Fix: rewrap.

### Clarity

**C7. Empty section banner.** `src/epx/window.ern:152-154`, `// Types`, with nothing under it since `OpenerMsg` went. Fix: delete it.

**C8. Two arms with one body, twice.** `test/two_nodes.ern:217-220` and 239-240 match `Right(Os.Stderr(bytes))` and `Right(Os.Stdout(bytes))` with the same body. An or-pattern says it once: `Right(Os.Stderr(bytes)) or Right(Os.Stdout(bytes)) -> ...`. It compiled in a copy; `ern format` lays it out. The lines are older than the base.

**C9. The same check is written two ways.** `src/epx.ern:1669-1675` now has `within` and `atMost`, the latter ending `else Int.max(0, value)`. `gc.ern:602-608` and `window.ern:433-447` still spell `if ... else if value < 0 then 0 else value`. Fix: `if value > coordinateLimit then fault(...) else Int.max(0, value)` in both `extent`s.

**C10. Two names.**
- `atMost` (`epx.ern:1674`) also raises a value below 0 to 0, which the name does not say. `fromZero` or `clampedBelow` would.
- `coordinateLimit` in `gc.ern:598` limits widths only; that module has no coordinate check. `widthLimit` says it.

**C11. Aliases stand away from the module's types** (style: "An alias stands among the module's types").
- New in this range: `Call` (`epx.ern:1762`) and `AreaWrite` (`epx.ern:1789`), both used by tests alone.
- Older: `Channels` (`epx.ern:1678`, `gc.ern:584`), `Seeded` (`boids.ern:307`, `whitted.ern:389`).
- Fix: move them, or decide that a test's alias stands with the tests.

**`foreign fn`s whose work Ernest could do:** none found.

**The 1.0.0 style rules otherwise:**
- No `<>` chain that should be an interpolation, no wrong quote, no line over 100 columns.
- All four split texts are split where the rule says.
- The remaining `let errorText` and `let stderr` before a string are allowed: inlined, each line would pass 100 columns.

### Ernest's

**C12. No function private to a library (report §4.2).** So the library keeps copies:
- `coordinateLimit` and `extent` in 3 modules, `coordinate` in 2.
- `Channels`, `channels` and `isByte` in 2.
- The new test helper `unrefused` in 2 (`epx.ern:1766`, `gc.ern:1527`), with `white` and `black`.

C9 and C10 come from these copies drifting apart.

**C13. A checked `foreign fn` needs a second declaration.** 24 of the 43 `foreign fn`s (23 of 25 in `epx.ern`, 1 of 7 in `gc.ern`) are `rawX` beside an exported `x`, most repeating the signature whole. `drawTriangle` writes its eight parameters twice and passes them once.

**C14. One host function is bound once per type.** In `src/`: `gc_set/3` three times, `gc_get/2` three, `pixmap_info_/2` three, `window_adjust/2` twice. `pixmap_create/3` is also bound twice, but at one type, which is C12 again.

**C15. `Process.run`'s type is wider than its answer.** It answers `Left` of `Reason`, whose seven constructors include five that cannot come here, so every caller needs a catch-all. That is where C5's line comes from.

**C16. `Test` has no form for "each of these calls faults with this cause".** Hence `unrefused` in two modules, which turns `Test.Failed(text)` back into named strings.

**C17. An `or` cannot stand inside a pattern.** `Right(Os.Stderr(bytes) or Os.Stdout(bytes))` is refused with `[nested-or] an "or" stands between a clause's whole patterns`. The help is clear and gives the right form.

**C18. The examples repeat their ending.** `write` (write the file, or say why not and exit 1) stands in 4 of 6 and inline in the other 2. `closeOnEnter` stands in 5.

I met no message I did not understand and no defect of the toolchain.

### The release notes' silent changes (0.17.1, 0.17.2, 1.0.0)

| Change | In the area |
|---|---|
| Characters and strings; `Io.show` of a `Char` | Not met: no character literal. `Char` stands only in `rawBackendName`'s type |
| Names from the file alone; a module only a `use` names | Not met: every `use` is whole from the root and used |
| Order of top-level bindings (§8.5) | Not met: none prints, faults or calls epx |
| `//` lines after `// => v` | Not met: none |
| `Os.read` answering `Exited` | Met by `listening` and `rest` in `two_nodes.ern`, both still right |
| `Process`'s functions | `run` and `runEach` used as the report has them |
| `Fs.Kind` | `removedTree` matches `Directory` and `_`; `Device` falls under `_`, right for a removal |
| `Io.Error`, `Io.Invalid` | No constructor matched, only `Io.errorText` |
| Tcp, TLS, `Markdown`, `Json.errorText`, the rest | Not used |

### What I read, sampled and ran

**Read whole:**
- `src/`, `test/`, `examples/`, `probe/`, `package.conf`, the `.gitignore` and `.github/` changes, and the Makefile's own variables and `probe`.
- The design and its diff, the style guide, and the three release sections.
- The report's sections the area rests on, §0 and E.0 among them. I checked the comments' report citations against the installed report by section, not each word for word.
- I did not read `docs/log/`, only commit titles.

**Ran, one at a time:**
- `make` and `make test`: both status 0. epx was built without Wayland, since the machine has no `pkg-config`.
- `make probe` on Xvfb `:92`: passes. With `open` changed to make the window in the caller, the probe fails as it should.
- A windowed program for `open`, `show`, `showArea` within a clip, and `close`: the pixels I sampled and the unmapping were right.
- `open`'s two faults: each is written twice on standard error, as documented.

**Breakages:** 69 in the code, across the area functions, bounds, channel checks, scroll signs, drawing arguments, context keys and window checks. The tests caught 60, each by a test that names the fault. The nine not caught:
- C1's and C2's.
- `toPpm` always copying to `Rgb`, which costs memory and changes no output.
- Six in `window.ern` that only a shown window reveals: `open`'s width and height swapped, `showArea`'s target `x` and `y` swapped, `left` passed for `top` in its row cut, the attach test inverted, `close` showing, and the size hints dropped. Design §11 says these are tried by hand, so I do not count them as defects.

**Not reached:** the examples in a window (they were only built and run to their files), Wayland, `xcb`, the framebuffer, and any out-of-memory case.

The clone is clean, nothing outside `c/` was written, and my Xvfb and openbox are stopped. Another openbox, pid 2184134, was running that I did not start; I left it.

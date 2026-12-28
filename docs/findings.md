# Findings

The full review of 2026-12-28, at `9563339`, on Ernest 0.17.1 with epx at `1a7089a`. K, C, D and W read it, each its whole area, W on a headless display. S did not run, since nothing reads outside input. Each line gives a verdict, and leaves when its work is done, dropped, planned or a known issue. The readers' whole lists stand below the lines.

## Decisions for the user

- **W1, W2, W3**: what the library promises of a window that epx does not keep, and the pull requests to epx. A window minimized and brought back is white until the next `show`; one not yet shown can be resized; one closed while minimized can come back.
- **C5, C6**: `open` makes its window in `Process.run`, and `rawCreate` and `rawAttach` are declared `receiving Foreign.Term`. It changes design §11 and §12, and sharpens *The window made in a process of its own*.

## To fix, code and tests, by an agent

- **C1, C2, C3, C4**: tests that hold where each area function reads and writes, each argument's check, both ends of each bound, and x apart from y.
- **C8, C9, C10, C11, C12, C13, C17**: a stale comment, two pairs of helpers that are one each, names the glossary refuses, a helper written twice, and getters that take the key as the setters do.
- **C15**: the probe's 32 lines that word a failure.
- **C16, K8**: the examples' and `test/`'s smaller things, and the run line that an unpacked archive refuses.

## To fix, the design and the pages, by the session

- **C7, C18**: `scale` to half or less both ways ends the node where its copy cannot be allocated. Said in the design and on its page, and a report in `epx_bugs.md`.
- **K6**: a triangle with no fill writes the pixel at each corner twice.
- **D5**: a filled polygon whose tables cannot be allocated draws nothing.
- **D5, W4**: the end of the display server ends the program with status 1.
- **D6, D16**: the backend's rule is Linux's, and Wayland's backend needs `wayland-scanner` too.
- **W5, W6, W7, W8**: a window manager may place every window itself, epx writes the X server's errors, a backend is chosen once for the node, and `show`'s example is as white as no picture.
- **W9**: a window shows nothing on a display that is not 24 bits deep.
- **K23 to K31, K34 to K36, K43, K45**: sentences of the three pages read twice, what `==` and `Io.show` say of a pixmap, and that a window takes the keyboard.

## To fix, the other documents, by the session

- **D2**: `THIRD_PARTY_LICENSES` lacks libschrift's notice, which the NIF needs, and the source of `epx_lzw` is looked up. **D12**: its sentence on `priv/`.
- **D3, W9, W10, W11**: reports in `epx_bugs.md`. **D4**: the plan's sentence on what is left. **D17**: a heading.
- **D7, D18, K3, K7, K14 to K20, K22, K44, D21**: the README.
- **D8, K21**: the design owns when the probe runs, and the README's row points there. **D9**: two examples end without Enter.
- **D10**: epx's own Makefile sets `CC`, so the strip alone keeps the checkout's path out of the NIF.
- **D13, K41, K42**: `CHANGES.md`. **D14**: the plan's review is dated and its table takes 0.5.0 to 0.7.0.
- **D19, D20, D22, K37 to K40**: the defect's form, `assets/README.md` and `examples/README.md`.
- **K5, K13**: sentences that go with the release's commit, as the plan says.

## Ernest's, each searched on its tracker before it is filed

- **C19 to C24, K48 to K54, D23.** K2 is ernest-language/ernest#156 already.

## The template's

- **D10**: the Makefile's head says that the C under `erl/` names no path, which is not so where an application's own Makefile sets `CC`.
- **K11**: with no `ern` on `PATH`, make says `ern: No such file or directory` and not what to install.

## Dropped

- **C14**, points as numbered pairs: *The release review of 0.7.0* dropped one form of point.
- **D11**: `known_issues.md` holds the Makefile's lines with the Makefile, the template's rule.
- **D15**, but for what D6, D8 and D16 mend: each place serves a reader who has not the others.
- **K2**: the README stands in the archive, and cannot hold the archive's digest.
- **K4**: `VERSION` takes `-dev` after the first release on 0.17, the template's rule.
- **K9**: `getPixel` answers opaque black outside, as epx does, decided in *The first cut built*, and its page says so.
- **K10**, a getter for the clip, text, a picture read in and a window's size: no more of the library is planned.
- **K12**: the note names the directories this library has.
- **K32, K33, K46, K47**: names decided, a hint the page gives in *In place and shared*, and a message of the host's.
- **K55**: no finding.

## Done

- **D1, K1**: the note on archives that root unpacked names the group beside the owner.

## K, the cold reader

K's list: cold read of Epx at 9563339 with ern 0.17.1. No window was opened by me; nothing was published.

Root paths: clone = ernest-epx, my programs = work (called WORK below).

#### HOLE

**K1. The 0.8.0 note on root-unpacked archives names the user but not the group.**
- Place: CHANGES.md line 10.
- Quote: "its files can belong to another user of the machine: the user with the name the archive holds, or else with its number, 1000 … `ls -l` in the directory shows the owner."
- What is wrong: the published 0.7.0 archive's files are also group-writable, with a different group number. A root `tar -xzf` would then leave them writable by every member of the group of the archive's name, or else group 1001. The note's check ("the owner") and its remedy miss that.
- Shown by: `tar -tzvf WORK/download/epx-0.7.0.tar.gz --numeric-owner | head -2` gives `drwxrwxr-x 1000/1001 … epx-0.7.0/` and `-rw-rw-r-- 1000/1001 … epx-0.7.0/README.md`. I did not unpack as root.
- The fix in this commit holds: the archive `make release` wrote lists `drwxr-xr-x 0/0` and `-rw-r--r-- 0/0`. `ern unpack` and `ern install` of the published archive under umask 022 wrote 644/755 files owned by me.
- Fix: say "the user or the group", give group 1001 (name of the archive's name) for 0.7.0, and have `ls -l` read for both.

#### 1. Defects

**K2. The README's package entry cannot be copied: it holds a placeholder for the digest.**
- Place: README.md lines 64-78.
- Quote: `"sha256": "<the 64 hexadecimal digits of epx-0.7.0.tar.gz.sha256>"`.
- What is wrong: Ernest's guide §9.6 says "The package's README gives the entry, with its `url` and its `sha256`, for a reader to copy." I had to download the `.sha256` from the same place as the archive, which pins nothing independently.
- Shown by: the published file holds `74f4744ec6560475198890f3af13e0fe01bb9ea5bb1a706ee1b80391a3297b90`, and `sha256sum` of the archive agrees.
- Fix: print the 64 digits in the README's entry.

**K3. The README gives no commands for the package way; I took the layout from Ernest's guide.**
- Place: README.md line 56.
- Quote: "The program puts the archive under its `lib/`, where `ern unpack` unpacks it. `ern build` builds it, and a run loads it with no option."
- What is wrong: the load-path way has a two-line block; this way has none. `src/main.ern`, `ern build src` and `ern run build/main.erc` are guesses from guide §9.6.
- Fix: add four lines: download to `lib/epx-0.7.0.tar.gz`, `ern unpack`, `ern build src`, `ern run build/main.erc`.

**K4. In this checkout `make release` and `make install` name other code 0.7.0.**
- Place: README.md line 110; VERSION holds `0.7.0`.
- Shown by: `make release` wrote `build/epx-0.7.0.tar.gz` with digest `6d14f77e0601875b921d2b13031a9071821ee1d8b741c49fa973bd2d1846d4dd`; the published `epx-0.7.0.tar.gz` is `74f4744e…`. `make install` then `ern install` says `ern install: epx 0.7.0 is installed`.
- The README admits it ("writes an archive under that release's name with other code"), so this is a known state, not a broken claim.
- Fix: none beyond the release; until then `VERSION` could read `0.8.0-dev`.

**K5. Sentences that turn false the moment 0.8.0 is cut.**
- README.md line 110: "This holds from the release 0.8.0 on. Until then, `VERSION` still names the last release, 0.7.0, and `make release` writes an archive under that release's name with other code."
- README.md line 41: "The last release is 0.7.0."
- README.md lines 62-78: the URL, "built with `ern 0.16.0`", and `"ernest": "0.16.0"`.
- CHANGES.md line 19: "After this release, `VERSION` … ends in `-dev`".
- Fix: drop "This holds … other code" at the release and move the 0.7.0 names to 0.8.0.

**K6. `drawTriangle` with no fill writes each corner twice; `drawPolygon` of the same points writes it once; the triangle's entry is silent.**
- Place: build/doc/epx.md, *Epx.drawTriangle* (line 1260) against *Epx.drawPolygon* (line 1300).
- Quote (polygon): "An edge is one pixel wide where the width is 0 or 1, as a triangle's edges are. Where the width is at most 1, the pixel at a point is written once."
- Shown by: WORK/tri/tri.ern, edges by `Blend` in a color of alpha 128 on a transparent `Argb` pixmap (once is alpha 64, twice 96):
  ```
  drawTriangle:
      3, 2: alpha 96
      27, 9: alpha 96
      11, 22: alpha 96
  drawPolygon of the same three points:
  ```
- Fix: say in `drawTriangle` that a corner is written twice with no fill, or write it once.

**K7. *Building* names neither Erlang's compiler and headers nor `make`.**
- Place: README.md lines 82 and 114 ("a C compiler and the X11 and xcb headers … `gcc`, `libx11-dev` and `libxcb1-dev`").
- Seen: the build ran `/usr/local/bin/erlc …` and `gcc … -I"/usr/local/lib/erlang/usr/include"`. I did not try a machine without them.
- Fix: name Erlang/OTP with its development headers (Debian `erlang-dev`) and `make`.

**K8. An example's own run line fails in an unpacked archive.**
- Place: examples/sierpinski.ern lines 34-42 ("Run it from the repository's root … `--libs-dir erl`").
- Shown by: in WORK/archive/epx-0.7.0, `ern run --load-path build --libs-dir erl examples/build/sierpinski.erc build/examples/sierpinski.ppm` gives `ern run: erl: no such file or directory, which --libs-dir names`, exit 1. examples/README.md does say to leave it out there.
- Fix: one clause in each first comment: "in an unpacked archive, without `--libs-dir erl`".

**K9. `getPixel` answers a color where there is no pixel.**
- Place: build/doc/epx.md, *Epx.getPixel* (line 551): "or opaque black … where the point is outside the clip or outside the pixmap".
- What is wrong: an opaque black pixel and no pixel read the same; Ernest's style guide, shape rule 4, gives a partial operation `Option`. `getPixels` does not read the clip, so the two disagree.
- It bit me: WORK/sem/semantics.ern read a sub-pixmap's fill back through the parent's `getPixel` under a parent clip and printed `....` for pixels that were white.
- Fix: a design question for the user: `Option(Color)`, or keep it and say why beside the rule.

**K10. Wanted and not in the library.**
- A getter for the clip: every key of a context has one, and the clip has only `setClip`, so a function cannot set a clip and put the old one back.
- Text: my chart has no axis labels.
- `fromPpm`, or any way to read a picture in: `toPpm` stands alone.
- The size the window manager gave a window: window.md line 76 says it "may … give it another size", and no function reads it.
- Fix: a line in the README's opening that says what of epx is left out, and a clip getter.

**K11. Every target runs epx's own make again.**
- Seen: each of `make doc`, `make examples` and `make install` printed about fifteen lines of epx's make (`cp ../obj/linux-x86_64/epx.a ../priv/epx.a`, `pkg-config: not found` four times) before its own work.
- Without `ern` on `PATH`: `make: ern: No such file or directory` / `make: *** [Makefile:178: lib] Error 127`, which does not say to install Ernest.
- Fix: a check for `ern` with a line that names README's *Building*.

**K12. The refusal's list of directories differs from the note's.**
- CHANGES.md line 18: "a file under `src/`, `examples/` or `assets/`".
- The message (in a copy of the clone with `examples/a;b.ern` tracked): `a file under src/, examples/, deploy/ or assets/ is named with ASCII letters, digits and . _ - + @ = , alone; rename these:`.
- Fix: make the two agree.

#### 2. Clarity

Sentences I read twice, with what I first took them to mean.

**K13.** README.md line 110, "In a checkout between releases, `VERSION` names the release the checkout works toward, with `-dev` after it … `make release` refuses there". I took it that this checkout's `VERSION` is `0.8.0-dev` and `make release` refuses. It is `0.7.0` and it wrote an archive; only the last two sentences say so.

**K14.** README.md line 54, "The two lines above are then refused". I took them to be `ern build main.ern` and `ern run main.erc`, named in the sentence before. They are the block at lines 48-49. Both refusals are as quoted.

**K15.** README.md lines 62 and 82, "built with `ern 0.16.0` … a later `ern` may refuse it" beside "It needs … `ern 0.17.0`". I took it that the published archive needs 0.16.0 and my 0.17.1 might refuse it. It unpacked, built and ran under 0.17.1 with the same picture. Fix: say which `ern` the 0.7.0 archive runs under.

**K16.** README.md line 56, "The program puts the archive under its `lib/`". I took it as something the program does when it runs; the person copies it.

**K17.** README.md line 58, "each call that reaches the C faults, the first once the host has warned."

**K18.** README.md line 37, "The ray tracers take their counts between the file and the word". "The word" is `show`, named two sentences back.

**K19.** README.md line 45, "When it is run, epx's `ebin` stands there too". `Epx` and `epx` differ by case alone through the page; I read "the library's build" and "epx's `ebin`" as one thing.

**K20.** README.md line 114, "A program under the checkout, run from the checkout's top without that option, takes instead the `ebin/` that `make lib` lays out at the top." True as tested: `epx's on_load function failed`.

**K21.** README.md lines 96-98, the `make probe` row. It is a maintainer's check in a user's table.

**K22.** README.md line 122, "One runs on two nodes, and one where epx opens no backend that shows a window."

**K23.** build/doc/epx.md line 3, "*Since epx 0.1.0.*", and the same on each entry. I took it as the Erlang library's version, since the sentence under it says "over epx, the pixel library for Erlang". That epx is `1.4.6-31-g1a7089a` (`erl/epx/ebin/epx.app`).

**K24.** build/doc/epx.md lines 40-46, "An adapted address sent to another node keeps nothing alive that its function captured … a message from the other node runs the function on the freed pixmap." Read three times; it needs guide §5.5. "It stays on the node that made it" does not say what a program that sends a pixmap to a peer meets.

**K25.** build/doc/epx.md lines 296-298, `Xor`: "Its alpha is the two alphas summed less twice their product divided by 256, rounded down." I rounded the quotient and got 2 for two opaque pixels. WORK/sem/semantics.ern prints `Epx.Xor: #(Epx.Color(alpha = 1, red = 0, green = 0, blue = 0), …`. The whole is rounded.

**K26.** build/doc/epx.md lines 78-80, "A pixmap's bytes are its row's bytes times its height. A row's bytes are the pixmap's width times its format's bytes a pixel, rounded up to a multiple of 16".

**K27.** build/doc/epx.md lines 118-120, "the edges of a triangle or a polygon of width 0 or 1 drawn with no fill". I took "width" as the polygon's; it is the line's.

**K28.** build/doc/epx.md lines 704-706, "A row that begins left of the source's clip is cut to it, and the source's pixel 0 still lands where the whole row puts it, at the target's 2".

**K29.** build/doc/epx.md lines 883-887, `fadeArea`: "Here `a` is the source's alpha times `fade / 256`, rounded down, but at a fade of 255 it is the source's alpha itself."

**K30.** build/doc/epx.md lines 1305-1310, "With no fill, one point is a line of no length, that pixel where the line's width is at most 1".

**K31.** build/doc/epx/gc.md lines 21-23, "the line's style and width, which `drawLine` draws with, `drawPoint` the style alone, and `drawTriangle` and `drawPolygon` their edges where they have no fill".

**K32.** build/doc/epx/gc.md, *The keys*: the line has a style and a width, and its color is `foreground`. I looked for `setLineColor` beside `setFillColor` and `setBorderColor`.

**K33.** The module's name `Epx.Gc`. Beside "lets it go at a collection of its own" on `Epx`'s page I read `Gc` as garbage collection.

**K34.** build/doc/epx/window.md lines 10-12, "Under `use Epx.Window`, `Window` names that type where a type is written, `window : Window`, and this module before a function, `Window.show`."

**K35.** build/doc/epx/window.md lines 57-61, "Two processes that show one pixmap for its first time at once may fault the one that comes second, or have one of them leave the window as it was."

**K36.** build/doc/epx/window.md lines 158-161, "Either of these two faults is written twice on standard error: first by the library's own process that makes the window, and then by the caller, whose line names that process as its callee."

**K37.** examples/README.md line 30, "An entry in italics is a heading in a page's opening part, before its functions: the bold words that open a paragraph." I looked for `##` headings.

**K38.** examples/README.md line 41, the boids row's cell of about a hundred words, ending "a late frame waiting 0 in a `receive` with `after` and moving no frame after it".

**K39.** examples/README.md line 49, "The top keeps its name, `epx-<version>` or `epx`". I took "the top" for a file. True as tested: a copy named `library` fails `make examples` with `epx's on_load function failed`.

**K40.** assets/README.md line 3: one sentence of about 110 words.

**K41.** CHANGES.md lines 14-18: five of seven entries end "the Makefile's `release`", "the Makefile's head", "the Makefile's `listed`". `listed` is in no table of the README; I could not tell whether it is a target.

**K42.** CHANGES.md line 10, "root runs the changed files at the next `make` there".

Not found on any page:

**K43.** What `Io.show` and `==` give for a pixmap. Seen in WORK/edges/edges.ern: `show a pixmap: #({epx_pixmap,94914262263464,#Ref<0.1762634791.400687105.92688>}, {epx_gc,94914262280280,#Ref<…>})` and `pixmap equality: #(true, false, false)`, the last a copy against its original. The number looks like an address in the node. Fix: a sentence in *In place and shared*: `==` is identity; compare pixels with `getPixels`.

**K44.** That `ern install epx-0.7.0.tar.gz` installs the published archive directly. It did, and the program then ran with no option. README.md line 54 gives only `make install` in an unpacked archive.

**K45.** That the window takes the keyboard. Only examples/README.md line 14 says so; `Epx.Window`'s page does not.

**K46.** A hint for the context's state. My chart made 30 setter calls on one context and 4 only to put a key back (`setFillStyle(context, Some(Gc.Solid))` after `None`). The page could say to `copy` a context for one draw.

**K47.** A message I did not understand, when the top directory is not `epx` or `epx-…`:
```
The on_load function for module epx returned:
{function_clause,[{filename,join,
                            [{error,bad_name},"epx_nif"],
```
README.md line 114 explains it; the message does not name the directory. It is epx's and the host's.

#### 3. Ernest's, not the library's

**K48.** `ern doc` writes "*Since epx 0.2.0.*" from the package's name. The package must be named for its namespace, so it shares the Erlang application's name (K23). The same clash reads oddly in `ern run`'s refusal: "…/erl/epx, under --libs-dir, and the named package …/lib/epx both hold the application epx".

**K49.** `ern doc` puts a type's constructors under its "### Examples" heading (build/doc/epx.md lines 200-212 and 271-309), so `Operation`'s seventeen rules read as part of the example.

**K50.** `ern doc --man` does not wrap a signature: at `MANWIDTH=100`, `Epx.blendArea(…) : Unit` is one line of about 165 columns (line 680 of `man -M build/man Ernest.Epx`).

**K51.** `Io.show` of a foreign value is the host's term, a number that looks like an address among it (K43). `Test.equal` of two pixmaps says `expected {epx_pixmap,94352573432760,#Ref<…>}, got {epx_pixmap,94352573432640,#Ref<…>}, differing at character 24`.

**K52.** `ern unpack` 0.17.1 left out the `build/` of the published archive (compiled by 0.16.0) without a word: `tar -tzf` lists `epx-0.7.0/build/epx.erc`, and `lib/epx` after `ern unpack` has no `build`. Guide §9.6 does not say it does.

**K53.** Nothing tells a reader whether an archive of one `ern` serves another short of trying. Guide §9.6 and the README both say "may refuse".

**K54.** Forms I repeated in 1224 lines of my own (eleven programs):
- `let #(seed, x) = f(seed)`: 65 sites (50 in WORK/fuzz/fuzz.ern, 9 and 6 in WORK/vec).
- A value bound only so that a hole can hold it, `let text = Io.show(x)` before `"\{text}"`: 14 sites.
- `Option.withDefault(…)`: 17 sites, most on `String.toInt` and `Bytes.get`.
- A loop over indexes as `List.forEach` / `map` / `foldLeft` over `List.range(…)`: 14 sites, 7 with `- 1` for the inclusive end.
- `let _ = …`: 6 sites. `else Unit`: 1 site.
- A function of nine lines that writes bytes to a file or says why and exits, `Fs.write` with a `match`, `Io.errorText` and `Os.exit(1)`: in both of my drawing programs, and four of the six examples have their own `fn write`.

**K55.** No refusal of the compiler's met: all eleven programs built first time from the guide and `:browse`, and `List.zip`, `List.unique` and `String.padStart` were guessed right.

#### What I tried

- **Build**: `make`, `make doc`, `make examples`, `make format`, `make clean`, `ERN=…`, and `make release` (which runs `make test`: 61 and 2 cases passed). Its `NoBackend` case calls `open` where no backend shows a window; I started nothing else that could open one.
- **Examples**: five of the six pictures are byte-identical to `assets/` (the clock differs by the time). Eight workers give the same picture as one for both ray tracers. Usage and unwritable-file statuses are 2 and 1 as the comments say.
- **Three ways to use it**, each with my chart (WORK/loadpath/dashboard.ern, picture checked by eye at WORK/pics/dashboard2x.png) and the same bytes out:
  - load path, with the refusals and faults the README quotes;
  - `make install` from the checkout and from an unpacked archive, with `man` pages and uninstall;
  - `package.conf` with the published archive (digest matched), with the archive `make release` wrote (no URL), and with the checkout linked under `lib/epx`.
- **Pages**: all 54 examples with `// =>` on the three pages agree (WORK/docex).
- **Bounds and errors**: every stated fault at the limit plus one, and none at the limit (WORK/edges, 70 cases).
- **Semantics**: formats, clips, all 17 operations by hand arithmetic, lines, shapes, scrolls, sub-pixmaps under every function, single writes under `Blend` (WORK/sem, WORK/sub). All as the pages say but K6.
- **Robustness**: 302,000 random in-bounds calls with no fault, crash or hang (WORK/fuzz); call costs as *A call's cost* says (27 ms for the corner-to-corner line); one pixel against a row of sixteen identical for every blend (WORK/vec).
- **Tracked-file refusals**: a tracked symbolic link and a file named with `;`, in a copy of the clone.

#### What I did not get to

- Any window, `make probe`, the framebuffer.
- A machine without glibc 2.33, or one where the NIF does not load.
- An `ern` older than 0.17.0, for the line that names both releases.
- `sudo` installs and a root `tar` (K1 rests on the archive's listing).
- Two nodes and a freed pixmap.
- Two processes racing `setClip`, which the page says may crash the node: not run.
- A model check of the rectangle functions beyond the pages' examples.
- Ernest's report: I read the guide's §0-3, parts of §4, §6.3-6.4, §7.1-7.2, §9 and the style guide.

## C, the code reader

C, the code reader. Clone `ernest-epx` at 9563339, `ern 0.17.1`. No HOLE found. I found no wrong pixel and no wrong answer in the library. The defects are tests that pass with their subject broken, one false declaration, and one crash the design does not mention.

"Broke and ran" means I changed a copy, rebuilt it, and ran `ern test build --libs-dir erl` with `EPX_BACKEND=none`. "Survived" means 146 cases, 0 failed.

#### 1. Defects

**C1. No test checks where `blendArea`, `fadeArea`, `shadowArea` or `operationArea` read and write.**
- Place: `src/epx.ern:2291-2303`, "in an area function a source pixel lands where its place in the rectangle puts it", named "an area function's pixels land in their places". It calls `copyArea` alone, at y = 0. Every other test and doc example of the four passes 0, 0, 0, 0.
- Broke and ran, for each of the four: `sourceX`/`sourceY` swapped, `targetX`/`targetY` swapped, `sourceX`/`targetX` swapped, `sourceY`/`targetY` swapped, and each coordinate replaced by 0. All 32 survived.
- For `copyArea`, `sourceY`/`targetY` swapped, `sourceY` as 0 and `targetY` as 0 survived.
- Fix: one test over all five functions, a single pixel from 1, 2 to 4, 3, compared with the same write into a 1 by 1 sub-pixmap at 4, 3. I wrote it in a copy: it passes on the code as it is and catches all 20 swaps (four for each of the five functions).

**C2. Most of the bounds' checks can be removed unnoticed.** Design §5 and §10 promise a fault for every coordinate, width, height, radius and channel.
- Place: `src/epx.ern:2477-2510` and `src/epx/gc.ern:1400-1442` (`refused`), which test samples. Their comments do not say which functions are left out.
- Broke and ran: each `coordinate(..)`, `extent(..)`, `radius(..)`, `scrollAmount(..)` and `channels(..)` call in `epx.ern` replaced, one at a time, by one that does not fault (`drawPolygon`'s two apart; both are caught). 67 of 92 survived.
- Nothing guards any argument of `getPixel`, `copyArea`, `scale`, `blendArea`, `fadeArea`, `shadowArea` or `operationArea`. The same holds for `putPixels`' coordinates and extents, `setClip`'s x, y and height, `drawLine`'s first three coordinates and five of `drawTriangle`'s six.
- `getPixels` is guarded in its width alone, through `toPpm`'s test.
- `isByte(color.green)` and `isByte(color.blue)` can each be dropped in both modules (`epx.ern:1674`, `gc.ern:602`).
- Below 0: 16 of 32 extents may pass a negative number to epx and survive. Examples are `create`'s height, `subPixmap`'s width, and both extents of `drawRectangle`, `drawEllipse` and `drawRoundedRectangle`.
- Fix: a table of closures, one per argument, each run at 16777217, and at -1 for an extent.

**C3. Three checks are tested on one side only.** Broke and ran, all survived:
- `src/epx.ern`, `putPixels`: `Bytes.size(bytes) != …` as `<`. Too many bytes are then accepted, which the code's own comment gives as a reason for the check. The test gives 5 bytes for 6 and never 7.
- `blendArea`: `isByte(alpha)` as `alpha <= 255`. `fadeArea`: `isByte(fade)` as `fade >= 0`, so a fade of 256 is silently epx's 255.
- `scrollAmount` (`:1652`), both ends, and `radius` (`:1661`) with `>=` for `>`. The comments at `:2480` and `gc.ern:1403` say the bound "is taken" and is not covered, so this one is admitted.
- Fix: add 7 bytes for 6, alpha -1, fade 256, and `scroll` and `drawRoundedRectangle` at 16777216.

**C4. x and y may be swapped in three drawing functions.**
- Broke and ran: `coordinate(x)` and `coordinate(y)` exchanged in `drawRectangle`, `drawEllipse` and `drawRoundedRectangle`. Each survived, since every test in `gc.ern` draws at 1, 1 or on the diagonal (2, 2 at `:1002`, 0, 0 at `:1385`).
- Fix: draw at 1, 2 in `rectangles`, `ellipseDrawn` and `roundedRectangles`.

**C5. `Epx.Window` declares that epx delivers nothing, and epx does.**
- Place: `src/epx/window.ern:219-223`, `rawCreate` and `rawAttach`, with no `receiving`. Report §4.7: a foreign function without `receiving` promises not to deliver into the caller's mailbox.
- Design §11 says epx sends `{epx_event, Window, close}` to the maker. `probe/window.ern` declares the same two functions `receiving Foreign.Term`, citing §4.7. One host function is thus declared in two ways, and the library's is the false one.
- No harm follows today, since the opener ends.
- Fix: declare both `receiving Foreign.Term` and make the window in `Process.run` (C6).

**C6. `open` hand-builds what `Process.run` does.**
- Place: `src/epx/window.ern:137-139` (`OpenerMsg`), `:176-189` (`spawn`, `Address.callForever`, `answerOpen`).
- Tried in a copy: `match Process.run(fn() = makeWindow(..)) { Right(window) -> window | Left(Fault(cause)) -> fault(cause) | Left(reason) -> fault(Io.show(reason)) }`, with C5's declarations. It builds, the 146 cases and both tests of `test/` pass, and the diff is 8 lines in, 16 out.
- It also makes "it has ended by the time `open` answers" (`:66`) true by construction. Today the opener answers first and ends after. I looked for one still alive after its answer with a stand-in in plain Ernest and saw 0 in 20000, so this is no observed fault.
- What changes: the second fault on standard error no longer names the callee, so design §11 and §12's sentences on `callForever` and the callee change too. Not tried on a real window.

**C7. The design and the doc are silent on `scale` where memory runs out.**
- Place: design §5, "Memory the host cannot allocate faults as a foreign function that raises does", then a list without `scale`; and `scale`'s doc, `src/epx.ern:762-774`.
- `scale` to half or less both ways copies the whole source first, in the target's format, and crashes the node where that fails (C18).
- Fix: a sentence in design §4 or §5 and in the doc, and a line in `docs/epx_bugs.md`.

#### 2. Clarity

**C8. A stale comment.** `src/epx/gc.ern:522`, "A key set: epx's `gc_set` answers `ok`." Nothing below it handles `ok`; the boundary takes `ok` as `Unit` (report §8.4). Fix: delete it, or say what the three setters share. Design §1's "The differences closed are these: epx's `ok` is `Unit`" credits the library with the language's work.

**C9. Pairs of identical helpers.** `src/epx.ern:1634` `coordinate` and `:1652` `scrollAmount` differ in the cause alone, as do `:1642` `extent` and `:1661` `radius`. Fix: `within(value, cause)` and `atMost(value, cause)`, called by the four.

**C10. `known` does not say what the value is.** `src/epx.ern:1821, 1837, 1891, 1897, 2008, 2549`: `fn(known : Format)`, a test's format. `create`, `putPixels` and `rowBytes` already name such a parameter `format`. Fix: `format`.

**C11. `rawPixelFormat`** (`src/epx.ern:487`) uses a name the glossary refuses ("Not `pixelFormat`"). Fix: `rawFormat`.

**C12. "outline" for a polygon's edges.** `src/epx/gc.ern:1162, 1200, 1204` (`polygonOutlines`), `1230, 1235`. The glossary's word is edges, and it refuses `outline` for a border. Fix: `polygonEdges`, "edges".

**C13. The same local function twice.** `blended(count)`, a point blended `count` times, at `src/epx/gc.ern:1240` and `:1334`. Fix: one top-level helper taking the context.

**C14. Names that end in a number.** The style guide: "No variable's name ends in a number." `x1, y1, x2, y2, x3, y3` stand in `drawLine` and `drawTriangle` (`src/epx.ern:1257, 1487`), their raws, two tests and `examples/clock_face.ern:196, 208`. `drawPolygon` takes a point as `#(Int, Int)`, so the module writes a point in two ways. Fix: a decision for the user: tuples in all three, or a sentence allowing the numbers.

**C15. The probe holds 32 lines that only word a failure.**
- Place: `probe/window.ern`, `described`, `eventOf`, `eventIn`, `windowName`, `rawIsTuple`, `rawElements`.
- Of its five `foreign fn`s, `rawCreate`, `rawAttach` and `rawSync` are needed; the last two are not. The comment "Each has epx deliver into the mailbox" stands over all five and is false of those two.
- Tried: `Io.show(message)` beside `Io.show(opened)` and `Io.show(made)` in the fault's text. It builds, 104 lines to 72. Not run, since it opens windows. `Io.show` writes the tuple with each window's reference, so A and B are told apart.

**C16. Smaller things in the examples and `test/`.**
- `examples/raytracer.ern:248-256` and `examples/whitted.ern:323-331`: the match on `outcome` is right. With a worker made to fault, and to divide by zero, both programs print the reason, exit 1 and write no file. It would read better as `match List.tryForEach(ended, fn(outcome) = outcome) { … }`, the form of the `Fs.write` match under it. I tried this in a copy and the raytracer's picture was the same.
- `test/two_nodes.ern`, `removedTree`: `let _ <- List.tryMap(entries, …)` builds a list and drops it. `List.tryForEach` passes.
- `raytracer.ern`'s `commandLine` answers `Option(#(String, Int, Bool))` where `whitted.ern` has a `Command` record. Fix: a record.
- Comments wrapped out of measure: `src/epx/gc.ern:1288-1292`, `examples/whitted.ern:22-28` and `:216-219`.
- `examples/clock_face.ern:196, 208`: unrelated `let`s packed into one tuple pattern. Fix: one `let` for each point.
- `examples/clock_face.ern:200`, "as long as given and as wide at the center": fix, "`length` long, and `width` wide at the center".

**C17. Eight getters write `Foreign.atom("key")`; the setters pass the key as text.** `src/epx/gc.ern:240, 277, 318, 355, 398, 437, 475, 516` against `setStyle(context, "fill_style", …)`. Fix: `getStyle`, `getColor` and `getWidth` taking the text, as the setters do.

#### 3. epx's

**C18. `scale` crashes the node where its temporary copy cannot be allocated.**
- Place: `erl/epx/c_src/epx_pixmap.c:2725-2726`, `tmp = epx_pixmap_create(w_src, h_src, dst->pixel_format); epx_pixmap_copy_to(src, tmp);`, with no check for NULL. Not in `docs/epx_bugs.md`.
- Shown by `work/try/src/shrink.ern` under `ulimit -v 7000000`, a 40000 by 12000 `Rgb` source scaled to 100 by 100:
  - `Epx.copy` of it: `Left(Fault("foreign function epx:pixmap_copy/1 raised error:badarg"))`
  - `Epx.scale` of it: `Segmentation fault`, status 139
- By my reading the library's bounds leave a failed allocation as the only way there, so I do not call it a hole.
- Fix: raise badarg where `tmp` is NULL, as `pixmap_copy` does.

#### 4. Ernest's

**C19. Nothing is private to a library's modules.** `extent` and `coordinateLimit` are written three times, `coordinate` twice, and `Channels`, `channels` and `isByte` twice, across `epx.ern`, `gc.ern` and `window.ern`. Two comments apologize for it. Ask: visibility within a library.

**C20. A checked foreign function is written twice.** 23 functions of `src/epx.ern` have a `raw…` twin that restates every parameter; `rawAlphaArea` and its caller restate nine. Ask: a shorter way to put a check before a foreign function.

**C21. One host function at several types needs a declaration for each.** `gc_set/3` three times, `gc_get/2` three, `window_adjust/2` two, `pixmap_info_/2` three.

**C22. A hole in a string holds a name or a field only.** Hence `let errorText = Io.errorText(error);` before the string, 11 sites, and `reasonText`, 2, while 6 other sites write `"…" <> Io.errorText(error)`: two ways, both in `test/two_nodes.ern`.

**C23. Functions the library lacks.**
- `Foreign` has no conversion for a tuple, though `{Tag, Pid, Value}` is the host's usual message; the probe declares `erlang:is_tuple/1` and `tuple_to_list/1` for it.
- `Fs.makeTempDir` has no counterpart that removes a directory with its contents; `test/two_nodes.ern` writes `removedTree`.

**C24. A false `foreign fn` without `receiving` is caught by nothing I saw.** The build, the tests and the run took C5's declaration silently.

#### What I did

- **Read whole:** the area you named, `docs/design.md`, `docs/known_issues.md`, `docs/epx_bugs.md`, the style guide, and the report's §0, §4.2, §4.5-4.7, §7, §8.1-8.6 and Appendix E.0, with the library sections I needed. In epx's C: the pixmap, context and drawing functions the library calls, and the line, ellipse and polygon code. I found no line of the two known-issue files untrue.
- **Ran clean:** `make`; the modules' 146 cases; `test/`, 2 cases; `ern format --check`; the six examples to files, whose pictures look right; odd arguments to each.
- **Raytracer:** the same picture with 1, 3, 1000 and 20000 workers.
- **Random calls:** 200,000 calls of the pixmap and drawing functions at and around the bounds, with clips and sub-pixmaps, and no crash.
- **Broken copies:** about 290 in all, among them each operation's atom swapped with the next and three swaps of the formats' atoms, all caught.
- **Survivors I do not count as findings:**
  - `drawLine` with its ends exchanged, which its test says it does not cover.
  - The order of a style's atoms, and `toPpm`'s skipped copy, which changed nothing the tests can see.
  - The drawing half of `showArea` and `show`: `withinReach`, `attach` and the order of the raw arguments. Design §11 leaves these to a trial by hand.
- **Not done:** no window opened, `make probe` not run, no race or sanitizer run, and epx's X11 backend not read.
- Tracked files of the clone are unchanged (`git status --short` is empty), and nothing I started still runs. My copies are under `work`; the scripts that break the code are in its `mut/`.

## D, the documents reader

#### D, the documents reader: ernest-epx at 9563339, epx at 1a7089a, ern 0.17.1

One HOLE stands first. D2 to D15 are defects, D16 to D22 matters of clarity, D23 is Ernest's. Paths are relative to the clone.

#### HOLE

**D1. The note on unpacked archives names the owner and not the group. In 0.3.0 to 0.7.0 the group can change the files too.**
- Place: `CHANGES.md:10` (0.8.0, unreleased): "its files can belong to another user of the machine: the user with the name the archive holds, or else with its number, 1000 [...] `ls -l` in the directory shows the owner. Where that is a user you would not let act as root, remove the directory".
- What is wrong: `tar --numeric-owner -tvzf` on the published 0.3.0, 0.4.0, 0.5.0, 0.6.0 and 0.7.0 shows every member `1000/1001`, with a name for each. Modes are `drwxrwxr-x` and `-rw-rw-r--`, so all are group-writable. Root's `tar` keeps owner, group and mode. Where uid 1000 is the trusted administrator, a reader who follows the note finds the owner harmless and keeps the directory. Members of the local group of the archive's name, or else of gid 1001, can still change it. Gid 1001 is often the second account's own group. In 0.1.0, `1001/1001`, the owner covers it.
- Shown: I unpacked the published 0.7.0 as root of a user namespace, not as the machine's real root. As uid 1001, gid 1001 I then ran `echo "# changed by the group" >> epx-0.7.0/Makefile`, and it succeeded. `ls -ln` gives `-rw-rw-r-- 1 1000 1001 [...] Makefile` and `-rwxrwxr-x 1 1000 1001 [...] priv/epx_nif.so`.
- The archive this commit makes is not affected: every member is `0/0`, `rwxr-xr-x` or `rw-r--r--`.
- Fix: name the group beside the owner in the note, and have the reader judge both columns of `ls -l`.

#### 1. Defects

**D2. The license of libschrift is missing from every published archive.**
- Place: `THIRD_PARTY_LICENSES:3`: "The code this library stands on that is not its own, each with its license". It holds epx's alone. `README.md:128` and `docs/README.md` (the `THIRD_PARTY_LICENSES` line) say the same.
- What is wrong: epx compiles `c_src/schrift.c` into the NIF (`schrift.o`, `c_src/Makefile:330`). Its header reads "This file is part of libschrift. © 2019-2022 Thomas Oltmann and contributors [...] provided that the above copyright notice and this permission notice appear in all copies".
- Shown: `objdump -T` lists 13 `sft_` symbols in 0.1.0's NIF and 14 in each of 0.3.0 to 0.7.0's. "Oltmann" is in no license file of any of them. `make install` copies the same file.
- Two smaller cases:
  - `ebin/epx_lzw.beam` comes from a file whose header says "lzw derived from wings e3d__tiff", author Dan Gudmundsson. I did not look up its license.
  - A NIF built where Wayland is found also compiles code generated from `xdg-shell.xml`, which has its own MIT notice. The published NIFs link no Wayland.
- Fix: add a libschrift section with its notice, and check the other two.

**D3. The crash under `xcb` is a known defect of epx's that no list owns.**
- Place: `docs/design.md:271`: "Under `xcb`, where no X server answers, `open` may crash the node, a crash of epx's own". `Epx.Window`'s page says "a defect of epx's". `docs/epx_bugs.md:3` claims "The defects the library met in epx that its pinned commit has not fixed", and neither it nor `known_issues.md` holds this one.
- Shown: `EPX_BACKEND=xcb DISPLAY=:99 ern run ... --main printOpen test/build/no_backend.erc` gives `Segmentation fault`, exit 139, with nothing else on standard error. With `EPX_BACKEND=x11` the same line faults as the design says.
- Cause: `c_src/epx_backend_xcb.c` `xcb_init` tests `xcb_connect(...) == NULL`, which xcb never returns, and then uses the failed connection's setup.
- Fix: a numbered entry in `epx_bugs.md`, and its verdict in the plan.

**D4. The plan says epx has one defect left. It has at least four.**
- Place: `docs/plan.md:13`: "42, the one defect epx has not fixed".
- Shown: `epx_bugs.md` lists 42, 43, 40 and 33. All four are still in the C at the pin, and epx's issues 6, 11, 8 and 12 are open. D3 is a fifth. `plan.md:25` itself says 40, 43 and 33 "go as none".
- Fix: "42, the one defect whose fix this library still means to send".

**D5. "Nothing else faults" does not cover two silent outcomes.**
- `docs/design.md:240`, on contexts and drawing: a filled polygon whose row tables cannot be allocated draws nothing and faults nothing (`c_src/epx_poly.c:373-374`, two `malloc`s). Read in the C, not provoked.
- `docs/design.md:289`, on windows: nothing says what happens when the X server goes away while a window is open. No file of `c_src` sets an Xlib I/O error handler (`grep IOError` finds nothing), and Xlib's default ends the whole process. Read, not tried.
- Fix: a sentence in §10 and one in §11.

**D6. The backend rule is stated for every system and holds on Linux only.**
- Place: `docs/design.md:269`: "Where `EPX_BACKEND` is not set, the backend is X11 where `DISPLAY` is set". `Epx.Window`'s *The backend* says the same.
- Shown: `erl/epx/src/epx_backend.erl`, `assumed_backend/0`, chooses `macos` on macOS whatever `DISPLAY` holds, `win32` on Windows, and `x11` on any other Unix. README:58 invites a build "where the C builds".
- Also `docs/design.md:244`: the backend "draws on the display `DISPLAY` names" is not so for `wayland` or `fb`.
- Fix: "On Linux, where `EPX_BACKEND` is not set, ...", and drop `DISPLAY` from line 244.

**D7. The README leaves `make format` out of what needs git.**
- Place: `README.md:82`: "In a checkout, `make test`, `make install` and `make release` need git too".
- Shown: with a `git` that fails first on `PATH`, `make format` ends 2 with "make format in a checkout asks git which files it tracks, and git did not answer". `all`, `doc` and `examples` succeed.
- Fix: add `make format`.

**D8. When `make probe` runs is said four times, and the README disagrees.**
- `README.md:96`: "once erl/epx is moved to another commit". `docs/design.md:275`: "It runs before a release and at each move of epx's pin". `docs/release.md:15` has it at each release, `docs/plan.md:24` at each pin move.
- Fix: the design owns it. The README's row says what it checks and points there.

**D9. Release step 3 asks for an Enter that two examples do not take.**
- Place: `docs/release.md:9`: "each example of `Epx.Window`'s page [...] and its window closed with Enter".
- Shown: `open`'s example is `Epx.Window.open(100, 100, 400, 300)` and `close`'s is `Window.close(Window.open(100, 100, 400, 300))`. Neither reads a line.
- Fix: except those two.

**D10. `known_issues.md` says epx's C is built with the path map. It never is.**
- Place: `docs/known_issues.md:10` (a `CC` on the command line "reaches each Erlang application's make without the map") and `:16` ("The option that keeps the path out of what the C compiler writes").
- Shown: the Makefile passes the map in `CC` in the environment (line 185), and epx's `c_src/Makefile:26` sets `CC = gcc`, which wins. `-ffile-prefix-map` occurs 0 times in my `make test` and `make release` logs. The built NIF's `DW_AT_comp_dir` is the checkout's full path. Only `release`'s strip removes it, and the published 0.7.0 NIF names no path.
- The Makefile's head, "the C it builds naming no path of the checkout", is false here too. That text is the template's.
- Fix: one line saying that for epx the strip alone keeps the path out.

**D11. `known_issues.md:9` cannot happen here.** "A port program or any other executable under `priv/` is carried with its debug information." `ERL_PRIV` names `epx_nif.so` alone, and the archive's `priv/` holds that one file. Lines 7 to 16 are facts of the template's Makefile rather than of this library. Fix: drop line 9, and give the rest to the template.

**D12. `THIRD_PARTY_LICENSES:3` misdescribes the archive's `priv/`.** "its `priv/` epx's compiled C, its NIF among it": the 0.7.0 archive and the one I built hold `priv/epx_nif.so` and nothing else, as README:56 says. Fix: "its `priv/` epx's NIF".

**D13. A dead link.** `CHANGES.md:62` (0.6.0) links `https://ernest-lang.org/projects/ernest-epx/`, which answers 404. `/packages/ernest-epx/` answers 200. Fix: link the new address there, or have the site redirect (D23).

**D14. The plan's state lags.**
- `docs/plan.md:9`: "the full review is done" names no date. The one the plan's table names is of November, and another is now running. Fix: date it.
- *Finished milestones* ends at 0.4.0 (Milestone 13). Releases 0.1.0 to 0.4.0 each have a row; 0.5.0, 0.6.0 and 0.7.0 have none. Fix: add them, or say why rows stop.

**D15. Facts and lists that stand in more than one place.**
- The rule on the checkout's directory name and epx's `priv/`: `design.md:145`, `README.md:114`, `known_issues.md:21`, `examples/README.md:49`. Owner: design §5.
- The backends and how one is chosen: `design.md:269` and `Epx.Window`'s page, both whole. D6 and D16 must be mended in both.
- The six examples: three times within `examples/README.md` (lines 5-10, the table at 34-41, the pictures at 55-79).
- How a hole is reported: `SECURITY.md`, `README.md:124`, `config.yml`. The archive carries no `SECURITY.md`, so the README's line has a reason.
- Where the pages are written: `README.md:7`, `:41` and `:94`.

#### 2. Matters of clarity

**D16.** `design.md:269`, `README.md:116` and the window page: Wayland is built "where `pkg-config` finds Wayland's headers". `c_src/Makefile:98-100` also requires `wayland-scanner` on `PATH`. Fix: name it.

**D17.** `epx_bugs.md:9`, the heading *Warts*, stands over a list whose first entry crashes the VM. Fix: *The defects*.

**D18.** `README.md:90-92`, `make test`: "a build of a program that depends on this one". It also runs that program, which `CHANGES.md` 0.7.0 says is what catches a missing module or NIF. Fix: "a build and a run".

**D19.** `.github/ISSUE_TEMPLATE/defect.yml` says "The program" throughout, for a library. It asks for the OTP release and names no command that prints it, and `ern --version` prints only `ern 0.17.1`. Fix: "The library", and give the command.

**D20.** `assets/README.md:5`: "The archive and the installation leave it out", of `social.png`. `make install` entered no picture at all, only `build`, `src`, `ebin`, `priv`, `package.conf`, `VERSION` and the two license files. Fix: "The archive leaves it out; an installation holds no picture". The same line says the site "lists projects"; the page is now called *Packages*.

**D21.** `README.md`, *Using it* and *Building*: the paragraphs at 56, 58 and 114 each carry several cases (the published archive, one's own archive, another machine, a checkout). I could follow each only by trying it. Fix: one short part per case.

**D22.** `examples/README.md:26` and `examples/whitted.ern`: "about five minutes" and "37 minutes of processor time" on "a laptop of four cores", with no date or `ern` release. With `8 16` I measured 50.6 s and 6 min 13 s of processor time, on a Ryzen AI 9 HX 370 with 24 threads. That does not prove the figures stale. Fix: date them, or measure again.

#### 3. Ernest's, not this library's

**D23.** ernest-lang.org dropped `/projects/<package>/` for `/packages/<package>/` with no redirect, so links in published release notes are dead (D13). Fix: a redirect.

I met no other refusal or message I could not follow. The sections of the report that I opened to check a citation (§3.8, §3.10, §3.11, §6.5, §6.6, §7.4, §11.9, §12) say what the documents cite them for.

#### Account

**Read whole:** every document in the brief, the two issue forms, the three library-owned parts of `CLAUDE.md`, `full_review.md` and `release.md`, the log's index, the Makefile's variables and `probe`, `probe/`, `test/`, all of `mandelbrot`, `sierpinski`, `raytracer` and `clock_face`, `src/epx.ern`, `src/epx/window.ern`, and the window's module page.

**Read in part:** `boids.ern` and `whitted.ern` (the opening comments and roughly the first 300 lines), `gc.ern` without the second half of its tests, the opening parts of the pages of `Epx` and `Epx.Gc`, and epx's C and Erlang where a statement rests on it.

**Checked by running:**
- `make`, `lib`, `test` (exit 0; 146, 61 and 2 cases, none failed), `doc`, `examples`, `format`, `release`, `install`, `uninstall`, `clean`, and their refusals: no git, no `tools/`, a `-dev` version, a floor above this `ern`, `PREFIX`, `DESTDIR`, a tracked link, a bad file name, an empty submodule.
- README's *Using it*: from outside the repository, from the published and the new archive as packages, installed, and with a NIF that cannot load. The quoted messages matched.
- Checkouts at paths with a space and with a quote, and one named `epx-second`.
- The archive's contents, owners and checksum; the NIF's libraries and glibc 2.33.
- The pictures: five equal the examples' output pixel for pixel, and so does `whitted16.png`. The clock shows another time of day, as it should.
- The links I fetched, the release dates, epx's issues and pull requests, and that private vulnerability reporting is enabled.

**Not checked:**
- Anything on a screen, `make probe`, `show`, `live`, the framebuffer and Wayland. What the documents say of windows I checked against the C only.
- An `ern` older than 0.17.1, macOS and Windows.
- `sudo make install` as the real root.
- Every cited section of the report beyond those named above; for the rest I checked only that some of the headings exist.

I opened no window and published nothing. The clone's tracked files are unchanged, my installation has the library taken out again, and what I made is under `work`.

## W, the window reader

#### W, the window reader: findings at 9563339

**Where I looked.** The machine: Debian 13, Linux 6.12, Ryzen AI 9 HX 370 with 24 threads, `ern` 0.17.1, load 5 to 13 from the other readers. I looked by pictures of a headless display, never a real screen: Xvfb (X.Org 21.1.16) on :97, 1600x1200x24, with Openbox 3.6.1 and no compositor. My second Xvfb, :96, I started several times: without backing store, without a window manager, short of memory, and at depths 16 and 30. "Differ N" is ImageMagick's count of unequal pixels between the window and the PPM.

**How the causes were confirmed.** I confirmed the causes of W1 to W3 on a private copy of epx under `work/patched`, changed by one line for each. The clone's tracked files are unchanged.

No HOLE found.

#### 1. Defects

The page and the design make each of these promises. The cause of all three is in epx.

**W1. A window minimized and brought back, or left for another desktop, is white, and its picture does not return.**
- Place: `src/epx/window.ern:59-62` and `docs/design.md:263`, "a window covered and uncovered keeps its picture". Cause: `erl/epx/c_src/epx_backend_x11.c:1162`.
- What is wrong: on an Expose event epx copies its off-screen copy to the window with `XCopyArea`, and never flushes the request. It waits in Xlib's buffer until the next `show` or other flushing request.
- Shown by `mandelbrot.erc … show` on :97:
  - Minimized and restored: differ 60000 of 60000, 3 times of 3. Moving the pointer over it, covering it and moving it did not help.
  - Switched to another desktop and back (on :96): differ 60000.
  - Covered and uncovered on :97, which has backing store: differ 0.
  - Covered and uncovered on :96 with `-bs`, no backing store: the uncovered part stays white, differ 18700, unchanged 2.5 s later.
  - A 1600x1200 pixmap shown once on the 1600x1200 screen: a white strip of 9170 pixels at the bottom and right, gone after a second `show`.
- A program that keeps showing repairs itself at its next `show`. One that shows once and waits for Enter does not.
- Fix: `XFlush(b->display)` after that `XCopyArea`. With it, cover and minimize gave differ 0 on both displays. I did not rerun the desktop switch or the 1600x1200 case with it.

**W2. A window can be resized and maximized until its first `show`, and the picture first shown in a maximized one is lost.**
- Place: `window.ern:73-74`, "A window keeps the size it was given: the window manager offers no resize"; `design.md:253`. Cause: `epx_backend_x11.c:1708`, with the flush commented out at 1760.
- What is wrong: `XSetWMNormalHints` is not flushed either, so the size hints reach the window manager only with the first `show`.
- Shown by `open` of 400x300 and no `show`:
  - `xprop` says `WM_NORMAL_HINTS: not found`, still so a second later.
  - The maximize button made it 1600x1181. A drag of the corner made it 580x450.
  - A `show` after the maximize brought it back to 400x300, white: differ 119700 of 120000, 7 times of 7, until a second `show` (this is W1).
  - After a first `show`, both the button and the drag are refused, as promised.
- Any program that opens its window before a long computation meets it.
- Fix: `XFlush` after `XSetWMNormalHints`. With it the hints are there at once and maximize is refused.

**W3. A window closed while minimized is not closed: the window manager still lists it and brings it back.**
- Place: `design.md:265`, "a closed window is not brought back"; `window.ern:241`, "Nothing brings it back … a second `close` does nothing". Cause: `epx_backend_x11.c:1767`.
- What is wrong: `XUnmapWindow` on a window that is already unmapped does nothing, and the window manager is not told.
- Shown by show, minimize, `close`: still in `_NET_CLIENT_LIST`, state Iconic. Activated, it came back on the screen, white. The second `close` then took it off, so that one does something.
- It ends with the program, so only a program that goes on after `close` meets it.
- Fix: `XWithdrawWindow(b->display, w->window, b->screen)` in place of `XUnmapWindow`. With it the window left the list and did not come back.

#### 2. Matters of clarity

**W4. Neither the page nor §11 and §12 says that the program ends when the display server does.**
- Place: `design.md:271-289`; the page's *A window's life*.
- Shown by ending :96 under a program: the whole program ends at once with status 1 and no Ernest fault. Standard error has one line from Xlib, `X connection to :96 broken (explicit kill or server shutdown).`
- Boids' last frame was not written. A program that had closed and dropped its only window ended the same way.
- Fix: say that once a node has opened a window, the end of the display server ends the program with status 1 and no fault.

**W5. The place given to `open` had no effect under Openbox.**
- Place: `window.ern:72-73`, "may put the window elsewhere".
- Shown by `open` at 100,150, at −20,−20 and at both ends of the bounds: every window that fits the screen was centered. epx sets no position hint. With no window manager each place was kept exactly.
- Fix: say that a window manager commonly places the window itself, whatever `x` and `y` are.

**W6. epx's "X11 error" lines on standard error are not named.**
- Place: `window.ern:80-82` and `design.md:273`, "a window whose copy the display cannot allocate shows nothing".
- Shown by a 32767x32767 window on a display held to 1.5 GB: it shows nothing, as said, and nine lines such as `X11 error: BadAlloc (insufficient resources for operation)` are written. The program goes on, and its next window works.
- Fix: add that epx writes the X server's errors on standard error.

**W7. A backend that failed once stays failed for the node.**
- Place: `window.ern:31-33`; `design.md:271`.
- Shown by `open` with no server on :96 (faults), the server started, and `open` again: the same fault.
- Fix: say that epx chooses and opens its backend once, at the node's first `open`.

**W8. The example of `show` cannot be seen to work.**
- Place: `window.ern:288`, a pixmap filled with `Epx.rgb(255, 255, 255)`.
- Shown by its picture, which is the same as that of `open`'s example, where nothing was shown: both are plain white. The page says its examples are tried by hand.
- Fix: fill it with another color.

I found nothing to mend in `examples/README.md`, the examples' opening comments or `probe/window.ern`.

#### 3. What is epx's

The causes of W1, W2 and W3, at the lines given.

**W9. Nothing is shown on a display of depth 16 or 30.**
- Place: `epx_backend_x11.c:542`, `ximg->depth = 24`.
- Shown by a colored pixmap on `Xvfb :96 -screen 0 800x600x16`, and x30: the window stays white, with `X11 error: BadMatch (invalid parameter attributes)`.
- Fix: the display's depth and masks in the image. Until then, a sentence on the page that the display is 24 bits deep.

**W10. `epx_backend_x11.c:1099` writes `w->rarea.xy.y = e->area.x`, where `xy.x` is meant.** I read this and did not run it. The library does not read the field. Fix: `xy.x`.

**W11. The `xcb` backend writes `xcb window = 0x400000` on standard error at each `open`** (`epx_backend_xcb.c:1227`). Its window did not show the picture, which the page leaves unstated. Fix: remove the print.

#### 4. What is Ernest's

Nothing.

#### What to try, and how it came out

1. **Page examples:** all run, each window as its program says, closed on Enter (W8).
2. ***Seeing them*:** all seven lines run.
   - Mandelbrot, sierpinski, raytracer, clock `show` and whitted `8 4`: differ 0 from their PPM.
   - The clock's `live` and the boids: matched frame by frame (item 7).
   - I wrote the files to my own directory, except one sierpinski run exactly as printed.
3. **Close button three times:** nothing happens; the window and program stay.
4. **Covered and uncovered:** kept with backing store, lost without (W1).
5. **Minimized and brought back:** the picture is lost (W1).
6. **Resize and maximize:** refused after the first `show`, not before (W2). Fullscreen is accepted, but the size stays 300x200.
7. **Half-done frames:** none.
   - Boids: 17,063 grabs in 8 s, 241 distinct frames, each equal to one I computed, none skipped, 21 to 38 ms apart.
   - Clock `live`: 13 of 13 faces whole, each within 6 ms of its second.
   - Whitted `8 16 show`: 39 s here, differ 0. 242 frames from its first 30 s and 292 at 4 samples, no half-drawn row.
8. **Gasket:** whole at its first draw, after 0.6 ms of white; gone 4 ms after Enter.
9. **Title bar and properties:** "Unnamed Window", no class, only `WM_DELETE_WINDOW` and the size hints. It takes the keyboard; keys and clicks do nothing.
10. **`make probe`:** passes on :97. With no server, or on `none`, it fails with the fault the page names.
11. **Backend rule:** unset and `x11` work. `none`, empty, `X11` and `bogus` fault as stated. `xcb` with no server crashes with status 139 and nothing written, as stated.
12. **`DISPLAY` that names no server, or empty:** epx's warning, then the fault twice, as stated (W7).
13. **Bounds of `open` and `showArea`:** every one kept, with the stated causes.
14. **`close` twice, `show` after `close`, a new `open`:** as stated, except when minimized (W3).
15. **Window dropped:** gone within 3 s. Of 200 dropped in a loop, 3 stayed up while the process waited, as the page allows.
16. **Shown by another process, closed by a third:** works. Eight first opens at once: no fault.
17. **First show from two processes at once:** 514 of 5000 rounds faulted, always one of the two, with the stated cause.
18. **Clip, sub-pixmap, edges, all six formats, alpha:** differ 0 throughout.
19. **Pixmap written after `show`:** a later color and half-written frames are seen, as stated.
20. **Cost:** 400 shows of 1500x1100 and a `close` answered in 4 ms; the window left the screen after 5.9 s.
21. **Display server ended:** the program ends with status 1 (W4). Nothing is left.
22. **Left behind:** no process and no window after any program, including one that faulted and one killed. My displays are stopped.

Not run: a window or pixmap already freed by the host, a window sent to another node, and a clip half set by another process.

#### For the person, on a real screen

Run these in `ernest-epx`, with that review's `ernest/bin` on `PATH`. `P` is `work/p/ebin`.

1. **W1, the one that matters most.** `ern run --load-path build --libs-dir erl examples/build/mandelbrot.erc /tmp/m.ppm show`. Minimize it and bring it back, then switch workspace and back. Is the picture there, or white?
2. **W2.** `ern run --load-path build --libs-dir erl $P/page3.erc`. A white window; double-click its title. Does it maximize?
3. **W3.** `ern run --load-path build --libs-dir erl $P/drive.erc`. Type `open a 0 0 300 200`, minimize the window, then type `close a`. Is it still in the dock or overview? `quit` ends it.

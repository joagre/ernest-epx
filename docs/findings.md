# Findings

The full review of 2026-11-23, at `aeeb37d`, on `ern 0.11.0+93a13b13`, as [`full_review.md`](full_review.md) runs it: `make test` passed from a fresh clone, 143 tests, and four readers read side by side, K, C, D and W. S did not run: the library takes no input from a party other than whoever runs it. A line stands here until it is done, dropped or planned, and its *Sort* says which it will be, with the fix's shape. The six questions for the user were decided 2026-11-23, each on the session's recommendation. What a reader found of Ernest's is marked *Ernest's* and goes to `language_feedback.md`; a finding against a file the template gives is marked *the template's*.

## The lines

### K, the cold reader

- K1. `Epx.Window.open` does not fault where `DISPLAY` is unset: epx takes its `none` backend under Wayland, or `/dev/fb0` with neither set, and `open` answers. **Sort:** Fix, decided by the user 2026-11-23, question 1's (b): after epx starts, `open` asks epx which backend it opened and faults where it is `none`, with `Fault("epx opened no backend that shows a window")`. The library still does not choose the backend, and the framebuffer stays as epx has it. §11, §12 and the page say so, the sentence that `DISPLAY` unset faults goes, and a test holds it with `EPX_BACKEND=none`. The sentences are the session's, the code and the test an agent's.
- K2. tree_db is no dependency of epx at `3fdacef`, whose `epx.app` lists kernel and stdlib alone: five places say it is, the `badmatch` fault never comes, and its unlicensed code is copied into the archive. **Sort:** Fix, made: tree_db goes. epx dropped it from `epx.app` in its `84af6dc`, 2026-10-23, which the pin holds since 2026-11-08, so *tree_db Returns*' reason is gone. Out go the submodule `erl/tree_db`, `ERL_DEPS`'s `tree_db`, §12's sentence, the five places, `THIRD_PARTY_LICENSES`' section and the acknowledgments' heading. The session's, with `make test`.
- K3. A filled `drawTriangle` leaves out corners and edge pixels in 259 and 1156 of 2000 random triangles, and draws nothing of a flat one; `drawPolygon` misses edge pixels too. **Sort:** Fix: an epx defect, so `epx_bugs.md` gains 45: a filled triangle leaves out corners and edge pixels, and all of a flat one; a filled polygon leaves out edge pixels of its outline. §9 and the pages state the fill as epx draws it, citing 45, and a test holds the stated case. The sentences are the session's, the test an agent's. Filing at epx's tracker waits for the user's word.
- K4. *Using it*'s package route cannot be walked: the published 0.2.0 archive holds no `package.conf`, `VERSION` or pages, and `make release` refuses a development build of `ern`. **Sort:** Fix, the session's: the README says the 0.2.0 archive is in the old layout and cannot be named in a `package.conf`, that until 0.3.0 is published the library is used from a checkout, and that the pages stand in the archive from 0.3.0 on. With D3 and K7.
- K5. `make` does not say an earlier `ern` is too early: 0.10.0 prints `no job unpack` and its list of jobs. **Sort:** The template's: it fixes the Makefile's check and the README's sentence at 0.11.0's release and says what to take. With D2.
- K6. `make clean` leaves what `make lib` wrote under `erl/`. **Sort:** Fix, the session's: the README says `make clean` leaves what epx's and tree_db's own `make` built under `erl/`. The Makefile's header is the template's. With D4.
- K7. `VERSION` and the README say 0.2.0, the page says `subPixmap` is *Since 0.3.0*. **Sort:** Fix, the session's: the README says the checkout is the coming 0.3.0; `VERSION` rises at the release (`release.md` step 7).
- K8. `pkg-config: not found` is printed three times in every `make`, unnamed, and decides whether epx builds its Wayland backend. **Sort:** Fix, the session's: the README names `pkg-config: not found` as expected, and says what it decides. With D26.
- K9. *Building* says `make` fills `lib/`, which stays empty; what it fills is `erl/`. **Sort:** Fix, the session's: the README says `lib/` holds the packages `package.conf` names, none here, and that `make lib` builds epx under `erl/`.
- K10. "A file not called `ern` is not reached this way" has to be guessed at. **Sort:** Fix, the session's: the sentence as K10's fix has it.
- K11. The `undef` cause has a second source, an `ebin` without its NIF, and the pages never name `--libs-dir`. **Sort:** Fix, the session's: `Epx`'s page names both causes of `undef` and `--libs-dir`. With D6.
- K12. Three sentences read several times: `scroll`'s target outside the area, `setClip`'s crash, and the window's "flags". **Sort:** Fix, the session's: each of the three sentences split, and "flags" gone from the page.
- K13. The hand-run lines write `build/<name>.ppm`, `make examples` writes `build/examples/<name>.ppm`. **Sort:** Fix, the session's: the hand-run lines of `examples/README.md` and the six first comments write `build/examples/<name>.ppm`.
- K14. Wanted and not found: a `fromPpm`, a way to learn which backend a window has, a wait until a show is on the screen. **Sort:** Dropped: a `fromPpm` and a wait for the screen are functions no first user's program needs, and the plan holds the library done; the backend goes with question 1.
- K15. *Ernest's*: `ern build` without the load path says `unknown type Epx.Pixmap`, not that no module `Epx` stands on it. **Sort:** Ernest's: a line of `language_feedback.md`.
- K16. *Ernest's*: no `Optional.forEach`; the form is written at 5 sites in three examples. **Sort:** Ernest's: a line of `language_feedback.md`, with its count.
- K17. *Ernest's*: epx's info report "no backend selected" never reaches the user. **Sort:** Ernest's: a line of `language_feedback.md`.
- K18. *Ernest's*: a fault the program reads as a value is still written to standard error. **Sort:** Ernest's: dropped. The guide's §6.3 states it, and a fault is written where it happens by principle 3.
- K19. *Ernest's*: explicit `Int.toFloat` at 19 sites in five examples. **Sort:** Ernest's: dropped. A conversion written out is principle 3's; the count stays here.
- K20. *Ernest's*: three wrong guesses refused with no pointer to the near neighbor (`..`, `List.length`, `Random.int`). **Sort:** Ernest's: a line of `language_feedback.md`.

### C, the code reader

- C1. `create`'s fill closes a difference epx no longer has, since epx allocates with calloc, and costs the pixmap's size in resident memory; its comment is false and `newIsZero` passes without it. **Sort:** Fix, made: the fill goes. *The first cut* filled since epx left the memory as the host gave it, and epx allocates with `calloc` since its `23a0ed2`. Out go `rawFill` in `create`, §1's clause, the row's `pixmap_fill/2`, `toPpm`'s comment and its row's "without its fill". §2's sentence stays, held by `newIsZero`. An agent's.
- C2. The test `operations` cannot tell DstAtop from Xor: with a source alpha of 128 the two agree. **Sort:** Fix, an agent's: a source alpha other than 128, the expected colors from epx.
- C3. Three rules of §4 have no test: the area functions reading within the source's clip, `copyTo` reading no clip, and `putPixels` cut at the left, the top and inside a sub-pixmap. **Sort:** Fix, an agent's: three tests with the reader's expectations, each with its `// design §4:` comment.
- C4. `toPpm` holds three copies of the pixels at its peak; for an Rgb pixmap the copy is not needed. **Sort:** Fix, decided by the user 2026-11-23, question 4's (a): where the pixmap is `Rgb`, `toPpm` reads its own bytes with `getPixels`, and otherwise copies as now; the design's row says so and §5's memory fault for `toPpm`'s copy names a pixmap of another format; a test holds that both ways write the same file. The sentences are the session's, the code and the test an agent's.
- C5. `putPixels`' comment no longer holds: epx now refuses bytes too few with `badarg`. **Sort:** Fix, an agent's: the comment as C5's fix has it.
- C6. Two comments of `boids.ern` no longer hold: `neighborsOf` is `withinSight`, and the list of the acting parts leaves out `flown` and `emptySky`. **Sort:** Fix, an agent's: `withinSight` named, and the two functions added to the list.
- C7. The window's *A call's cost* says a call answers at once; the first `open` waits for epx to start. **Sort:** Fix, the session's: the page says the first `open` waits for epx to start.
- C8. `withinReach`'s comment says 65535 where the code cuts at 32767. **Sort:** Fix, an agent's: the comment cites 32,767 and §11.
- C9. `whitted.ern` binds `seed1` and `seed2` in seven functions, against the style guide. **Sort:** Fix, an agent's: `seed` rebound in the seven functions.
- C10. `clock_face.ern`'s `type Msg = Enter` and its color named `second`. **Sort:** Fix, an agent's: `FaceMsg = EnterPressed`, and `secondHand`.
- C11. A one-arm `match` only destructures a tuple, in `getPixel`, `colorOf` and three places of `clock_face.ern`. **Sort:** Fix, an agent's: `let` for the five one-arm matches, `colorOf`'s parameter `channels`.
- C12. `setClip` binds a name only to pass it once. **Sort:** Fix, an agent's.
- C13. The ray tracers name `write` a function that renders and writes. **Sort:** Fix, an agent's: `render`.
- C14. `boids.ern:184` wraps one expression in a block. **Sort:** Fix, an agent's.
- C15. `test/two_nodes.ern`'s `text` is a second name for `String.fromUtf8Lossy`. **Sort:** Fix, an agent's: `String.fromUtf8Lossy` called where `text` was.
- C16. *The template's*: `tools/docs.ern`'s `isNumber` checks only the first character, and `== false` is written 22 times. **Sort:** The template's: stays here for the template, as the user said, 2026-11-23.
- C17. The design states no bound on how long one call holds its scheduler; a filled triangle takes 113 ms at the library's bounds. **Sort:** Dropped: nothing to fix, and the pages price the triangle at the bounds already (*The item that moved the pin*).
- C-E1. *Ernest's*: no visibility for a library's own modules, so its checks are copied, `limit` and `extent` three times each. **Sort:** Ernest's: dropped. Ernest's 135 asked it, Ernest dropped it and this repository agreed (*The feedback checked against 0.10.0*).
- C-E2. *Ernest's*: `Fs` has no recursive remove, as the second line of `language_feedback.md` says. **Sort:** Ernest's: the second line of `language_feedback.md` already.
- C-E3. *Ernest's*: `Float.sqrt` and `Float.pow` answer an `Optional` at 5 sites where `None` cannot come; nothing asked. **Sort:** Ernest's: dropped. Ernest's 274 decided it, the five sites holding its rule.

### D, the documents reader

- D1. The archive's `priv/` carries Monotype fonts, `arial*.ttf` and `times*.ttf`, all rights reserved, that `THIRD_PARTY_LICENSES` does not name; the published 0.2.0 archive holds them too. **Sort:** Fix, decided by the user 2026-11-23, question 5: 0.3.0's archive carries in `priv/` only `epx_nif.so`, which an agent checks the suite, the examples and a window run with, and `THIRD_PARTY_LICENSES` says what `priv/` holds; the 0.2.0 archive comes off its GitHub release the day 0.3.0 is published, the README linking 0.3.0 alone, a step of milestone 11 on the user's word. The plan's other named decision, epx's C built or its source, stays for the release.
- D2. `make` does not say so where an earlier `ern` is found (as K5). **Sort:** With K5.
- D3. The pages are not in the 0.2.0 archive, and that archive does not load on `ern 0.11.0` (as K4). **Sort:** With K4.
- D4. `make clean` leaves what `make lib` built (as K6). **Sort:** With K6.
- D5. *The template's*: `full_review.md` says a reader writes its list to a file, `agents.md` that an agent cannot. **Sort:** The template's: stays here for the template.
- D6. §5's "nothing else faults" leaves out epx not on the load path, and §12's faults. **Sort:** Fix, the session's: §5 gains epx not on the load path, its `undef` cause and an `ebin` without its NIF, and says "but what §10 and §12 list".
- D7. The design cites `CLAUDE.md`'s *Before code*, which no longer exists. **Sort:** Fix, the session's: *Who decides*.
- D8. *The template's*: `full_review.md` says the Makefile names the `ern`; `package.conf` does. **Sort:** The template's: stays here for the template.
- D9. The README's sentence on the tests leaves out `test/`. **Sort:** Fix, the session's: the sentence names `test/`.
- D10. The plan and `epx_bugs.md` name `sub`, which is `subPixmap`. **Sort:** Fix, the session's: the row and `epx_bugs.md` say `sub`, now `subPixmap`.
- D11. The second line of `language_feedback.md` cites principle 5 and an E.0 rule the report does not hold in those words. **Sort:** Fix, the session's: the line cites principle 1 and E.0's rule by its number.
- D12. `docs/README.md` leaves out `examples/README.md` and `assets/README.md`. **Sort:** Fix, the session's: two lines.
- D13. The README says tree_db has a `priv`. **Sort:** With K2: tree_db goes.
- D14. The plan: milestone 9 lists §4, §5, §9, §11 or §12 and not §2, the 0.10 sentence stands beside its successor, milestone 6's row names `--libs-dir lib`, and the table's rows are out of order, milestone 7 nowhere. **Sort:** Fix, the session's: §2 in milestone 9's list, the 0.10 sentence gone, milestone 6's row saying what it was then, the rows in order, and milestone 7's fate said.
- D15. *The template's*: the 150-word measure and the rule against history in comments are owned by no document since `CLAUDE.md`'s *Writing* was cut. **Sort:** The template's: stays here for the template.
- D16. The documents' list lives in `CLAUDE.md` and `docs/README.md`, each with its own words. **Sort:** Fix, the session's: `docs/README.md` points at *Where a fact lives* for the four files it names, and describes only the rest.
- D17. *The template's*: the template's files are listed in `CLAUDE.md` and `full_review.md`, neither with the Makefile. **Sort:** The template's: stays here for the template.
- D18. What `make test` runs is listed in the Makefile, the README and `tools/docs.ern`. **Sort:** Fix, the session's: the README's comment names the kinds of check and points at the Makefile's header.
- D19. A release note's form is in `CHANGES.md` and `release.md`, which differ. **Sort:** Fix, the session's: `CHANGES.md` points at `release.md`'s step 6.
- D20. The design says things twice: no process of its own, a width below 0, the life sentence, §1's list, and two of `CLAUDE.md`'s rules. **Sort:** Fix, the session's: each fact at one place. §1's list points at its sections; a width below 0 and the process the library does not start are stated once and cited; the opening line points at `CLAUDE.md` for its two rules. The three life sentences are of three things and stay.
- D21. `epx_bugs.md` says when a report goes twice, and uses "filed" for two events. **Sort:** Fix, the session's: one sentence on when a report goes, and "written" for the first event.
- D22. The window tried by hand is in the design, `release.md` and W's brief; `release.md` leaves out the clock's `live`. **Sort:** Fix, the session's: `release.md` says each line of the examples' *Seeing them*.
- D23. The examples are described in their table and again in each program's first comment. **Sort:** Dropped: the table is the index a reader picks a program from, and cutting it costs that reader more than the restatement costs the file.
- D24. The release number and the floor stand in places `release.md`'s step 7 does not sweep. **Sort:** Fix, the session's: step 7 names the plan's *Where we are*, the README's archive sentence and the issue template's examples.
- D25. The README's `package.conf` entry needs a digest, which `ern unpack` refuses without. **Sort:** Fix, the session's: the README names the entry's digest.
- D26. The README does not name `pkg-config: not found` (as K8). **Sort:** With K8.
- D27. `make examples` fails in the unpacked archive, which carries `examples/` and the Makefile. **Sort:** Fix, the session's: the README says the examples run from a clone.
- D28. The design's opening promises a library's processes and what each owns, and the design cites documents the archive does not hold. **Sort:** Fix, the session's, in part: the opening line says what the design holds for a library. Dropped in part: the citations of the repository's files lead a reader of the archive to the repository, which holds them.
- D29. Names not in the glossary: "the five area functions", "key", "a blended outline". **Sort:** Fix, the session's: the glossary gains *area function* and *key*, and the page's "blended outline" takes the glossary's word.
- D30. `Epx`'s page says an adapted address "holds nothing" of what its function captured, where §6.5 says it "keeps nothing alive". **Sort:** Fix, the session's: "keeps nothing alive of what its function captured".
- D31. The three lines of `language_feedback.md` carry no mark of whether they were carried. **Sort:** Dropped: the file is the queue, and a line carried gains Ernest's number when Ernest takes it.
- D32. Small ones: "a wart the library ships around" of 42 and 44, `icon.png`'s use unsaid, `docs/README.md`'s "none is open", and tree_db's standing missing from the README's license sentence. **Sort:** Fix, the session's: "a wart the library ships around" reworded, "none is open" gone, the README's license sentence follows K2; where `icon.png` is used waits for the user's word.
- D33. *Ernest's*: report §6.5's "collects it only while" reads backwards, as the first line of `language_feedback.md` says. **Sort:** Ernest's: the first line of `language_feedback.md` already.
- D34. *Ernest's*: an `ern` before 0.11.0 cannot report the floor. **Sort:** Ernest's: dropped. An `ern` before 0.11 cannot know a file that came after it; the check is the template's Makefile's (K5).
- D35. *Ernest's*: the named `ern` is a development build, so no reader can run `make release`. **Sort:** Ernest's: dropped. A release is made with a released `ern`, by rule.

### W, the window reader

- W1. A resized window shows white and loses its picture until the next `show`; the window sets no size hints, and neither the page nor §11 says it. **Sort:** Fix, decided by the user 2026-11-23, question 2's (a): `open` sets `min_width`, `max_width`, `min_height` and `max_height` to the window's size through `window_adjust`, as epx's `epx_askpass` does, and §11 and the page say the window keeps the size `open` gave it. The agent checks under mutter that a resize and a maximize are refused, and where they are not, the sentence of (b) goes in its place: a resized window shows white until the next `show`. The sentences are the session's, the code an agent's.
- W2. With `DISPLAY` unset, `open` answers and nothing is shown (as K1); epx also reads `EPX_BACKEND`, which nothing names. **Sort:** With K1: `EPX_BACKEND` named in §11 and on the page as epx's choice of backend.
- W3. `close` does not take the window off the screen at once: it waits in epx's queue behind every rectangle shown before it, 15.4 s after 200 000 one-pixel shows. **Sort:** Fix, the session's: the page and §11 say `close` is drawn in its turn after the rectangles shown before it.
- W4. tree_db is not needed, and the fault the page names for it never comes (as K2). **Sort:** With K2: tree_db goes.
- W5. The page's `showArea` example fills a white row in a window that shows white. **Sort:** Fix, the session's: the row filled in a color the window does not show.
- W6. `sierpinski.ern`'s gasket is not seen to grow: the program draws it in 20 ms, and the first draw reads it whole. **Sort:** Fix, decided by the user 2026-11-23, question 6's (b): *The front page read against the design* kept `showArea` once a pixel because it makes the gasket grow, and W measured that it does not. `subdivide` loses its window and only writes pixels, `main` shows the pixmap once after the drawing with `show`, the file's comment says so, and the README's quoted `subdivide` and its line 33 follow. The code is an agent's, the sentences the session's.
- W7. `open`'s Errors leave out the warning epx writes on standard error first. **Sort:** Fix, the session's: `open`'s Errors name the warning.
- W8. On this machine the ray tracer's rows fill in a blink with eight workers (minor). **Sort:** Dropped: it depends on the machine, and whitted's rows are seen filling.
- W9. "Once none does": a window a waiting process drops stays on the screen until that process's next collection. **Sort:** Fix, the session's: the page and §11 say a window goes at the host's next collection of the last process that held it.
- W10. The window manager changes a window's size too: odd sizes are rounded up. **Sort:** Fix, the session's: "may put it elsewhere or give it another size".
- W11. The window has no title. **Sort:** Fix, decided by the user 2026-11-23, question 3's (a): the page says a window has no title; no code changes. The session's.
- W12. A pixel's alpha is not shown, which the page does not say. **Sort:** Fix, the session's: the page says a pixel's alpha is not shown.
- W13. The page's second module example waits for Enter without saying so. **Sort:** Fix, the session's: the example prints its prompt.
- W-E1. *Ernest's*: a message foreign code sends unchecked reaches a typed receive, and the fault comes later, at `Io.show`, in the host's terms. **Sort:** Ernest's: a line of `language_feedback.md`.

## The lists

Each reader's list as it was handed in, the reader's scratch paths standing for the programs that show a finding.

### K, the cold reader

Commit read: aeeb37d02cf948b87d2e70b83dd8f6525d97fe9e (clone verified); `ern 0.11.0+93a13b13`. `make`, `make doc`, `make examples`, `make test`, `make format` and `make clean` ended with status 0; `make release` was refused (K4). Read `README.md`, `examples/README.md`, `assets/README.md`, the three pages under `build/`, the six examples, `THIRD_PARTY_LICENSES`, Ernest's guide, style page and `man ern`. Its own programs built and ran on *Using it*'s two lines the first time. Outside its reading list it opened epx's sources under `erl/epx` to diagnose K1 and K2, ran `make -n release`, and downloaded the published 0.2.0 archive. One `whitted … show` opened a window on `:0` by mistake and closed at once on end of input; one 10 by 10 open and close went to the framebuffer backend. `K/` is the reader's scratch directory, `$REPO` its clone; every `ern run` carries `--load-path $REPO/build --libs-dir $REPO/erl` unless shown.

#### Defects

**K1. `Epx.Window.open` does not fault where `DISPLAY` is unset.** `build/epx/window.md` lines 15-17 and 123-125: "Faults where no display can be opened, `DISPLAY` unset or naming no X server, with epx's cause: `foreign function epx:window_attach/1 raised error:{no_backend,default}`." Only "naming no X server" is kept. With `DISPLAY` unset and `WAYLAND_DISPLAY` set (this desktop, or any Wayland session without X), epx takes its `none` backend: `open`, `show` and `close` answer and nothing is shown; epx logs "warning no backend selected" at info level, which `ern` does not write. With both unset (ssh, cron), epx takes its `fb` backend and opens `/dev/fb0` where the user may, here through the `video` group (`show` not called there).

Shows it (`K/win/window.ern`, `K/win/shown.ern`): `env -u DISPLAY ern run … shown.erc` (open, show, close: `Right(Unit)`); `env -u DISPLAY -u WAYLAND_DISPLAY ern run … window.erc` (`Right(Unit)`); `DISPLAY=:97 ern run … window.erc` (the only case that faults as the page says); `env -u DISPLAY erl -noshell -pa erl/epx/ebin -eval 'epx:start(), io:format("~p~n",[epx:backend_info(epx_backend:default(),name)]), halt().'` (`none`; `fb` with `WAYLAND_DISPLAY` unset too). Fix: `open` faults where the backend epx opened is `none` or not a window backend, or the page narrows to what each case does.

**K2. tree_db is not a dependency of the epx this commit pins, and five places say it is.** `README.md:51` ("the `ebin`s of epx and of tree_db, which epx's application depends on"); `build/epx.md:16-17` ("with tree_db's beside it where it opens a window"); `build/epx/window.md:13-15` ("tree_db, an application epx's own lists among those it needs") and `:125-127` ("Faults where tree_db … is not on the load path, with epx's cause from `epx:start/0`, a `badmatch` naming `tree_db.app`"); `examples/README.md:36` and `THIRD_PARTY_LICENSES` ("the tree-based ets storage epx's application depends on"). `erl/epx/ebin/epx.app` at 3fdacef says `{applications,[kernel,stdlib]}`, and `grep -rI tree_db erl/epx` finds nothing; the promised fault never comes.

Beyond the wording: `THIRD_PARTY_LICENSES` says of tree_db "Its repository states no license", and the release recipe copies its compiled code into the archive. Shows it: `cd $REPO/erl && erl -noshell -pa epx/ebin -eval 'io:format("~p ~p ~p~n",[catch epx:start(), code:which(tree_db), [A||{A,_,_}<-application:which_applications()]]), halt().'` gives `ok non_existing [epx,stdlib,kernel]` (backend x11 on `DISPLAY=:0`); `ern run --load-path $REPO/build --load-path $REPO/erl/epx/ebin K/prog/main.erc x.ppm` wrote `x.ppm`; `env -u DISPLAY ern run --load-path $REPO/build --load-path $REPO/erl/epx/ebin K/win/window.erc`: `open` answers, no `badmatch`. Fix: drop the submodule, its copy into the archive and the five sentences.

**K3. A filled `Epx.drawTriangle` leaves out its own corners and edges.** `build/epx.md:1234-1236`: "With a fill, it is every pixel within the corners, its edges among them". Over 2000 random triangles in a 16 by 16 pixmap (`K/probe/corners.ern`, `K/probe/edgesin.ern`): 259 do not draw one of their own three corner pixels, where `drawPolygon` of the same points misses none; 1156 lack a pixel that the same triangle's no-fill edges draw; a triangle whose corners lie on one row, or are one pixel, draws nothing, where the polygon and the no-fill triangle draw it.

`drawPolygon` (line 1268, "its edges among them") lacks an edge pixel of its own outline in 228 of the 2000 triangles and in 323 of 2000 four-point polygons. A first user meets it: the clock's hands and the boids are filled triangles. Shows it: `let pixmap = Epx.create(16, 16, Epx.Rgb); Epx.drawTriangle(pixmap, Epx.Gc.create(), 10, 13, 13, 14, 14, 8); Epx.getPixel(pixmap, 13, 14)` is a corner and black, row 14 not drawn (`K/probe/onetri.ern` prints both pictures); `Epx.drawTriangle(pixmap, context, 0, 1, 2, 1, 4, 1)` writes nothing (`K/probe/edges.ern`). Fix: draw the triangle through the polygon's fill, or state on the page which pixels a fill leaves out.

**K4. The package route of *Using it* cannot be walked, and the README places pages in an archive that holds none.** `README.md:47` and `:60`: "Their pages stand in the release's archive as `docs/man/epx.md` … The release is 0.2.0." and "A program names it by an entry of its own `package.conf` and puts the archive under its `lib/`; `ern unpack` unpacks it there". The published `epx-0.2.0.tar.gz` (sha256 ce55d0d6…e358, 173 entries) holds no `docs/`, no `package.conf` and no `VERSION`, so `ern unpack` refuses it; the README says it "holds the layout before", but not that there is therefore no archive a user of `ern 0.11.0` can name. `make release` refused here: "a release is not made with a development build of ern" (status 2), which the README does not mention.

Shows it (`K/pkg`, the README's URL in the entry): `ern unpack` gives `lib/epx-0.2.0.tar.gz: holds no package.conf` and `holds no VERSION`. An archive assembled by hand in line 60's layout (`K/hand`) unpacked, built and ran "with no option", and with `--package-dir` from elsewhere, the same picture: the reader's reconstruction, not the release's. Fix: publish an archive in the new layout, or say plainly that until one is published the library is used from a checkout.

**K5. `make` does not say that an earlier `ern` is too early.** `README.md:64`: "`make` says so where an earlier is found". The first thing `make` runs is `ern unpack`, a job 0.10.0 lacks: `ERN=/home/jocke/opt/ernest/bin/ern make` gives `ern: no job unpack; the jobs are build, doc, format, run, test, shell, config, reload and stop; …` and `make: *** [Makefile:92: lib] Error 1`. Fix: compare `ern --version` with `package.conf`'s `ernest` before the first job and say "written for ern from 0.11.0, and this is ern 0.10.0".

**K6. `make clean` leaves what `make lib` wrote.** `README.md:78`: "`make clean` removes what the build and `make lib` wrote". After it, `erl/epx/ebin/*.beam`, `erl/epx/obj/*.o`, `erl/epx/priv/epx_nif.so` and `erl/tree_db/ebin/*.beam` are still there; it removes `build`, `tools/build`, `test/build`, `examples/build` and the directories under `lib/`. Shows it: `make clean; ls erl/epx/priv/epx_nif.so erl/epx/obj | head`. Fix: run each submodule's own `make clean`, or change the sentence to what is removed.

#### Clarity

**K7. Version labels disagree.** `VERSION` and `README.md:47` say 0.2.0; `build/epx.md:412` says of `subPixmap` "*Since 0.3.0.*". A reader finds a function marked for a release that does not exist, and a `make release` here would write a second `epx-0.2.0.tar.gz` that differs from the published one in layout and digest. Fix: say in the README that the checkout is the coming 0.3.0, or raise `VERSION`.

**K8. `pkg-config: not found` during `make`.** `README.md:78`: "epx's NIF needs a C compiler and the X11 and xcb headers, and epx's own `make` prints warnings from its C and Erlang sources, which are expected." `/bin/sh: 1: pkg-config: not found` is printed three times in every `make`, neither of those warnings; epx's `c_src/Makefile` uses pkg-config to decide whether the Wayland backend is built, so the build differs by machine, which bears on K1. Fix: one sentence that the line is expected, and what a machine with pkg-config and the Wayland headers builds.

**K9. `lib/` and `erl/` are mixed up in *Building*.** `README.md:67` and `:78`: "`make` # builds: lib/ filled, each package and then the library compiled" and "leaves each archive under `lib/`". `package.conf` names no package; `make` leaves `lib/` empty, and what it fills is `erl/`. Fix: say that `lib/` is for named packages, of which there are none, and that the Erlang stands under `erl/`.

**K10.** `README.md:64`, "A file not called `ern` is not reached this way." `ERN=K/other/myern make`, a link named `myern`, built the library; what the sentence means (a test or an example that calls `ern` by name will not find it) has to be guessed. Fix: "a test or an example that names `ern` does not find an `ERN` whose file is called something else".

**K11. The `undef` cause has a second source the page does not name.** `build/epx.md:18-20`: "Run without epx's `ebin`, a call faults with a cause such as `… epx:pixmap_create/3 raised error:undef`". The same cause comes where the `ebin` is there and `priv/epx_nif.so` is not beside it, the host's "Failed to load NIF library" above it (`K/nonif`, an `ebin` copied alone). The pages say "puts epx's `ebin` directory on its load path" and never name `--libs-dir`, which the README uses. Fix: name both causes and the option.

**K12. Three sentences read several times.** `build/epx.md:763-765` (`scroll`): "The target outside it is left as it was, but by a scroll of two amounts neither 0 into a larger target, below, and a pixel is written in the target's format." (the behavior is as the later paragraph says, checked); `build/epx.md:987-991` (`setClip`): "…which may crash the node: each function that writes or reads within a clip, the drawing functions and `getPixel` among them."; `build/epx/window.md:44-45`: "whatever the window's flags", where the Ernest API shows no flags. Fix: split each into two sentences, and drop "flags".

**K13. Two places for the pictures.** `examples/README.md:10-16` and each example's first comment write `build/<name>.ppm`; `make examples` and `assets/README.md` use `build/examples/<name>.ppm`; the hand-run commands put pictures in the library's build root beside `epx.erc` and the pages. Fix: write `build/examples/<name>.ppm` in the hand-run lines too.

**K14. Wanted and not found.** A way to read a picture back (`toPpm`, no `fromPpm`); a way to learn that a window really opened, or which backend it uses (K1); a function that waits until a shown pixmap is on the screen (the page says none does). The README says the window "takes nothing back", so events were not looked for.

#### Ernest's, not this program's

**K15. `ern build` without the load path does not say the module is missing.** It says `main.ern:17:16: unknown type Epx.Pixmap`, or `call.ern:2:24: unknown name Epx.width` once for a line that names `Epx.width`, `Epx.create` and `Epx.Rgb`. `ern run` says it well: "cannot find module Epx (epx.erc), which Main needs, on the load path"; the shell adds "= help: :load Epx.Gc puts it in scope". Shows it: `cd K/nolp && ern build main.ern`. Ask: the build's message says that no module `Epx` stands on the load path.

**K16. The library lacks `Optional.forEach`.** `man Ernest.Optional` has `map`, `andThen`, `withDefault`, `isSome` and `isNone`. `match window { Some(shown) -> act(shown) | None -> Unit }` is written at 5 sites in three examples (sierpinski 2, raytracer 1, whitted 1), one of sierpinski's the README's showcase function.

**K17. The host's info report is dropped.** epx's "warning no backend selected" is logged at info level, and `ern` writes only warnings or worse (`man ern`, DESCRIPTION); the one line that explains K1 never reaches the user. The program's fix is K1's; whether a foreign library's info reports should be reachable is Ernest's to weigh.

**K18. Every fault is written to standard error, even one the program reads as a value.** The guide's §6.3 says so. A probe that takes each fault through `Process.run` wrote a trace block for each; outside `ern test` there is no way to say a fault is expected.

**K19. Explicit `Int.toFloat` at 19 sites in five examples** (clock_face 2, raytracer 4, mandelbrot 4, boids 2, whitted 7); 31 lines when `Float.round` and its kin are counted; the same form in the reader's own `star`.

**K20. Three wrong guesses, each refused without a pointer.** `[x, ..acc]` got "expected an expression instead of `..`", the guide's §2.5 has `::`; `List.length` got "unknown name List.length", it is `List.size`; `Random.int` does not exist, it is `Random.nextInt(seed, bound)`, bound included. The messages were understood, but none names the near neighbor.

#### What held

About 120 probes (`K/probe/probe.ern`, `draw.ern`, `edges.ern`) matched the page apart from K3: every bound and its cause and the 2 GiB fault; the clip rules, sub-pixmaps and all six formats; all 17 operations to the digit on a half-transparent pair; `scroll`'s odd case into a wider target; line widths, the border rules, the 2 by 8 ellipse's six rows, the even-odd fill and `Antialiased`'s two cases; the context's defaults. `make test`: 143 cases passed and 11 were compiled only.

The examples: usage and status 2 or 1 as their comments say; `whitted` and `raytracer` on 1 and on 8 workers byte for byte the same; `boids` twice the same picture; five of the six assets equal `make examples`' output pixel for pixel, the clock differing by the time. A clone made without `--recursive` says "erl/tree_db is empty: git submodule update --init"; `main` without `export` gives the refusal the README names; the README's `subdivide` is the file's.

#### Not tried

Anything that needs a window on the screen (the close button's message, the first show by two processes, flicker); the freed pixmap across two nodes (`make test`'s TwoNodes passed); the concurrent clip hazards, which may crash the node; `scale` of an 8192 by 8192 pixmap; Whitted's spheres at sixteen samples.

### C, the code reader

Commit read: aeeb37d02cf948b87d2e70b83dd8f6525d97fe9e; `ern 0.11.0+93a13b13`. `make test` passes in its clone, exit 0, about 33 s. No window opened, no node left running; one probe changed the clone (C2), which was restored. The probes stand under the reader's scratch directory, `review/C/probes/`, built with `ern build --source-root probes --build-root probes/build --load-path clone/build probes/NAME.ern` and run with `ern run --load-path clone/build --libs-dir clone/erl probes/build/NAME.erc [args]`.

#### Defects of the program

**C1. `create`'s fill closes a difference epx no longer has, and it costs the pixmap's whole size in resident memory.** src/epx.ern:358-360; design §1, line 19, and the table's row for `create` at line 23. The code: `// epx leaves a new pixmap's memory as the host gave it (design §2).` and `rawFill(pixmap, #(0, 0, 0, 0));`; the design: "Also closed: a pixmap `create` makes is filled", and the row's `pixmap_create/3`, `pixmap_fill/2`. At the pin `epx_pixmap_init` allocates with calloc (erl/epx/c_src/epx_pixmap.c:1681, since epx 23a0ed2), so a new pixmap is already 0 and the comment is false. The fill writes every page, so the host must back pages calloc leaves unbacked until written.

`newIsZero` (src/epx.ern:1818-1825) passes with the fill deleted: it holds §2's sentence, not the fill. Probes: `probes/unfilled.ern` makes raw `pixmap_create/3` pixmaps after 2,520 dirty ones were made and dropped and prints `raw pixmaps all 0: #(true, true, true)`; `probes/rss.ern` on an 8192×8192 Argb pixmap: VmRSS 106,516 kB with `raw`, 370,900 kB with `library`; `probes/createcost.ern`: 0 ms raw, 16 ms through `create`. Fix: drop `rawFill`, §1's "filled" clause and `pixmap_fill/2` from `create`'s row; keep §2's sentence with `newIsZero` as its test; `toPpm`'s comment at lines 1580-1581 and its row's "without its fill" go too. The user's call; the reason is Lean, and §1 closes a difference only where epx differs.

**C2. The operation test cannot tell DstAtop from Xor.** src/epx.ern:1937-1984, the test `operations`: the source is `Color(alpha = 128, …)`, and the expected rows for DstAtop and Xor are both `Color(alpha = 128, red = 87, green = 1, blue = 62)`. With a source alpha of one half, αs equals 1−αs, so the two operators' sums and results are the same. Shown by: in the clone, the two atoms swapped in `operationAtom` (src/epx.ern:1673-1674, `DstAtop -> "xor"`, `Xor -> "dst_atop"`); `ern build src` and `ern test --libs-dir erl build` printed `operationArea combines as each operation says: passed`. Fix: a source alpha other than 128, such as 192, the expected colors taken from epx again.

**C3. Three rules of design §4 hold today, and no test checks them, so each would pass broken.** (a) "the area functions read only within the source's [clip]": only the target's clip is tested, by `targetClipped` (src/epx.ern:2038). (b) "`copyTo` … do not read the clip": `copiedTo` (src/epx.ern:1724) sets no clip; only `scroll`'s ignoring of both clips is tested, by `scrollUnclipped` (line 2302). (c) "A rectangle that reaches outside … is cut to the part within it", for `putPixels` cut at the left or the top, and cut inside a sub-pixmap, which needs epx to skip the bytes of the columns and rows cut off; only the empty rectangle and the target's clip are tested.

Shown by `probes/clips.ern`, each rule holding as stated: copyArea from a source clipped to its middle pixel gives [0, 2, 0], operationArea Copy the same; copyTo with both pixmaps clipped gives [1, 2, 3]; putPixels at x −1 gives [2, 3, 0], at y −1 [2, 3], at x 2 [0, 0, 1]; putPixels into a sub-pixmap at −1 gives [0,0,0,0,0,2,3,0]. Fix: three regression cases with these expectations, each with its `// design §4:` comment.

#### Clarity, cost, and comments that no longer hold

**C4. `toPpm` holds three copies of the pixels at its peak, and for an Rgb pixmap one of them is not needed.** src/epx.ern:1577-1586, and the design's row at line 44: `let rgbPixmap = rawCreate(...); copyTo(pixmap, rgbPixmap); … String.toUtf8(header) <> getPixels(rgbPixmap, …)`. `probes/ppmpeak.ern` on an 8192×8192 Rgb pixmap (192 MiB of pixels): VmHWM 304,200 kB before `toPpm` and 891,520 kB after; the 560 MiB between is three copies, the Rgb copy, the bytes `getPixels` answers, and the joined file. `getPixels` does not read the clip (§4), so for a pixmap already in Rgb the copy is its own bytes again; the joined file is `toPpm`'s answer and stays. Fix: where the format is Rgb, `getPixels` on the pixmap itself, and the row at line 44 says so. The user's call, the reason Lean; not a defect against the design, which names the copy.

**C5. `putPixels`' comment no longer holds at the pin.** src/epx.ern:636-638: "epx writes nothing from bytes too few by a pixel or more, reads past their end where they are too few by less, and leaves too many unread". `put_pixels` in epx_nif.c now raises badarg whenever `bin.size < w*h*psz`. `probes/fewbytes.ern`, raw `pixmap_put_pixels/7`: one byte short gives `Left(Fault("foreign function epx:pixmap_put_pixels/7 raised error:badarg"))` and the pixmap unchanged; a pixel short the same; one byte too many `Right(Unit)`, the pixels written. The library's check stays, still needed for bytes too many and for the library's own cause (§5). Fix: "epx refuses bytes too few with badarg and leaves too many unread (design §5)."

**C6. examples/boids.ern has two comments that no longer hold.** Line 363 says "which `neighborsOf` leaves above 0"; no `neighborsOf` exists, the function is `withinSight` (line 339), which leaves out a distance of 0. Lines 30-36 list "the parts that act, `main`, `write`, `animate`, `reader`, `draw` and `drawBoid`", leaving out `flown` (line 202), which draws, and `emptySky` (line 208), which makes a pixmap. Fix: name `withinSight`, and add the two functions to the list.

**C7.** src/epx/window.ern:54: "A call's cost. A call answers at once." The first `open` of a node waits for epx's application to start: `epx:start/0` runs `ensure_all_started` and then a gen_server call to `epx_font:sync()`; §11 itself says `epx:start/0` "answers at once where it is" already running. Fix: "A call answers at once, but the first `open`, which waits for epx to start."

**C8. `withinReach`'s comment gives a different number from the code.** src/epx/window.ern:306-309: "so that no row is drawn past 65535, which the X protocol takes back into the window". The code cuts at `windowLimit`, 32767; §11 says "to the first 32,767 columns and rows, beyond which no window reaches". Fix: "cut at the 32,767th column or row, beyond which no window reaches (design §11)".

**C9. Names end in a number, against guide/style.md line 23, "No variable's name ends in a number".** examples/whitted.ern binds `seed1` and `seed2` in seven functions: lines 396-398, 412-416, 459-462, 479-482, 508-512, 522-526 and 626-630. boids.ern's `hatched` (line 307) writes the guide's form, `let #(across, seed) = Random.nextFloat(seed)`. Fix: rebind `seed` each time. The x1 … y3 of `drawLine` and `drawTriangle` (src/epx.ern:1242-1255 and 1468-1490, and design §9's table), and clock_face's destructuring at lines 192 and 205, number a point, the number the thing named: kept.

**C10.** examples/clock_face.ern:83 declares `type Msg = Enter`. style.md lines 53-54 name a mailbox type for its process, with `Msg`, and an event in the past tense; boids.ern declares `type FlockMsg = EnterPressed` for the same message. Fix: `type FaceMsg = EnterPressed`, used in `reader` (line 165) and `live` (line 151). In the same file `let second : Epx.Color` (line 80) names a color with a word that means a time on a clock, where its siblings `paper`, `dial` and `ink` are things. Fix: `secondHand`.

**C11. A one-arm `match` only destructures a tuple, which `let` already does (principle 2).** src/epx.ern:548-551, in `getPixel`; src/epx/gc.ern:524-527, in `colorOf`, whose parameter is named `term` though it is no `Foreign.Term`; examples/clock_face.ern:191, 204 and 215. Fix: `let #(alpha, red, green, blue) = rawGetPixel(…);` and the like, and `colorOf`'s parameter renamed `channels`.

**C12.** src/epx.ern:1170-1171, in `setClip`, binds a name only to pass it once: `let rectangle = #(…); rawSetClip(pixmap, rectangle)`. Fix: pass the tuple directly in the call.

**C13.** examples/raytracer.ern:240 and examples/whitted.ern:307 name `write` a function that starts the workers, shows rows, waits for the workers and writes the file; the name says only the last. Fix: `render`, and keep the comment.

**C14.** examples/boids.ern:184 wraps one expression in a block: `[name] -> { write(name, flown(…)) }`. Fix: drop the braces.

**C15.** test/two_nodes.ern:331 gives one library function a second name: `fn text(bytes) = String.fromUtf8Lossy(bytes)`, used 8 times. Fix: call `String.fromUtf8Lossy` directly.

**C16. tools/docs.ern is the template's file, so these are the template's.** `isNumber` (lines 863-867) checks only the first character, so "4x" counts as a number; its callers (lines 782-799) need "4.4" in "MVP 4.4" to pass, so its real work is "begins with a digit". `== false` is written 22 times where `!` would read. Fix: rename it `startsWithDigit`, and use `!`.

**C17. The design does not say how long one call may hold its scheduler.** The longest call found at the library's bounds is a filled triangle, 113 ms on a 16×16 pixmap; a filled ellipse, an ellipse's border, a rounded rectangle, and lines and outlines of the widest width each took 0 ms (`probes/drawcost.ern`, one figure per run). Fix: none needed; one sentence in §9 only if the user wants that bound stated.

#### Checked and found sound

§12's no-display fault, as stated: `probes/nodisplay.ern` with `DISPLAY=:97` gives `Left(Fault("foreign function epx:window_attach/1 raised error:{no_backend,default}"))` after 6 ms. All six examples end with status 2 on bad usage and status 1 on a file they cannot write, as their headers say. No `foreign fn` does work Ernest could do. No code stands outside a design section. test/two_nodes.ern holds the freed pixmap of §2 and §5 on two nodes as designed.

#### Ernest's, not the program's

**C-E1. There is no library-private visibility (report §4.2), so the checks are copied into each module that needs them.** `limit` 3 times (src/epx.ern:1595, src/epx/gc.ern:535, src/epx/window.ern:319); `extent` 3 times; `coordinate` 2 times; `channels` 2 times (src/epx.ern:1629, gc.ern:550); `isByte` 2 times; the test colors `white` and `black` 2 times. The copies carry comments, at gc.ern:530 and window.ern:314-315, that exist only because the language requires the copying ("which it keeps private"). Principle 2: one job, written three times. Ask: a visibility for a library's own modules.

**C-E2. Fs has `makeTempDir` but no recursive remove.** test/two_nodes.ern:322-330 writes its own `removedTree` over `Fs.list` and `List.tryMap`. Principle 5 and E.0's rule 3: a general operation of the type, which a reader looks for beside `makeTempDir`. Ask: a recursive remove in Fs.

**C-E3. `Float.sqrt` and `Float.pow` answer `Optional`, so where the argument is known to be in range a program writes a fault arm and a comment saying why `None` cannot come.** 5 sites: examples/raytracer.ern:92 and 401, examples/whitted.ern:664 and 672, examples/boids.ern:420 (whitted.ern:135 and 571 are real `None` cases, not counted). Principle 3 working as designed; nothing asked, the count given because the brief asks for it.

No installation page was opaque or silent for this reading. pkg-config is missing on the machine, and epx still built with X11, XCB and FB.

### D, the documents reader

Commit read: aeeb37d02cf948b87d2e70b83dd8f6525d97fe9e, in its own clone; `ern 0.11.0+93a13b13`. `make test` passes from the fresh clone. `make release` refuses a development build of `ern`, so the archive's statements were checked with `make -o test -o doc release` and a wrapper answering `--version` as `ern 0.11.0`. `$C` is the reader's clone; `$OLD` is an `ern` 0.10.0.

#### Defects (false or stale statements), most serious first

**D1. The archive's `priv/` carries Monotype fonts that no document names.** `THIRD_PARTY_LICENSES`:3, README.md:60: "its `priv/` epx's compiled C, its NIF among it"; "with epx's `priv/` beside it". The archive carries epx's whole `priv/`, 16 MB: `truetype/arial*.ttf` and `times*.ttf`, whose notices read "The Monotype Corporation plc … All Rights Reserved … MS core font", about 90 `.efnt` bitmap fonts, and `epx.a`. Only epx's MIT notice is given. The published 0.2.0 archive holds the same eight `.ttf` files. Shows it: `git -C erl/epx ls-files priv/truetype; strings -e b erl/epx/priv/truetype/arial.ttf | grep -m1 Monotype`; `curl -sL https://github.com/joagre/ernest-epx/releases/download/v0.2.0/epx-0.2.0.tar.gz | tar tz | grep -c '\.ttf$'` gives 8. Fix: the archive's `priv/` takes only what the library loads, or `THIRD_PARTY_LICENSES` names the fonts and their standing; with the plan's named decision on `priv/`.

**D2. `make` does not say so where an earlier `ern` is found.** README.md:64: "`make` says so where an earlier is found". An `ern` before 0.11.0 has no `unpack` job and reads no `package.conf`: `make` stops with `ern: no job unpack; the jobs are build, doc, …`, and `make build` compiles without a word. Shows it: `ERN=$OLD make`; `ERN=$OLD make build`. Fix: the Makefile compares `ern --version` with `package.conf` before `ern unpack` (the template's), or the README says what an `ern` before 0.11 prints.

**D3. The pages are not in the 0.2.0 archive, and that archive does not load on the `ern` the README requires.** README.md:47, :60: "Their pages stand in the release's archive as `docs/man/epx.md` … The release is 0.2.0." The 0.2.0 archive holds no `docs/man/`, no `package.conf` and no `VERSION`; on ern 0.11.0 its build is refused: `…/epx-0.2.0/build/epx.erc: compiled by another build of ern`. Shows it: `tar tzf epx-0.2.0.tar.gz | grep -c docs/man` gives 0; `ern build --load-path epx-0.2.0/build main.ern`. Fix: say the pages and the package layout hold from 0.3.0 on, and that 0.2.0's archive runs on `ern 0.5` alone.

**D4. `make clean` leaves what `make lib` built.** README.md:78 (the Makefile's header says the same): "`make clean` removes what the build and `make lib` wrote". After `make clean`, `erl/epx/ebin/*.beam`, `erl/epx/priv/epx_nif.so`, `erl/tree_db/ebin/*.beam` and the empty `lib/` are still there. Shows it: `make && make clean && ls erl/epx/priv/epx_nif.so erl/tree_db/ebin lib`. Fix: "removes what `ern` built, and leaves what epx's and tree_db's own `make` built under `erl/`", or clean those too.

**D5. `full_review.md` contradicts `agents.md` on where a reader's list goes** (the template's). docs/full_review.md:20 against docs/agents.md:17: "A reader hands its list back as text and writes it to a file under the review's session's scratchpad, as `agents.md` says of an agent." `agents.md` says "an agent cannot write a file of its report. The session keeps what it needs of it in a file". Fix: "…hands its list back as text, and the session keeps it in a file under its scratchpad".

**D6. §5's "nothing else faults" is false where epx is not on the load path.** docs/design.md:139: "Nothing else faults but what §10 lists." A call run without epx's `ebin` faults with `foreign function epx:pixmap_create/3 raised error:undef`; `Epx`'s page states it, the design does not, though §12 states the same case for tree_db. §12's faults are also outside "what §10 lists". Shows it: `ern run --load-path $C/build main.erc`, without `--libs-dir`. Fix: one sentence in §5 for epx not on the load path, and "but what §10 and §12 list".

**D7. The design cites a `CLAUDE.md` section that does not exist.** docs/design.md:3: "(CLAUDE.md, *Before code*)". The rule is now in *Who decides*. Shows it: `grep -n 'Before code' CLAUDE.md` prints nothing. Fix: cite *Who decides*.

**D8. The Makefile no longer names the `ern`** (the template's). docs/full_review.md:16: "with the `ern` the Makefile names". Since 479b1c6 `package.conf` names it, as CLAUDE.md:52 says. Shows it: `grep -n 'ERN' Makefile`. Fix: "the `ern` `package.conf` names".

**D9. The README leaves out `test/`.** README.md:84: "The tests live in the modules they test, which `make test` runs; `tools/` holds…". `test/two_nodes.ern` came in aeeb37d; README.md:68 and CLAUDE.md:61 name `test/`, this sentence does not. Fix: add "and `test/` a program run end to end on two nodes".

**D10. `sub` names a function that is now `subPixmap`.** docs/plan.md:36 (Milestone 2's row); docs/epx_bugs.md:7: "`sub`, `scroll`, the rounded rectangle and the polygon". No `sub` exists; the function is `subPixmap`, `since 0.3.0`, built 2026-11-08 (plan.md:29); the glossary rules `sub` out. Shows it: `grep -n 'fn sub' src/epx.ern`. Fix: write `subPixmap`, and in the row say it was held back from 0.2.0.

**D11. A feedback line cites a principle and a rule the report does not hold.** docs/language_feedback.md:6: "Principle 5, Appendix E.0's rule that a function stands where a reader who knows the type looks for it". Principle 5 is "Small: few concepts, few primitives", which argues against a new function; Appendix E.0 has no rule in those words, the nearest being shape rule 10, on names, and the admission rules. Shows it: `grep -n -i 'reader who knows' /home/jocke/opt/ernest-0.11.0/share/doc/ernest/report/library.md`. Fix: cite principle 1 and the E.0 rule by its number.

**D12. The documents' list leaves out two tracked documents.** docs/README.md:3-20: "What each document of this repository is." `examples/README.md` and `assets/README.md` are not listed. Fix: two lines.

**D13. tree_db has no `priv`.** README.md:78: "each with its `ebin` and `priv`". Shows it: `ls erl/tree_db`. Fix: "each with its `ebin`, and epx with its `priv`".

**D14. Stale and uneven sentences in the plan.** docs/plan.md:21, :25 against :27, :41, :43-44. Line 25 lists the sections a fix changes as "§4, §5, §9, §11 or §12", line 27 names §2 as well; line 21 keeps "Done 2026-11-10: the floor is 0.10" beside the sentence that replaced it; Milestone 6's row says "the Makefile's `--libs-dir lib`", the Makefile now has `--libs-dir erl`; the table puts Milestone 12 before 10, and Milestone 7 has no row or sentence. Fix: add §2 to line 25, drop the 0.10 sentence, order the rows, and say what became of 7.

**D15. Two rules the checker enforces are owned by no document** (the template's). tools/docs.ern:10 and :45; README.md:70-71: "(CLAUDE.md, *Writing*)". `CLAUDE.md`'s *Writing* no longer states the 150-word measure or the rule that keeps the project's history out of comments; only the checker's comment and the README's `make test` comment state them. Shows it: `grep -n '150\|history' CLAUDE.md` prints nothing. Fix: the rules go back into a document, or the checker's comment stops citing one.

#### Facts restated outside their owner, and lists in two places

**D16. The documents' list** lives in CLAUDE.md:20-28 and docs/README.md:5-20, each with its own description: `known_issues.md` is "…not planned, a line each" in one and "…a line each, until the user takes one up" in the other. Fix: docs/README.md points at *Where a fact lives* for those four and describes only the rest.

**D17. The template's files** are listed in CLAUDE.md:36 and docs/full_review.md:49; neither names the Makefile's shared part, which the Makefile's own header calls the same in every application (the template's). Fix: one list, in `CLAUDE.md`, with the Makefile in it.

**D18. What `make test` runs** is listed in the Makefile's header, README.md:68-73 and the header of tools/docs.ern; the README leaves out the backticked-path check and the tools' own tests. Fix: the README names the kinds and points at the Makefile.

**D19. A release note's form** is in CHANGES.md:3 and docs/release.md:10; `release.md` adds "the design's diff between the last release's tag and this one's", which `CHANGES.md` leaves out. Fix: `CHANGES.md` keeps "as `docs/release.md` says" and drops its own list.

**D20. The design says things twice**, against CLAUDE.md:83: "starts no process of its own" in §1 (line 11) and §2 (line 58); "A width or a height below 0 is 0" in §1, §4, §5, §7 and §9; the life-and-node sentence in §2, §7 and §11; §1's list of differences restates rules of §3, §4, §5 and §8; line 3 restates two of `CLAUDE.md`'s rules, "this is corrected first…" and "Each section has a test". Fix: keep each at its owner, and make §1's list pointers.

**D21. `epx_bugs.md` states when a report goes twice**, at line 3 ("a report goes when the submodule moves…") and line 5 ("Each of these stays until…"), and uses "filed" for two events: "first filed … 2026-10-20 to 2026-11-17" and "filed 2026-11-17" at the tracker. Fix: one sentence, and "written" for the first.

**D22. The window tried by hand** is in docs/design.md:267, docs/release.md:6 and W's brief in `full_review.md`; `release.md` names the word `show` but not the clock's `live`, which examples/README.md:14 lists. Fix: `release.md` says "each line of the examples' *Seeing them*".

**D23. The examples are described twice.** The table in examples/README.md:27-34 restates each program's first comment, and the run lines of *Seeing them* stand in each comment too; they agree today. Fix: the table keeps the program, the picture and the page names, and leaves "what it shows" to the comment.

**D24. The release number and the floor are restated beyond what `release.md` step 7 sweeps:** plan.md:9, "Its last release is 0.2.0"; README.md:60's clause "and holds the layout before"; `.github/ISSUE_TEMPLATE/defect.yml`'s placeholders, `0.1.0` (already stale) and `ern 0.11.0`. Fix: name them in step 7.

#### Clarity

**D25.** README.md:60 says a program "names it by an entry of its own `package.conf`". `ern unpack` refuses an entry without a `sha256`: `the entry for epx has no sha256; lib/epx-0.2.0.tar.gz has 6b54…`. With the digest in the entry, unpack, build and a run with no option all work (tried). Fix: "by its name, version and digest, the checksum published beside the tag".

**D26.** README.md:78 says epx's `make` "prints warnings … which are expected". On a machine without `pkg-config` it also prints `/bin/sh: 1: pkg-config: not found` three times a run. Fix: name it.

**D27. `make examples` fails in the unpacked archive.** The archive carries this README, `examples/` and the Makefile; there `make examples` stops with `erl/tree_db is empty: git submodule update --init`, and `make run` and `make install` refuse a library. Fix: the README says the examples run from a clone (the Makefile's comment is the template's).

**D28.** docs/design.md:3 promises "its processes and what each owns" for a library that starts none. Line 267 is about `make test` and the release, not the arrangement. The design cites `epx_bugs.md`, `release.md` and `CLAUDE.md`, which the archive that carries `docs/design.md` does not hold.

**D29. Names not in the glossary.** The design says "the five area functions" (lines 103, 110) where `Epx`'s page says "`copyArea` and the blends"; "key" recurs across `Epx` and `Epx.Gc` and is not in the glossary; `Epx`'s page (build/epx.md:1279) says "a blended outline", a word the glossary rules out for a border.

**D30.** `Epx`'s page, *A pixmap's life*: "An adapted address that crosses to another node holds nothing of what its function captured". Report §6.5 says the captured values "cross as payload" and that the address "keeps nothing alive". Fix: "keeps nothing alive of what its function captured".

**D31.** docs/language_feedback.md: the three lines carry no mark of whether they have been carried to Ernest; the line that went had a number, "Ernest's 251".

**D32. Small ones.** docs/epx_bugs.md:7 says "each is a wart the library ships around" of 42 and 44, which crash the node, beside CLAUDE.md:53's "Nothing routes around a defect"; assets/README.md:5 says "the repository's icon", nothing says where `icon.png` is used; docs/README.md:11 says "none is open", a state that will go stale; README.md:88 names epx's license and not tree_db's standing, which `THIRD_PARTY_LICENSES` says is "no license".

#### Ernest's, not this program's

**D33.** Report §6.5 (language.md:774): "where the host collects it only while a process of that node reaches it" reads backwards, as `language_feedback.md`'s first line says.

**D34. An `ern` before 0.11.0 cannot report the floor.** It has no `unpack` and reads no `package.conf`, so its message, `ern: no job unpack; the jobs are …`, gives no hint that the `ern` is too old. The fix is the template's Makefile (D2).

**D35. The named `ern` is a development build**, so no reader can run `make release` ("a release is not made with a development build of ern"); the archive's statements can be checked only with a stand-in for `--version`.

No page of the installation the reader needed was opaque; the refusals met were clear, among them `ern unpack`'s missing digest, `ern config --peer-dir` on port 0, "compiled by another build of ern" and "no exported function Main.main".

#### What the reader checked and found true

README's *Using it* commands and the `Main.main` refusal; the simulated archive's layout and its use as a package; `make examples`, five pictures pixel-identical to `assets/*.png` (`compare -metric AE` 0), the clock differing by the time; `collage.png` 1280 by 640 and `icon.png` 128 by 128; the pin `3fdacef` and the commits since `1f462f6` unpushed; epx's issues 6 to 12 against `epx_bugs.md`'s numbers and date; the release dates of 0.1.0 and 0.2.0, 0.2.0 built on ern 0.5.0; every fault text of design §5, §10 and §12 against the code; the report sections the documents cite (§3.8, §3.10, §3.11, §4.2, §6.5, §7.4, §11.9, E.0 shape rule 5); `SECURITY.md`'s path; epx's context defaults and its close-event note; the page headings `examples/README.md` names.

#### Not done

No window was opened (W's); the freed-context and freed-window faults of §10 and §12 were not tried; `whitted16.png` was not rendered again; `make release` ran only with its test and doc steps skipped; nothing was checked against the log.

### W, the window reader

Commit read: aeeb37d02cf948b87d2e70b83dd8f6525d97fe9e; `ern 0.11.0+93a13b13`. The machine: Debian 13.8, Linux 6.12.117, amdgpu, 24 threads. The display server: a GNOME Shell (mutter) Wayland session with XWayland 24.1.6, rootless, at DISPLAY=:0, mutter's `scale-monitor-framebuffer` and `xwayland-native-scaling` on (scale 2). The reader looked at everything below by capture (`xwd -id` on the epx window, then pixel checks and comparisons with the PPM each program wrote), and the user at what *Looked at by the user* says. No run left a window or a process behind, and nothing was killed. The reader's scratch directory, `review/W/`, holds the clone, its programs in `work/prog/*.ern`, the drivers in `work/*.sh`, and small X helpers in `work/c/` (`wmdelete` sends WM_DELETE_WINDOW, `resize` asks for a resize, `cover` puts a window over another, `minimize` minimizes and restores).

#### Defects

**W1. A resized window loses its picture.** The page's *No flicker* (src/epx/window.ern:33-37) and design §11 line 255, "a window covered and uncovered keeps its picture"; neither says what a resize does. The window sets no WM_NORMAL_HINTS (`xprop`), so the user can drag its edge or maximize it. After a resize the whole window shows white (gray(255)), still white 2.5 s later, back only at the next `show`; shrinking it does the same.

It hits every program that shows once and then waits for Enter (mandelbrot, sierpinski, the clock's `show`, the ray tracers once done): the picture is gone for good. Program: `work/prog/resized.erc` with `work/c/hook_resize.sh` (`HOOK=… work/steps.sh resized -- ern run --load-path build --libs-dir erl work/prog/build/resized.erc`), resizing from 200x150 to 300x250, then to 100x80; captures `work/out/resized/02-resize-*.png` and `work/out/resized2/`. Fix: `open` calls `window_adjust` with `min_width`/`max_width`/`min_height`/`max_height` equal to the window's own size, which epx's X11 backend supports (epx_backend_x11.c:1682-1708); otherwise §11 and the page say a resized window shows white until the next show.

**W2. With `DISPLAY` unset, `open` does not fault: it answers, and nothing is shown.** The page, src/epx/window.ern:11-13 and 119-121 ("Faults where no display can be opened, `DISPLAY` unset or naming no X server"); design §11 line 263 and §12 line 277. With `DISPLAY` unset and `WAYLAND_DISPLAY` set (this desktop), epx picks the backend "none", since this build has no wayland backend (`epx:backend_list()` gives `["x11","xcb","fb","none"]`): `open` and `show` answer, no window appears, nothing is written to standard error, and the program waits for Enter and ends with status 0. With both unset (over ssh), epx opens `/dev/fb0`, which the user can write as a member of the group video, and `open` answers, status 0.

Both choices confirmed by asking epx for its default backend's name, "none" and "fb". epx also reads `EPX_BACKEND`, which nothing names: with `EPX_BACKEND=none` and `DISPLAY=:0` the program also answers and shows nothing. Command: `(sleep 2; printf '\n') | env -u DISPLAY ern run --load-path build --libs-dir erl work/prog/build/page_module_one.erc; echo $?` prints "press Enter to close" and 0. Fix: set epx's backend to "x11" before `epx:start/0`, so that a missing X server faults with `{no_backend,default}` whatever the environment, and drop the framebuffer sentence from §11; a change of behavior, the user's decision.

**W3. `close` does not take the window off the screen at once.** src/epx/window.ern:17-18: "`close` takes it off the screen at once." epx's `window_adjust` goes through the same queue as `pixmap_draw` (epx_nif.c:7378-7383): `close` answers at once, and the window stays on the screen until every rectangle shown before it is drawn. 200 000 one-pixel `showArea` calls into a 1000x800 window took 38 ms, and so did `close`; the window was unmapped 15.4 s later. 65 536 one-pixel calls into 256x256 (the gasket's count): unmapped 1.3 s after `close` answered. Programs: `work/prog/flood_large.erc` and `work/prog/flood_gasket.erc` with `work/c/hook_flood.sh`. Fix: say that `close` is drawn in its turn after the rectangles shown before it, as *A call's cost* says of a show.

**W4. tree_db is not needed, and the fault the page names for it never comes.** src/epx/window.ern:9-11 ("the `ebin` of tree_db, an application epx's own lists among those it needs") and 121-123 (the `badmatch` naming `tree_db.app`); design §12 line 277; examples/README.md:36 ("run with epx and tree_db beside it"). epx at 3fdacef lists only kernel and stdlib in its applications (`erl/epx/ebin/epx.app`), and none of its code names tree_db. A run with only epx under `--libs-dir` opens and shows the window correctly, with no fault: `mkdir d; ln -s $PWD/erl/epx d/epx; ern run --load-path build --libs-dir d work/prog/build/page_module_one.erc`, the window the right blue (0,96,160), status 0. Fix: drop tree_db from the page, §12, the examples' README and, if the user agrees, `ERL_DEPS`; or pin an epx that needs it.

**W5. The page's `showArea` example shows nothing one can see.** src/epx/window.ern:225-233, `Epx.fillArea(pixmap, 0, 10, 400, 1, Epx.rgb(255, 255, 255))`. A new window shows white here (that content is "not stated"), so the white row at y=10 cannot be seen; the capture is all gray(255). Program: `work/prog/page_show_area.erc`. Fix: show the black pixmap whole before the row, or fill the row in another color than white.

**W6. sierpinski's gasket is not "seen to grow".** examples/sierpinski.ern:12-15 ("shows each triangle of one pixel in it once drawn … so that the gasket is seen to grow in the order the recursion draws it"); its own lines 32-35 say the window draws "after the program has drawn them all".

The whole program draws in about 20 ms, and the backend's first draw reads the finished pixmap (*Shown later*). The first capture, 6 ms after the window appeared, equals the PPM pixel for pixel, as do all 430 captures over the next 3 s; the remaining 65 536 queued draws take about 1.3 s and change nothing on the screen. Command: `work/burst.sh sierp2 3 5 -- ern run --load-path build --libs-dir erl examples/build/sierpinski.erc build/sierpinski.ppm show`. Fix: say that the window shows the gasket whole, since the drawing ends before the backend reads the pixmap, or drop the claim that it grows.

**W7. The page omits the warning epx writes when no display can be opened.** src/epx/window.ern:119-121, `open`'s Errors; design §11 line 263 names it. With `DISPLAY=:99`, standard error gets `=WARNING REPORT==== … backend_open x11 failed badarg, no default backend (window_attach/1 and pixmap_attach/1 will fail with {no_backend,default})` before the fault, which matches the page. Fix: a sentence in `open`'s Errors that epx writes this warning on standard error first.

**W8. The ray tracer's rows are hardly "seen filling" with eight workers on this machine** (minor, depends on the machine). examples/raytracer.ern:23-26. The window appeared 0.284 s after start; the capture at 0.294 s lacked a few bottom rows, the one at 0.315 s equaled the PPM. whitted with `8 4` filled visibly, over 3.5 s. Fix: none needed, or say that on a fast machine the rows fill in a blink.

#### Clarity

**W9.** "once none does" (src/epx/window.ern:15-16, design line 236). A window that a living process drops stays on the screen until that process's next collection, which a waiting process does not run (report §10): a dropped window was still on the screen 1.5 s later while `main` waited on `readLine`, and went once `main` allocated; a window whose opener process ended was gone within 1.5 s. Program: `work/prog/life.erc`. Fix: "…once none does, at the host's next collection of the last process that held it; `close` does not wait for it."

**W10. The window manager changes the size too, not only the place.** src/epx/window.ern:109-111 (*Bounds*, "one below 1 being 1"). On this desktop odd sizes are rounded up: 1x1 became 2x2, 3x3 became 4x4, 101x51 became 102x52, the extra column and row white. All the examples use even sizes. Programs: `work/prog/small_sizes.erc`, `work/prog/bounds.erc`. Fix: "the window manager … may put it elsewhere or give it another size".

**W11. The window has no title.** WM_NAME, WM_CLASS and _NET_WM_PID are all unset (`xprop`), so GNOME shows an empty title bar; the page says nothing of it. Fix: a sentence on the page, or set epx's `name` key in `open` (epx_backend_x11.c:1678); what the name is, the user's call.

**W12. A pixel's alpha is not shown.** Argb pixmaps with alpha 128 and alpha 0 show as full red; all six formats show correctly. src/epx/window.ern:156-159, "each of its pixels at the window's pixel". Program: `work/prog/formats.erc`. Fix: "a pixel's alpha is not shown".

**W13. The page's second module example waits for Enter without saying so.** src/epx/window.ern:85-97: it prints no prompt, and its lead sentence does not mention Enter, unlike the first example. Fix: `Io.println("press Enter to close")`, or "until Enter is pressed".

#### Ernest's

**W-E1. A message foreign code sends unchecked reaches a typed receive, and the fault comes later, in host terms.** epx sends the close button's `{epx_event, W, close}` to the opener by its host identity, so it is not checked (report §8.4). A `receive { message -> Io.println(Io.show(message)) … }` with `type Msg = Tick` takes it, and `Io.show` then faults with `error:{case_clause,false}` at `ern_show:by_type/4:92`: the host's term, at the show, not at the receive. Program: `work/prog/close_button_variable.erc` with `work/c/hook_close.sh`. Principle 3: the fault is not where it happens; also the report's *The host*, a silent host outcome met by a check. Ask: check what foreign code sends a process at the receive, or give a library a way to route such messages to a typed event.

#### Tried and kept, by capture

mandelbrot, raytracer 8, the clock's `show`, whitted 8 4 and boids each match their PPM pixel for pixel, and the clock's last live frame its file. The clock live: one change a second, at whole seconds, no frame between in about 600 captures. Boids: 122 distinct whole frames in 3.97 s, each with the full count of boid and leader pixels, no half-drawn frame and no lag. Whitted: rows fill without anything partial showing. The page's examples 1, 2 and `show`: the right sizes and colors. The close cycle: `close` unmaps the window, a `show` after it is not seen and does not fault, a second `close` does nothing, a new `open` makes a new window (`work/prog/close_cycle.erc`). The clip is kept; a pixmap larger or smaller than the window, a width below 0 and an origin of -20 behave as stated (`work/prog/clip_and_sizes.erc`).

The close button: WM_DELETE_WINDOW sent three times by the helper leaves the window up, and a receive by constructor leaves the message in the mailbox. A window covered for 1.5 s and uncovered keeps its picture, under a compositor, which keeps contents anyway; a plain X server was not tried. `DISPLAY=:99` gives the stated cause. The first-show race: 900 rounds of four processes gave 2 faults, both with the stated `pixmap_attach` cause, and no segmentation fault (`work/prog/first_show.erc`). ±32767 is accepted, and the window manager places the window on the screen.

#### Not tried

A window whose off-screen copy the display cannot allocate (it risks XWayland, and with it the user's Emacs); anything with two nodes; a non-compositing X server. At about 18:26 local time the reader ran a program that opened `/dev/fb0` (W2); under mutter that buffer is not on the screen.

#### Looked at by the user

Asked of the user when the lists came in, each with mandelbrot's `show` unless another program is named, and written here as answered: the close button pressed three times by hand, the window kept and the picture unchanged until Enter; the window covered by another and uncovered; the window minimized and brought back; the window resized by its corner and maximized (W1); whitted with `8 16 show`, boids' `show` and the clock's `live` watched for flicker and torn frames; the gasket's `show`, whether it grows (W6); the title bar's text and the overview's name and icon (W11); and whether anything appeared on the screen at about 18:26, when the framebuffer was opened (W2).

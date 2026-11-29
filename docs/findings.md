# Findings

The release review of 0.3.0, at `0909c87` on `ern 0.12.0`: K, the cold reader, and C, the code reader, run as `full_review.md` says. A line each until it is done, dropped or planned; each reader's whole list stands below.

- **C3.** `antialiased` in `src/epx/gc.ern` draws one diagonal of width 1, and would pass with the rule's "and no other" broken. Add a diagonal of width 2 and a horizontal line, smoothed nowhere, and edges of a triangle with no fill, smoothed.
- **C4.** `subPixmapOutlives` would likely pass with the parent freed, since memory nothing reuses still reads. Fill pixmaps of the parent's size with another value before the read.
- **C5, K9.** §11's backends, tested: an `EPX_BACKEND` naming a backend epx lacks, and `open` then faults as on `none`.
- **C7.** `limit` stands beside `byteLimit` and `windowLimit`. Rename it `coordinateLimit` in the three modules.
- **C8.** `ppmEitherWay`'s comment claims a shortcut no test can see. Soften it.
- **K1.** `fadeArea` from a source without alpha, as its page now states, tested from `Rgb` and `Bgr` into each target format.
- **K3.** A checkout's `make release` names its archive 0.2.0 while the pages say 0.3.0. Done by the release, which sets `VERSION`.
- **K13.** `CHANGES.md` holds no note. Done by the release's note.

## K, the cold reader

Tried: make, doc, examples, test (also DISPLAY unset), release, probe, format, clean, run; ERN variants; non-recursive clone; pictures byte-identical to assets (clock aside); examples' error paths; windows by xwd; the archive as a package (unpack/build/run, make/test/install/examples inside). Probes under readers/K/p1..p15, w1..w3, pkg. Not tried: 0.2.0 archive, network, ern < 0.11, framebuffer, close button/resize, whitted 16, races.

Held: fault texts, bounds, clip readers; 17 operations; blend/shadow 65,536 pairs; scroll vs model 25,000; filled triangles 3,000; polygons 3,000; ellipses 1,568; rects, rrects, widths, Antialiased; sub-pixmap in six formats; window faults, close, clip, sub shown.

Defects:

K1. fadeArea from a source without alpha (Rgb, Bgr) blends by fade itself and the target's alpha does not move; page (epx.md:861-872, Format :180) says read with alpha 255. p15/main.ern: target alpha 100 blue 255, source rgb(255,255,0): fade 1: Argb alpha 100 blue 255 / Rgb alpha 100 blue 254; fade 100: Argb alpha 159 red 98 blue 156 / Rgb alpha 100 red 99 blue 155; fade 255: Argb alpha 254 / Rgb alpha 100. Only fadeArea differs. Fix: state it, or follow the rule.

K2. scroll page (epx.md:765-767) "but by a scroll of two amounts neither 0 into a larger target, as the next paragraph says" — next paragraph is backfill; 20,000 random scrolls: nothing outside the common area changed. p12, p3. Fix: drop the clause.

K3. make release in a checkout writes epx-0.2.0.tar.gz (VERSION 0.2.0) while pages say subPixmap since 0.3.0; README:39. Fix: VERSION or README.

K4. a dropped pixmap freed only at its holder's next collection; page (epx.md:25-27) silent; 100 x 16 MiB filled and dropped peaked 1.2 GB RSS, 1,000 3.6 GB, 3,000 1.8 GB (p9 + watchrss.sh). Window page says it of windows. Fix: the window page's sentence in *A pixmap's life*.

K5. README:39 man -M: build/man has no man3/ (build/man/Ernest.Epx.3ern, build/man/epx/Ernest.Epx.Gc.3ern); man -M build/man answers No manual entry. Fix: man -l line for a checkout.

Clarity:

K6. examples/README.md:7 "closes on Enter": the window takes focus; Enter goes in the terminal. Say so.

K7. README:65 make probe opaque: say whom it is for and what a good answer is, or take it out of the user's list.

K8. README:50 private main: quote ern's message.

K9. window page :17-18 EPX_BACKEND's values not named; bogus and none give the same fault. List the names.

K10. README:70 X11 and xcb headers: name the packages.

K11. examples/README.md:19 whitted times one machine's (here 4 samples 3.1 s, 8 11.7 s); only whitted.ern:78 names the laptop. Name the machine.

K12. README:76 names test/ and tools/ the archive lacks; archive's make examples stops with "ern run: erl: no such file or directory, which --libs-dir names". Begin "In the repository"; Makefile refuses in its own words.

K13. CHANGES.md holds no note; the rise from ern 0.5 to 0.12.0 only at README:54.

K14. epx.md:1239 stray line break in drawTriangle.

K15. Wanted: shell line (ern shell --load-path build --libs-dir erl, :load Epx); pages outside a build; what of epx is left out (text, images, events); read of a whole pixmap (4 programs, 39 calls); pixmap made with a color (28 create+fill); context from values in one expression (46 setters); free at a stated time; wait until a show is on screen; window title.

Ernest's:

K16. Down(_, _) refused: "a constructor has exactly one positional field", help "name the fields, Down(x = ..., y = ...)" — names fields that are not there (process, reason, site).

K17. `..` in a pattern: Epx.Color(red = 255, green = 0, ..) "expected a name instead of `..`", [x, ..] "expected a pattern instead of `..`", no help.

K18. ern test printed "Epx.Window example 1: compiled" twice (type Epx.Window in Epx, module Epx.Window).

K19. ern doc --man writes no man3/ for a directory (cause of K5). Ask: a man tree.

K20. NIF-load warning printed twice before one fault; shell needs :load per module; Test.faults passes although the printed cause ends ", the fault of the callee Epx.Window.open:158".

K21. Forms repeated in 1,182 lines: 161 <>, 65 Io.show(, 22 Int.toString( (no interpolation); List.range(0, n - 1) 28; if needs else 8; let _ = 9; Int.toFloat 10.

## C, the code reader


Defects:

C1. src/epx.ern:102-105 cost paragraph: "a triangle with its corners at the coordinates' bounds holds its scheduler for a fifth of a second" — on 1a7089a a filled triangle costs 0 ms; only width-1 edges with no fill traced whole: Solid 1 56/50 ms, Blend 45, Antialiased 92, Solid 2/10 0; line width 1 47 ms; polygon edges 29, filled polygon 0; ellipse/rrect/rect 0. Scale sentence (line 101) holds: 8192->8192 1664 ms, 8192->4096 564 ms. Fix: a line of width 1, and a triangle's or polygon's edges with no fill, are traced whole; tens of ms or no figure. (probes/cost/src/cost.ern)

C2. src/epx.ern:1553-1560 (code 1574-1579) toPpm doc "For a pixmap of another format than Rgb, it holds a copy of the pixels, three bytes each, while it runs" — header <> getPixels holds the pixels twice at peak for every format; other formats add the Rgb pixmap. 4096x4096: file 48 MiB, binaries after 58. Fix: doc says twice, plus the Rgb copy for another format. (probes/ppm)

C3. src/epx/gc.ern:717-756 antialiased test: only a width-1 diagonal; passes if epx smoothed wide or axis lines, or stopped smoothing triangle/polygon edges. Probe: wide diag blended false; triangle/polygon edges blended true; fills false. Fix: add width-2 diagonal and horizontal (no blend), unfilled triangle (blend).

C4. src/epx.ern:1890-1905 subPixmapOutlives would likely pass with the parent freed (freed memory still reads). Fix: after Process.run, create and fill pixmaps of the parent's size with another value before reading.

C5. design §11 (docs/design.md:263) silent on epx app env `backend` (read first, epx_backend.erl:117-122) and an EPX_BACKEND naming no backend -> none (323-326): EPX_BACKEND=x12 gives Fault("epx opened no backend that shows a window"). Fix: one sentence.

C6. Low: a pixmap foreign code made can fault toPpm with "the pixmap's bytes reach 2 GiB" (inRgb's create, epx.ern:1585-1592) for a format below 3 bytes a pixel, and show with "a width or height is beyond 16777216". Fix: known_issues line or §5 sentence.

Clarity:

C7. `limit` (window.ern:384 beside windowLimit 353; epx.ern:1601 beside byteLimit 1605; gc.ern) -> coordinateLimit in all three.

C8. epx.ern:2438-2451 ppmEitherWay comment "from a pixmap in Rgb, whose own bytes it reads" — the test cannot see the shortcut. Fix: soften.

C9. tools/docs.ern:351, 1728, 1737 name "template/log.md": the template's file, nothing here.

Held: 17 Operation formulas; blendArea 255; fadeArea 255 = SrcBlend; copyArea alpha; ellipse/rrect borders; §5 load-path causes; fill comment 356.

Ernest's:

E1 no library-private function (report §4.2): limit x3, extent x3, coordinate x2, channels x2, isByte x2; rawPixelFormat/rawBackend same type. Ask: a declaration the library's modules see and a program does not.

E2 one Erlang function declared again per result type: 10 declarations (gc_set/3 x3, gc_get/2 x3, pixmap_info_/2 x3, window_adjust/2 x2); no tuple reader.

E3 Foreign cannot take a tuple apart; Io.show writes a foreign value as <foreign> (library.md:274); probe/window.ern:86-108 declares is_tuple, tuple_to_list, io_lib:format, characters_to_binary. Ask: Foreign.toTuple / toElements, a text form of a Term.

E4 `<>` on Bytes copies both operands, result ~1.2x while held (3 bytes <> 48 MiB took 57 MiB); no writer takes a list of Bytes (Fs.write takes one Bytes). Ask: state the cost, or a list form for writers.

E5 Foreign.atom("...") at 31 sites (epx 7, gc 17, window 7): no atom literal.

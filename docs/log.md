# Decisions

The dated rationale for the design and the plan, newest last, and what was rejected. Never normative: the design says what the program is, and the plan what is built when. An entry says what was decided, the principle of the report's §0 that decided it, and what would change it.

## Begun from the template

*2026-10-20.* The repository was begun from `ernest-template` at its tag `v0.1.0`, whose `CLAUDE.md` and `tools/docs.ern` are refreshed from there and not edited here. The way of working is the template's; a change to it goes to the template first. The library is the first repository begun from the template, so what the copy teaches about the template goes back to it: the first lesson is that a dependency that is Erlang, epx itself, is not what `make lib` fetches, which the entry below decides.

## epx and tree_db as submodules

*2026-10-20.* epx and tree_db are read-only git submodules under `erl/`, pinned to a commit each, built by their own `make` and linked under `lib/` as `ebin` and `priv`, so that the load path, which `ern run` adds to the host's code path, lets the host find epx's NIF from `priv/` beside `ebin/`. A copy of the trees was rejected: it loses where the code came from and drags epx's C into this repository. A fetch by rebar3 was rejected: epx's build is its own Makefile, its port configuration is rebar2's, its tree_db dependency is unpinned, and rebar3 is not on the machine. Principle 2, one way to bring in Erlang, the host's own, and the template's `lib/` kept as the one place a program loads from. Tried before being written: a pixmap made, filled red and read as `#(255, 255, 0, 0)` from a scratch program. What would change it: a dependency tool of Ernest's, the template's proposal's fourth ask of the language.

## The first cut

*2026-10-20.* The proposal `proposals/pixmap/proposal.md` decided as recommended, each decision at once. The cut stops where the next foreign type begins, the graphics context, so that one module's doc blocks hold it whole: principle 2, one concept, the pixmap, in one module. One `Color` record with alpha, `Int` coordinates and no flags are each one way to say a thing where epx has two or three: principle 2 again, and what would change each is a program that needs the other way, the drawing functions first. A channel outside 0 to 255 faults where epx masks it: principle 1. The PPM writer is the library's, not the example's, since a data format is a library's work; it goes when `epx_image` is shimmed through the Erlang adapter its record needs.

## The first cut built

*2026-10-20.* Built by an agent from the decided proposal, read back whole, and closed with these decisions, each where the proposal was silent or epx was not what it guessed. Tried first, each edge of the proposal's section 4 against the NIF: epx answers opaque black for a read outside the pixmap, clips a write, clamps a channel and does not mask it, and crashes the VM on a sub-pixmap's coordinates, on a scroll past the width and on an unsupported format name, which `epx_bugs.md` records as reports.

`sub` and `scroll` are left out until epx is fixed, since a function that can crash the node is no function: principle 1. A new pixmap is filled with 0, one pass over its pixels, since epx leaves the memory as the host gave it and a program would read what a last run left: principle 1. `putPixels` faults on bytes of the wrong size, where epx writes nothing or reads past them, and an alpha or a fade outside 0 to 255 faults as a channel does, where epx takes anything above as 255: decision 5 of the proposal applied to each, principle 1. An empty `getPixels` answers no bytes without the call, since epx answers its live memory. `getPixel` outside the clip answers opaque black as epx does, documented and not made an `Optional`, since the shim is the host function exactly and the clip is the caller's own setting. The clip is not read by `fill`, `flip`, `copyTo` and `getPixels`, as epx has it, documented.

The five area operations read the source's clip and move the target's corner before the call, since epx cuts the source's rectangle at the clip without moving the target's and the pixels land wrong (`epx_bugs.md` 6). The cost is stated and not hidden: about twice a small area operation, 96 to 253 ms over 200,000 one-pixel copies and 140 to 296 ms over 32 by 32; whether it stays is the plan's milestone 2 decision 1. A test's comment, not a doc block, names the design section it covers, since a doc block puts the test on the module's page: the template's rule changed with it.

## The clip correction dropped

*2026-10-20.* The five area operations call epx's functions exactly, and the correction that read the source's clip and moved the target's corner before each call is gone: a shim is the host function exactly, and what Ernest adds costs a fraction of the host's operation, where the correction cost a call of its own and doubled a small area operation. What epx does with a source rectangle that begins outside the source's clip, cut to the clip and landed as if it were not, is stated in `design.md` §4 and in each operation's doc block, so that a program begins the rectangle within the clip and nothing is hidden: principle 1 satisfied by the sentence rather than by code. `epx_bugs.md` 6 is the report; when epx fixes it, the sentence goes.

## The release review

*2026-10-20.* The release 0.1.0 ran as `release.md` says. A fresh recursive clone built and passed in a minute. Two readers, each a session of its own, a cold one over the README, the examples and the page and a code reader over the module against the design and Appendix E.0's shape rules, handed in thirty-six findings, which `findings.md` held with a verdict each until every line was done, planned or dropped, and then went; their language parts went straight to Ernest's `language_feedback.md` as its 125 to 132.

What the fixes decided. A coordinate is bounded to plus or minus 16,777,216 and a width or height to 16,777,216, and a pixmap's bytes to below 2 GiB, each refused in Ernest before the call with its own cause, since epx turns a coordinate into a float and computes a pixmap's bytes and a pixel's address in 32 bits, which silently lands a far pixel wrong or crashes the node (`epx_bugs.md` 7 and 8): principle 1. A width or height below 0 reads and writes nothing, as §7.4 and the standard library have a count below 0, where epx raised: principle 1 again, the reader who knows `List.take`. tree_db went, since only epx's windows reach it and no pixmap function does: principle 5. What `scale` writes from a clipped source and what a blend writes when its two rectangles overlap in one pixmap are not stated, each said so on the page rather than closed in code, as the clip correction was dropped. A call runs on the host's scheduler until it ends, said on the page as a cost the name does not suggest. The page's wording was put right where the cold reader read it wrong, the Xor arithmetic, the fade at 255, an opaque source one short.

What the review taught the template is `TEMPLATE.md`'s, its `v0.5.0`; a tool that holds a page to its `// =>` examples is wanted and waits there.

*Answered 2026-10-22: the tool is Ernest's `ern test`, which runs a page's examples since 2026-10-21 (*What MVP 3.28 brought*).*

## The ray tracer

*2026-10-20.* The proposal `proposals/raytracer/proposal.md` decided as recommended. The example exists to show a pixmap shared by capture and written by every worker, so the workers write into it and send nothing back: principle 3, the sharing visible in the program's shape. Rows in turn rather than blocks, so that the sphere's slow rows are spread; the worker count on the command line, since Ernest has no function for the host's scheduler count and the count is what shows the speedup; a faulting worker ends the program rather than leaving a half-black picture: principle 1. Depth, size and anti-aliasing fixed in the program, since an example carries no options: principle 5.

## The ray tracer built

*2026-10-20.* Built by an agent from the decided proposal and read back. Two departures, each a line carried to Ernest's `language_feedback.md` as its 133 and 134: §4.8 refuses `fn Vector.*(Vector, Float)`, so scaling is the function `scaled` beside the operators; and `Float.sqrt` and `Float.pow` answer an `Optional` where the argument cannot fail them, so two arms that cannot run fault with their reason. The camera was tuned by eye once, aimed below the ball's center so that the reflection is in the picture. The read-back renamed the limit of rays followed from `depth`, which `trace`'s parameter of the same concept's remainder shadowed, to `rays`: one concept, two names, principle 1. With one worker the trace takes about 0.45 s past the runtime's 0.42 s start, with eight about 0.2 s, the picture byte for byte the same; the proposal's few seconds were pessimistic.

## The second cut

*2026-10-20.* The proposal `proposals/gc/proposal.md` decided as recommended. The context is epx's resource mirrored, changed in place and shared as a pixmap is, since a record converted at each draw would cost ten `gc_set` calls a call or a cache the program cannot see: principles 2 and 3. Ten keys and one `Style` type of five constructors, the flags that would make a style a list left out until a program asks: principle 5. epx's defaults kept and stated rather than the library's own, so that `create` is the shim exactly and a reader knows one set: principle 1. The drawing functions stand in `Epx`, their subject the pixmap, the context second.

## Where the Library Stops

*2026-10-20.* A 2-D library of pixmaps and pixels, and nothing more: the Utah teapot needs a mesh read from a file and a bounding-volume tree, each a library's work by the rules, a textured picture needs `epx_image`'s adapter, and a picture drawn on the screen as it is traced needs epx's windows and events, which were cut out at the first proposal and stay out: principle 2, one job, and principle 5. What a richer picture can be within one program is Whitted's spheres, milestone 5. The progressive render is noted for a windows library, where it would be the first example, since the tracer's workers already write row by row.

## A Window That Shows

*2026-10-20.* *Where the Library Stops* kept every window out; this keeps the half of a window that only shows. A window that shows a pixmap is six foreign functions of the shape `Epx` already has, epx's backend started, a window made and attached, a pixmap attached, drawn into it and synced, and nothing comes back across the boundary where the window is made with no event flag, so the question that kept windows out, an Erlang message shape no Ernest type names, does not arise. What it buys is the picture the library exists to teach: eight workers writing their rows into one pixmap, seen as they write. Receiving from the window stays out, and would stay out even as a later cut, since it is Ernest's question before it is epx's: principle 2, one job, the window shows. Decided with the user.

## The second cut built

*2026-10-20.* Built by an agent from the decided proposal, read back whole, and closed with these departures, each argued here. The context's type is `Epx.Context`, declared in `Epx`, and the setters are `Epx.Gc`'s: a type `Gc` beside a module `Epx.Gc` is refused, since the namespaces coincide (§4.2), `Epx.Gc.Gc` would be named for its module, and a type in `Epx.Gc` that `Epx`'s drawing functions take makes a cycle (§4.1); the drawing functions stay in `Epx`, the pixmap their subject, and `Epx.Gc` keeps its own copies of the width and color checks, a cost carried to Ernest as feedback 135. Five drawing functions, not seven: the rounded rectangle is lopsided and hangs at large sizes and the polygon crashes the node on an empty list and leaves debugging colors in a fill (`epx_bugs.md` 13 and 14), and a function that can crash the node is no function: principle 1, as `sub` and `scroll`. `Style` is `Solid`, `Blend` and `Antialiased`, the fill's an `Optional` with `None` for no fill: `Sum` draws as `Solid` everywhere and `none` is refused for a border, so neither is a way to say anything: principle 2. The background key is out until the text cut, which alone reads it. The border is placed inside, `[solid, inside]`, since epx's default placement moves the whole rectangle a pixel right and down (report 11) and inside is exact: principle 1. An ellipse's width and height are bounded at 131071, where epx's arithmetic overflows (report 12). `drawTriangle` numbers its corners as `drawLine` numbers its ends.

A wide horizontal or vertical line is filled in Ernest through `pixmap_fill_area`, since epx's band writes past the clip and past the pixmap's memory (report 9); it costs about 2.6 times epx's line, 0.17 to 0.45 µs, and a diagonal or one-pixel line costs nothing more. It stands as the plan's milestone 2 decision 8, since the clip correction was dropped for a cost of the same kind, where that one corrected a misplacement and this one prevents a write outside memory. The clock face's hands are triangles, since a wide diagonal line lies beside its line (report 10), and its time is UTC, since the library has no local time.

## The window decided

*2026-10-20.* The proposal `proposals/window/proposal.md` decided as recommended. Four functions and nothing kept in the module, since a window is epx's resource as a pixmap is: principle 5. The word `show` on an example's command line, since the examples already take their arguments there and the PPM stays for `make test`: principle 2, one way. Enter closes, a wait on what it means, since the window takes nothing back. Each ray-tracer worker shows its own row, which is the demonstration, if a draw from any process is taken. No test under `make test`, since a test cannot look at a screen and one that passes without a display would say nothing: principle 3, tried by hand and said so. The experiment in Erlang first, since whether a window without event flags receives any message decides whether the module can exist at all.

## tree_db Returns

*2026-10-21.* The release review dropped tree_db since no pixmap function reaches it, which was right for the pixmaps and wrong for the window: `epx.app` declares tree_db among the applications epx depends on, and `Epx.Window.open` starts epx's application, which the host refuses to start without its declared dependency. So tree_db is a submodule again, built and on the load path at run time, named in `THIRD_PARTY_LICENSES` and the acknowledgments; its repository states no license, which is asked of its author and said in the file meanwhile. A dependency an application declares is needed whether a function reaches it or not: principle 1, the lesson.

## The window built

*2026-10-21.* Built by an agent from the decided proposal after its experiment, read back whole, and closed with five departures. The module is `Epx.Screen` and the type `Epx.Screen.Window`, not `Epx.Window`: shape rule 7 refuses a type named for its module, `Epx.Window.Window`, and §4.2 refuses a type `Window` in `Epx` beside the module `epx/window.ern`, so the module is named for its domain and the type for what it is, as `Tcp.Socket` and `Ets.Table` are: principle 1, the reader predicting `open` to answer a `Window`; the gap is Ernest's feedback 136. `close` hides the window through `window_adjust` rather than `window_detach`, since a draw issued before a detach is processed crashes the node (`epx_bugs.md` 17), and the host's collection detaches it safely later. `open`'s bounds are X's, 32767, and `showArea` cuts at them so that nothing wraps (19, 20); `Rgba` and `Abgr` are refused, since the backend shows their channels misplaced (18). `show` never syncs, since a draw is on the screen without one and `window_sync` answers the maker with a message.

The experiment broke the proposal's premise: epx sends the process that opened a window `{epx_event, Window, close}` when its close button is pressed, whatever the window's flags (16), and the library cannot prevent it. Under Ernest a `receive` whose patterns name constructors leaves it in the mailbox, and one whose pattern is a variable takes it as a message of the mailbox's type, which §8.4 says cannot happen: a defect of Ernest's, carried as its feedback 137. The window stays, with the page saying that a program opens it in a process that receives nothing or whose patterns each name a constructor, as the four examples do; a close button that closes waits on both Ernest and epx. Decided with the user.

## Whitted's spheres decided

*2026-10-21.* The proposal `proposals/whitted/proposal.md` decided as recommended. One `samples` count sets the anti-aliasing, the shadow rays and the glossy rays alike, since the three are one knob, slowness, and three counts would be three ways to say it: principle 2. The seed is the row's and not the worker's, since the rows a worker takes change with the worker count and the picture must not: principle 1, one seed one picture, which the Boing ball's identical pictures already show. The pure half is written again rather than shared, since an example is a file a reader reads alone: principle 3, nothing hidden in another file.

## Cook's Sampling

*2026-10-21.* The proposal as decided drew `m` shadow rays and `k` glossy rays at every hit of every branch, and counted at sixteen samples that is about 127,000 ray operations a pixel, nineteen hours on one worker and four on eight, against the minutes the proposal itself stated. The sampling is Cook's instead: each eye ray draws one shadow point and one scattered reflection, no ray branches, and the averaging is the `n` by `n` eye rays', about 1,850 operations a pixel, seventeen minutes on one worker and four on eight. One count stays, the samples-1 picture stays what it was, and the code loses two loops. Principle 1: a reader who knows distributed ray tracing predicts this, and the proposal's own times meant it. Decided in the session while the user slept, since the change is small and the alternative throws the purpose away; the user amends it on waking if it is wrong.

## Whitted's spheres built

*2026-10-21.* Built by an agent from the decided proposal as *Cook's Sampling* amended it, read back whole. Two departures: the light stands behind the spheres as well as above and to the left, since in front it hid both shadows behind them; and `nearest` wraps each distance in a lambda, since a named constructor is no function value (§5.6). One retune by eye at sixteen samples: the share of light the glass lets through went from 0.6 to 0.35, so that the glass sphere's shadow reads, lighter than the mirror sphere's. The one-sample picture is byte for byte the same under one worker and eight, and so is the two-sample one, which exercises the row's seed.

The times: two seconds on one worker and one sample, five minutes on eight workers and sixteen samples, 2,218 s of CPU, and the one-worker sixteen-sample run not taken, since eight workers used 7.6 cores' worth and one would take over twenty minutes. The proposal's "under a minute on eight" was wrong by the machine: four cores with two threads each give about four and a half times one worker, not eight; the sentence stands corrected here and the proposal's numbers are its record. In the window the sky filled within seconds and the picture then filled downward as one band, the rows of the spheres taking longest, which is the demonstration. What writing it felt against the principles is Ernest's feedback 138, a list mapped with a value threaded through it.

## The window named for itself

*2026-10-22.* Ernest's §4.2 lets the module of a type's name share the type's namespace since 2026-10-21 (Ernest's log, *The Window's Three Asks*), so the departure of *The window built* is undone: the module is `Epx.Window` and the type `Epx.Window`, declared in `Epx` beside `Pixmap` and `Context`, as the proposal asked. Shape rule 7 is kept, since the type is `Epx`'s, named for what it is, and not `Epx.Window.Window`. Inside `epx/window.ern` the type is written `Epx.Window`, the qualified name of the module's own namespace, and the checker resolves it to `Epx`'s type; a plain `Window` there is an unknown type. Principle 2: one name for the thing, in the module's name and the type's.

## What MVP 3.28 brought

*2026-10-22.* Milestone 6, taken the day the user said MVP 3.28 was out: four parts built, and one that waits.

**The answers.** Nineteen foreign functions, not the plan's fourteen, since `Epx.Gc` and `Epx.Window` brought five more, and ten more the same evening, found by the release review's code reader: twenty-nine in all, the ten having their `let _ =` broken onto two lines by the formatter, which a search for the one-line form missed. All are declared `Unit` where they were `Foreign.Term`, and the `let _ =` that dropped each answer goes. epx's NIF answers `ok` from every one of them, read in `epx_nif.c`, and `epx:start/0` ends in a `gen_server` call that answers `ok`. The check Ernest's §8.4 makes of a return declared `Unit` takes `ok` and faults on anything else, so a host function that one day answers otherwise is caught at its line, where the dropped answer hid it: principle 3.

**The fault helper.** `Test.faults` replaces the modules' own `ending`, which spawned, monitored and read the `Down`: twenty-six checks of a cause, in two lists of eleven compared with `List.repeat(Test.Passed, 11)` so that each case stays one, a cause named once where several share it. The two tests that a pixmap and a context are shared across processes read a return, not a fault, which `faults` does not answer, so they keep a `spawnMonitored` and a `receive` of their own and compare the reason with `Returned`. Principle 2: one way to test a fault, the library's.

**The doc examples.** `ern test` runs the pages' fifty-nine `// =>` examples since 2026-10-21, each as a program of its own, and `make test` runs them with the modules' tests. Nothing of this repository's was needed: the tool milestone 2 waited on from the template is Ernest's.

**The row's seed.** Whitted's `renderRow` threads the seed with `List.mapFold`, admitted to E.2 from this library's feedback 138, in place of a fold over a pair and a reverse; the picture is byte for byte the one the fold drew. Principle 1: the reader who knows the type looks for it.

**The Makefile.** Ernest's own libraries stand on every job's load path and `--libs-dir dir` takes the applications under `lib/` since 2026-10-21, so `make lib` links no library of Ernest's, and `--libs-dir lib` replaces the `--load-path` of each Erlang application's `ebin` in `ern test` and `ern run`, in the Makefile and the examples' headers; `ern build` and `ern doc` read no `.beam` and take only each dependency's `build`. The Makefile is the template's, so the template changed first, its commit 2027780, and this copy after. Principle 3, Ernest's own argument for the flag: the command says what runs.

The template was first read to wait for a floor of 0.5, since the development build that carries MVP 3.28 reports `0.4.0-dev`; decided with the user the same day that it does not wait. Its floor stays 0.4, its development build passes the floor's check, and the template needs Ernest's `main` until 0.5.0 is tagged, which `TEMPLATE.md` and both READMEs say. The template's launcher, which had put only each `lib/*/build` on the load path and no `ebin`, takes `--libs-dir` with the same change.

## The proposals' reading

*2026-10-22.* The five proposals are built, each argued by the log entries its row or item names, and the plan alone still cites their directories; the log's mentions are dated history and stay. CLAUDE.md's rule for a built proposal applies, so they go, after a reading with the user of what each holds that no owner has yet: the window's experiment, the tracers' numbers against the log's, any table of other systems. Most is owned already, since the design is normative and the log keeps the reasons, so little is expected to move. Placed in milestone 3b, since the release waits on Ernest 0.5.0 and the readers already run: principle 2, one owner for each fact.

**Read 2026-10-22, with the user.** Three of the five held nothing without an owner: the window's experiment answers each stand in §11 or §12 of the design, its departures in *The window built* and its bugs in `epx_bugs.md`; the two tracers' scenes and processes are their programs, their decisions the log's. The pixmap and the context proposals each held one thing: the list of what epx offers and the cut left, with the reason for each, which a later reader asking why the library has no PNG or no font would find nowhere else. Those two lists are the entry below, and the five directories are gone, the plan's rows and items naming the log alone and milestone 1's section with them.

**The citations first.** The design's section numbers are cited eighty-three times in the three modules, by every test's comment and by doc blocks, and the docs tool reads no `§`, so a section inserted in the middle would leave every citation at the wrong rule with the tests green. Before the reading moves anything, the tool holds the citations both ways, every `design §n` to a section the design has and every section to a test, which CLAUDE.md's *Tests* already asks and nothing tested. The tool is the template's, so it is built there and copied: principle 3, a rule held by a test and not a habit. Built the same day, the template's commit 7d40023 and the copy here: a citation is `design §n` in a comment of a module under `src/`, `test/` or `examples/`, a test's comment the `//` lines directly above its `let`, and the check lists each unknown section and each section no test names on standard error and fails the run; epx's eighty-three citations all name a section, and every section is named.

## The release review of 0.2.0

*2026-10-22.* The second run of `release.md`, while the tag waits for Ernest 0.5.0. A fresh recursive clone passed in 49 s, the NIF built. Two readers, a session each at the stronger effort, given their brief and the files alone: the cold reader read the README and ran every command a user meets, the examples' headers and error paths among them, and handed in twenty-two findings; the code reader read the three modules against the design, §0, E.0 and the style guide and handed in twenty-four. Each stood in `findings.md` with its verdict until the file went, every line fixed, planned or dropped. The window was tried by hand by the user the same day, every example with the word `show`, step 2 of `release.md`.

What the readers found that the rules should have caught. The committed pages were the first cut's, since `release.md` had no `make man` step and the README linked one page of three: step 5 now names it. Ten foreign answers were still dropped after milestone 6 declared nineteen `Unit`: a search for the one-line form, where the formatter had split the rest. The window's §12 refusals had no test by a waiver of the whole section, where a window `window_create/4` makes with no display tests them: §11's waiver is narrowed to what needs a screen. The README named epx where tree_db is needed with it, four times.

Three decisions decided with the user the same day: `rgb` stays beside `Rgb`, since it is the name every reader predicts and its doc sentence tells the two apart, and that there are no callers yet to pay for a rename changes nothing, the rule deciding and not the cost; the third-party file says of tree_db what is true, that the request for a license stands open; and the collage is remade at 681 by 511, with epx's `priv` shipped whole, since its backends read it and its layout is epx's. The close button's message in the opener's mailbox, the code reader's first finding, is milestone 2 item 5 already, and the area functions' cut at the clip was decided dropped in milestone 2 item 1; both stand as they were.

## What epx offers that the library leaves

*2026-10-22.* The two lists the pixmap and the context proposals kept, as they stood when each cut was decided, 2026-10-20, so that the reasons outlive the directories. Nothing of either is planned: the library is done with `sub` and `scroll` (the plan's *Where we are*), and a program that wants one of these asks for it with its program.

**Of epx's pixmap functions**, the first cut took twenty and left: `pixmap_rotate_area`, `pixmap_filter_area`, `pixmap_add_color_area`, `pixmap_scale_area/11` and `pixmap_interp_pixel`, until a program asks; `pixmap_ltm_*`, the transformation matrix; `pixmap_dump`, a debugging print; and `epx_image`, which reads and writes PNG, JPEG, GIF and BMP through an Erlang record no Ernest type describes, so that it needs an Erlang adapter, decided when it is wanted, the PPM writer standing in meanwhile. Of epx's forms: the forty named and string pixel formats, `"a8r8g8b8"` and its kin, beside the six simple ones taken; epx's X11 color names, since a name is a table of its own and `rgb(255, 0, 0)` says the same; the float coordinates and the float alpha and fade, since one way to say a thing; and the flags of every operation, `blend`, `sum`, `aalias`, since each operation is its plain host function and a blend is `blendArea`, the flags coming in with the context.

**Of the graphics context's twenty-one keys**, the second cut took nine and left: the textures, `fill_texture`, `line_texture` and `border_texture`, which take a pixmap and a style of `textured`, until a program asks; the join and cap styles, the dashed line and the line's `nfirst` and `nlast`, and the border's four sides, which are flags on a style and would make `Style` a list, until a program asks; the fader; and the font and the glyph settings with `draw_char`, `draw_string` and `draw_utf8`, which are a cut of their own with `epx_font`. Of the drawing functions: `pixmap_draw_fan`, `pixmap_draw_strip` and `pixmap_draw_triangles`, the batched forms, until a program draws enough triangles to want them; the rounded rectangle and the polygon wait on epx's fixes, milestone 2.

## The reports verified

*2026-10-22.* The twenty-one reports of `epx_bugs.md` were verified against the pinned epx by a session at the stronger effort, each in an Erlang node of its own, the C read where a report names it, before the user carries them to epx's tracker. Eighteen held as written. Four were corrected: 4's unsupported format name parsed as none and is now `r16`, one of seven names that parse and crash; 5 was worse than written, the shortcut handing the wrong pointer for its resource and crashing the VM; 13's hang needs a border and is 12's; and 16 is every backend's choice, not an ordering bug of X11's, so it asks that the flag gate the event or the documentation say it never does. Two were understated and say more now, 1's fix and 14's `||`, and two defects found beside them joined 2 and 3, the scroll with rotate between two pixmaps and in place over padded rows.

The reports keep their numbers, which the design, the plan, the doc blocks and this log cite; the ranking stands in a paragraph at the file's top, by whether a report crashes, draws wrong, misnames an error or asks for a flag's meaning, and the file says which reports split for the tracker. Nothing of the library changes: each report's closing sentence on what the library does around it was true before and is true now.

## The last milestone

*2026-10-23.* Milestone 7, the release 0.3.0 after `sub` and `scroll`, is merged into milestone 2, whose three waiting items it follows: the reports filed, `sub` and `scroll`, and the rounded rectangle, the polygon and the window's three asks, all on epx's fixes. Merging it into 3b was weighed and set aside, since it would make the release 0.2.0, which waits on Ernest 0.5.0 alone, wait on epx's fixes too, which have no date. One milestone for what waits on epx and one for what does not: principle 2, one place for one thing.

The same day the reports were filed with epx, and its author will fix them all, so the milestone's items wait on a release of epx with the fixes and on nothing else.

**The same day, one release.** With every report to be fixed, the wait on epx has an end, which was the one argument against a single release; and a release is milestone 3b's business, not milestone 2's. So there is no 0.3.0: milestone 3b is the release 0.2.0 after Ernest 0.5.0 and epx's fixes both, `sub` and `scroll` in it, the readers run again over what they add, and it is the last. Principle 5 for the plan: one release, where two said nothing more.

## The fixes verified

*2026-10-23.* epx's author fixed the reports in one commit, 23a0ed2, with a regression test of his own for 1 to 15. It does not build where Wayland's libraries are installed, report 22, so the submodule stays at 1377959; the verification ran on a scratch copy built with epx's own `WAYLAND=No`, by the session that verified the reports the day before, each experiment again in a node of its own. Fifteen are fixed, six in part, and every crash and hang of the twenty-one and of the two found beside them is gone; what remains of 7, 8 and 19 lies beyond the library's bounds, 5's live binary the library never calls, and 12's ring is still malformed at its top and bottom where the library draws a bordered ellipse.

Three older defects turned up beside the verification, 23 to 25, at the pinned commit and the new one alike. One contradicted the design: §9 said a line of width 1 draws both its ends, and a diagonal one leaves out its first pixel, which the pinned build shows. §9 says so now, with the report's number, and `drawLine`'s page follows it: a rule the host decides is stated as the host has it, principle 1. The other two were stated already, the even ellipse's extra pixel in §9 and the window's first picture as not stated in §11.

The pin moves when the commit after 23a0ed2 builds plain, and that item checks two things 15 changed: the library sends every style as its atoms and never `[]`, and its readers take the new answers, `none` read back as `[]` and a placement as one atom.

## The release waits on Ernest alone

*2026-10-23.* The one release of *The last milestone* waited on epx's fixes as well as on Ernest 0.5.0, since the fixes had a date; the same day their commit turned out not to build where Wayland's libraries are installed, report 22, and a wait with no date was back. Decided with the user: the release 0.2.0 waits on Ernest 0.5.0 and on nothing of epx's. Where epx's fixed build lands first, the pin moves and 0.2.0 carries milestone 2's rest; where Ernest comes first, 0.2.0 ships on the pin as reviewed, and the rest goes into 0.3.0 after it. The pin never moves to a commit that does not build plain, and the library's `make lib` passes epx's build nothing: a program that needs a flag nobody sees to build is the failure principle 3 guards against.

What epx's fix commit leaves, the ring, the even ellipse, the diagonal's first pixel, the window's first picture and the four beyond the library's bounds, is milestone 9, after 0.2.0: the library states each as epx has it and ships so, and nothing more is asked of epx's author, whose one line for report 22 is asked instead, in a file `epx_asks.md` under `docs/`, the open reports cut from the bug file in the tracker's form for sending, the bug file staying the owner; the file went 2026-10-25, the author having the list and the bug file being the one owner. The release carries what is ready when its gate opens, and waits for nothing that has no date: principle 1 for the plan, the reader predicting a release from its gate.

## The pin moved

*2026-10-23.* epx's author shipped `xdg-shell.xml` the same evening, 02a0eaf, and the submodule moved to it: `make lib` builds it plain, the Wayland backend among it, and the library's suite ran green but for the two tests that held epx's old landing of a cut source rectangle. Every sentence the library wrote around a fixed report was read again, and the design follows epx's fixes where its rule was epx's defect stated: §4's exception for a source rectangle cut by the clip goes, a cut rectangle landing at its place, which was the clip correction of milestone 2's item 1, closed the other way; §9's band of a wide line is epx's own, since epx's band now stays within the clip and is the design's rule exactly, two rows above a line four wide and one below, so `drawLine` calls `pixmap_draw_line/6` alone and the Ernest band of item 6 goes, the plain form being fast enough; §9's border wider than its rectangle writes nothing outside it; §10's bound of an ellipse at 131,071, which held the hang of report 12, goes with the hang; §8's reader of a border's style no longer drops a `center` epx answered beside `inside`; §12 shows `Rgba` and `Abgr`, report 18, and names the new cause of a window with no display, `{no_backend,default}`.

Two choices. `close` stays `window_adjust/2` and does not become `window_detach/1` as item 5 had planned once report 17 was fixed: a `show` after a detach is taken or refused by whether the backend has taken the detach first, which the verification saw both ways, where a `show` after an unmapping draws off the screen every time; principle 1, the same call answering the same way. The bug file keeps only what the pin has not fixed, eight reports with what remains of each, since its own rule says a report stays until a commit the library builds has its fix, and the fixed ones are the log's; the asks file loses 22.

The pixel checks of report 15: the library sends every style as its atoms and `[]` for no fill alone, which epx meant none before and after, and its readers take `[solid, inside]` as one placement; the suite held both. `sub`, `scroll`, the rounded rectangle and the polygon follow as items 3 and 5, each with its edges tried first and the design's sentences before the build.

## The four functions

*2026-10-23.* `sub`, `scroll`, the rounded rectangle and the polygon, milestone 2's items 3 and 5, designed from their edges tried against the pinned epx by the session that verified the reports, each edge in a node of its own, before a line of Ernest. The design states what epx does where it is a rule, and names a report where it is a defect, as it did for the clip until epx fixed it; nine defects came up, `epx_bugs.md` 26 to 34, one of them a crash on a call the library never makes.

Three choices. `scroll`'s vertical amount moves the pixels down, where epx's moves them up: `y` grows downward everywhere else in the library, and a reader who knows that predicts the sign; the library negates it before the call, one of §1's differences closed. What the uncovered part becomes is one type, `Uncovered`, `Wrapped` or `Filled(color)`, in place of epx's boolean and a color it reads under one of the two, which shape rule 9 asks and which keeps the color where it is used. A scroll between two pixmaps by both amounts is stated as not stated, with report 27, rather than refused or done as two scrolls in Ernest: the first would refuse an input epx takes, the second would route around a defect, and the library's rule since the first cut is to state what epx does and wait.

The rounded rectangle's corners are quarter ellipses with radii clamped to half the sides, which epx does and a reader predicts; its border is stated as epx draws it, a row thicker above and below, report 31. The polygon's fill is the even-odd rule with the edges covered, which epx does and which a reader of PostScript or SVG knows as one of the two; its outline is `drawLine`'s lines, the first pixel of a diagonal edge left out as a line's is. A filled polygon's cost is stated, its height in rows whatever the clip, report 30, so that a program that fills a tall polygon knows. Principle 1 decided each: the reader predicts the rule, and where epx departs the design says so.

**Built the same evening**, by a session at the stronger effort from the design, every edge probed again before it was written, 132 tests passing with a display and without. The build found the outline otherwise than §9 had it from `drawLine`: epx orders each edge's ends by `y`, so a diagonal edge leaves out its upper end and not its first point, report 35; an outline is one pixel wide at width 0 as a triangle's edges are; and one point is a line of no length, which a width above 1 widens. §9 says each now, and a radius below 0 is 0 as a width is, which the design had left unsaid and the build met. Vertical sent without its negation failed three tests and an example, so the sign is held.

## The floor is 0.5

*2026-10-25.* Ernest 0.5.0 was tagged this day, and the checkout's `ern` reports `0.5.0-dev`, which the floor 0.4 refused, so the floor moved to 0.5 in the template and here, the first step of the release 0.2.0, and the sentences that said the library needed Ernest's `main` until then went with it. The release's own steps follow at the user's word: a fresh clone and `make release` with a released `ern`, since the Makefile refuses a development build, then the readers over the four functions' pages, the tag and the notes.

## The release 0.2.0

*2026-10-25.* Ernest 0.5.0 was tagged in the morning, and the release ran `release.md` as it stands since the same morning: a fresh clone passed with the released `ern`, installed from Ernest's archive into a scratch prefix, in 15 s; the two readers ran over what changed since the review of 2026-10-22, the code reader at the stronger effort over the diff and the cold reader on a lesser model over the README and the new pages, writing a program of its own with `sub`, `scroll` and `drawPolygon` that the pages got right at first try; and the findings, six and twenty-one, stand in `findings.md` with their verdicts.

Three decisions with the user. `sub` is held back from 0.2.0: epx's `pixmap_flip` and `pixmap_copy_to` take the parent's row length for a sub's width, reports 36 and 37, so a flip of a sub crashed the VM and a copy into one wrote outside it, and no call can tell a sub from a pixmap; a release carries what is ready, and the release does not wait on epx, decided twice before. It returns as `subPixmap`, since `sub` stood beside the constructor `Sub` and shortened epx's name, once epx's two functions take a sub's width, milestone 9, its design in *The four functions* and its code in the history. `Uncovered` is `Backfill`, a noun as the style asks, and `scroll`'s amounts are `right` and `down`, what they move the pixels by, in place of two adjectives. A radius and a scroll's amount past the bound fault with causes of their own, since a reader expects the cause to name what they passed, at the cost of two strings. Principle 1 decided the last two; the first is the plan's own rule.

The design gave two reasons, for `scroll`'s sign and for `close` not detaching, which a design states nowhere; both were here already, in *The four functions* and *The pin moved*, and the design's sentences state the rule alone now.

The round, the checklist's new step, read the diff the review's own fixes wrote, on a lesser model, and found eight: two pages regenerated by the development build, which the released `ern` wrote again; a count of decisions that did not match the sentences; a pronoun without a referent in §11; a doc paragraph left ragged by an edit; two paragraphs and a report's wording; and the submodule's `priv/white.png`, deleted in the checkout since 2026-10-20 and not a build artifact, restored before the archive, which copies `priv` through. Every line of `findings.md` being decided, the file went. The release is the commit the tag `v0.2.0` names, its archive built from a fresh clone of the tag by the released `ern` 0.5.0 on Linux x86-64 and published beside the tag with the notes `release.md` asks for.

## The floor is 0.6

*2026-10-27.* Ernest 0.6.0 was tagged the night of 2026-10-25, and the checkout's `ern` reports `0.6.0-dev`, which the floor 0.5 refused, so the floor moved to 0.6 in the template and here. The release 0.2.0 stands on 0.5 as it was built.

## The floor is 0.8

*2026-11-01.* Ernest's checkout works toward 0.8.0 and writes the pun, `=f` for `f = f`, which 0.7 refuses. The library, the examples and the checker write it now, 31 fields swept by Ernest's tool, so the floor moved to 0.8 in the template and here. The pictures the tracers draw are the same, pixel for pixel. The release 0.2.0 stands on the floor it was built on.

## The floor is 0.9

*2026-11-02.* Ernest's checkout works toward 0.9.0, whose archives, each saying its commit, are what the clean room installs, so the floor moved to 0.9 in the Makefile and the README. Ernest 0.9.0 was published 2026-11-03. The plan went on saying 0.8 until *The release at the launch* corrected it.

*2026-11-05.* The released 0.9.0's `Io.show` writes a constructor outside the prelude with its module's name, Appendix E.1, and 28 of the library's doc examples compared against the old text, so `make test` failed on the floor's own release. The expected lines and the pages say `Epx.Color` and `Epx.Gc.Solid` now, and the code did not change. The first run against the release found it: no `ern` on the floor stood installed here, one being 0.8.0 and one a build of 0.10.0, so 0.9.0 was installed from its archive for the run.

## The release at the launch

*2026-11-05.* Ernest's log, *The Floors and the Releases*, sets the order with the user, and the plan states it. The floor stays 0.9 through Ernest's layout stop, whose changes wait on main with no release here, and through Ernest's 0.10.0. It rises to the launch's minor when the reviews of Ernest's MVP 4.4 begin, and the library then builds against the archive of the commit Ernest's readers read. The release follows Ernest's, in the same week, after ernest-template and before ernest-httpd, and must build on the release the site names, since the site lists the library.

The release does not wait on milestone 9, whose defects wait on epx's own fixes and have no date. This is *The release waits on Ernest alone* again: a release carries what is ready when its gate opens, and waits for nothing that has no date. The plan had said a release after 0.2.0 follows a commit of epx's that moves the pin, citing `release.md`, which never said so. The launch's release is the exception, and the citation went.

## A release's `ern` is the version alone

*2026-11-05.* `make release` refused a version text ending in `-dev` and passed `ern 0.10.0+612faac8`, an archive made from a checkout away from a release's tag, which the report's §11.7 calls no release as well: a version text that is not the version alone. The pattern is `*-dev|*+*` now, the two forms §11.7 names. The Makefile is the template's copy, and the template has the same line; this copy differs from it until the template's fix arrives.

## The flock

*2026-11-06.* `examples/boids.ern` flies 150 boids by separation, alignment and cohesion in one process, a pure `step` from one list to the next, from a fixed seed of `Random`. A process for each boid was left out on principle 5, since a boid waits for nothing. The word `show` animates them at 30 frames a second in two pixmaps shown in turn, each frame's due time counted from the first and the wait a `receive` with `after`.

A step takes about 2.2 ms and drawing a frame 0.2 ms on an i7-8565U, so about 550 boids fit a 33 ms frame before the backend's share, and the headless 200 steps add 0.9 s to `make examples`. With the window's three calls replaced by a log line, the loop held 30.00 frames a second over 300 frames without drift, caught up after a stall of 500 ms, took Enter while always late, and kept its memory flat over 30000 frames.

The due times read `Clock.monotonic`, not `Clock.now`: Appendix E.15 says the host's clock may be set while a program runs, which would freeze the flock or send a burst of frames, and principle 1 has a reader predict the clock that measures elapsed time.

The swap has only been tried at one frame a second, by the clock face. §11 says requests made faster than the backend draws them wait in a queue and that no function waits for it, so the swap keeps a frame whole only while the backend keeps up, and a late frame's catching up is when it protects least. No display server being available to the build, both waited on a screen.

Watched on a screen the same day, 150 boids in a window of 512 by 512 on the user's machine, the animation worked as it should, with no half-done frame or lag to see. So `Epx.Window` gains no wait for the backend and a late frame still catches up: principle 5, since nothing watched asks for either. This is one machine at this load, and no stall was provoked while it was watched; §11's rule stands as stated, and the program's comment states it.

Watched, the flock was right and dull: slow, and settling into one group flying one way, its alignment 0.98 after 50 seconds. So the edges turn a boid back instead of wrapping, which keeps the flocks banking, five leaders wander at the fastest speed with the others chasing any they see, and the speeds went from 1.5 to 3 up to 3 to 8 pixels a step. The leaders' seed is part of the flock, so `step` stays pure and every run on one machine writes the same picture.

Measured over 3000 steps with the window's calls replaced, alignment after step 500 now swings from 0.02 to 0.92 with 3.6 groups on average and no boid off the picture at any step sampled, at 29.99 frames a second. The headless run takes about 1.0 s, up from 0.9 s. Watched on the screen, it is as wanted.

Two things were weighed to make it more striking, since it is an example and its length counts. A hawk was left out on principle 5: it adds code and shows nothing of the library. A trail was kept: `draw` fills the sky and fades the last frame over it, a net ten lines, and it is the one use of `fadeArea` among the examples. A frame's drawing goes from about 0.2 ms to about 0.4 ms, and the headless run from 1.0 s to about 1.45 s. In its last frame about 89% of the pixels are the sky's exact color, so the rounding down leaves no ghost. The trails have been seen in that frame and not yet in motion.

## The test on a clean tree

*2026-11-06.* `make test` failed in a fresh clone. `tools/docs.ern` ran before `make examples`, and the README named the Mandelbrot picture by its path under `build/examples/`, which is not there until the examples have run. A second `make test` fails the same way, since the failed check stops it before the examples; only a tree where `make examples` has already run passes. The sentence dates from 6cff505, 2026-11-02.

The README now writes `build/examples/<program>.ppm`, the form `release.md` already gives the archive, which the tool leaves out. The Makefile's order stays: the Makefile is the template's copy, and moving the examples first would make the documents' check depend on what a run wrote. Principle 5: the sentence was the defect, and one word of a document needs no change to the build.

The same day the template moved the check last, and this copy took the order, so the argument above for keeping it did not stand. A true sentence was refused and the run stopped before it could become true, so the order was a defect as well: principle 1, one command on one tree gives one answer. The check depending on what the run wrote is what holds a full path against what was built. The README keeps the metavariable, which is as true and names every picture.

## The window's reader

*2026-11-06.* `docs/full_review.md` gains W, the window reader, below the template's four. What this library alone has is its window, and §11 says no test opens one, so a reader of code or documents cannot say it keeps §11. `release.md`'s second step tries the examples by hand at a release; this reader goes on to every sentence of §11 and §12 a program can try.

A session has no eyes of its own, and the flock's trial needed the user's on a screen (*The flock*). So the brief says the user looks where the reader cannot, and the list says who looked: principle 3, since a picture nobody saw must not read as a picture that passed. The list names the display server too, since this machine's `DISPLAY` is a Wayland session's, and §11 speaks of an X server.

The file's first words were "Four readers", which no copy that adds a reader can keep true and which a copy may not change. That went to the template as a finding, as the file says of one, and the same day the template's opening stated no count a copy can falsify, and this copy took it.

## The named `ern` for every target

*2026-11-06.* The Makefile takes the template's line that stands the directory of an `ERN` that is a path first on `PATH`, with the README's sentence. Why it exists is the template's, from a program whose tests start `ern` by its name. Nothing here does, so the line changes what this library's own programs run in no case today. It is taken anyway because the Makefile is the template's copy, and a copy that differs by a line it does not need is a difference a reader must explain: principle 1.

## The release cleanup

*2026-11-07.* A session of Ernest's read the four repositories as a stranger reads them before Ernest's launch, and carried each decision here on the user's word (Ernest's log, *The Release Cleanup*). It refreshed `CLAUDE.md`, the Makefile's shared lines and `docs/release.md` from the template, whose commit `44e3637` brought them.

From the template: user-facing text and comments name no milestone, plan item or date; the archive carries the user's documents alone, the README, the license and the third parties', `CHANGES.md`, the design, the pages and the examples, and its checksum stands beside it; a release tag is signed; a defect has an issue form, which sends a security hole to private reporting.

Here: `THIRD_PARTY_LICENSES` says what the archive carries of tree_db, and no longer tells the story of a license asked of its author. The README names the floor the v0.2.0 archive was built on beside its link, since the page's own floor is 0.9, and links Ernest's name to ernest-lang.org. It writes `docs/README.md` as a path and not a link, since the archive no longer carries that file. `CHANGES.md` begins after 0.2.0, the release it holds no section for. `docs/epx_bugs.md` names no reader.

*2026-11-07.* The template's `v0.9.0`: `tools/docs.ern` now holds the comment rule, the rule for what a user reads and `CHANGES.md`'s form, reading lines and words, and `CLAUDE.md`'s row of `CHANGES.md` says so (the template's `TEMPLATE_LOG.md`, *The rules held by the checker*; Ernest's log, *Holding the Release Cleanup*). `CLAUDE.md` and `tools/docs.ern` are refreshed from it, the Makefile's and the README's lines for `make test` say what it checks, and the README's line for `make release` names the checksum the Makefile writes. A release's tag is signed with an SSH key GitHub holds as a signing key, since the pushes go over HTTPS. The check finds nothing here.

*2026-11-07.* The template's `v0.9.1`: `make release` and `make install` carry the files git tracks under `assets/`, since the archived `README.md` shows the collage there and `examples/README.md` each example's picture, which were broken links in the archive (the template's `TEMPLATE_LOG.md`, *The archive carries the pictures*). The Makefile's `DOCS` is refreshed from it. `assets/README.md` names the collage as the repository's social preview too, which the user uploaded.

## The second fixes verified

*2026-11-08.* epx's author fixed the open reports in one commit, `3fdacef`, with a regression test for each, on top of epx's font and window work since the pin, which the library does not call. It builds plain in 20 s and its own suite passes. epx's Makefile chose `WAYLAND=No`, since this machine has neither `pkg-config` nor Wayland's headers, so the Wayland backend is untried here, at the pin and after it alike. The verification ran on a scratch clone, each report's own experiment in a node of its own on the pinned build and the new one; the pinned build showed every defect, 36, 7 and 26 by crashing the VM.

Every report is fixed but half of 33. 5, 7, 8, 12, 19, 23, 25 to 32 and 34 to 37 by their experiments; 24 on X11, seen on the screen twice, a new window's undrawn part white where the pinned build left it black; 38 by reading the code, since a failed allocation cannot be forced: a wrapped scroll in place now takes no memory, or rotates each row in place where its buffer cannot be allocated. 33 refuses an unknown color's name and still clamps a channel outside 0 to 255, which the library refuses before the call.

The ellipse and the rounded rectangle have one new rule, `epx_ellipse.c`'s: a shape is its rectangle with each corner a quarter ellipse of radii at most half the sides, a pixel is within it where its center is, and a border is the shape less the shape inset by the border's width on every side. A model of the rule matched epx pixel for pixel in 42,274 cases, every shape to 12 by 12 with radii and borders to 4, and ellipses past a radius of 65,535; the pinned build differs in 20,561. An ellipse covers its rectangle exactly, one of width or height 1 is a line of pixels where it was nothing, and a ring is the border's width across, not one more.

The library's suite fails 9 tests on the new epx, each a rule the design stated from the old one: the diagonal's first pixel, the polygon's upper end, the ellipse's size and ring, the rounded rectangle's corners, border and radii, and a scroll by 0 and 0 into another pixmap. Of the six examples the clock face alone draws otherwise, part of it its second hand, which reads the time. `getPixels`' guard of an empty rectangle at 0, 0 was written around 5, and the comments of the two bounds, 2 GiB and 16,777,216, cite 7 and 8.

Recommended to the design session that writes §4's and §9's sentences, each weighed there. §9 states epx's new rule, since a reader predicts an ellipse from its rectangle: principle 1. §11 keeps silent on a new window's first picture, since X11 alone was fixed and the library does not choose the backend, and 24 leaves the bug file all the same. 33's clamp stays in the bug file, a wart the library never meets. The 2 GiB bound's reason has weakened, epx now finding a pixel by a `ptrdiff_t` and refusing a row past an `int`: every function is tried on a pixmap above 2 GiB, and the bound goes if each holds, principle 5, since a refusal needs a reason. One item moves the pin with the design's sentences, the tests, the guard, the comments and the bug file, and `subPixmap` returns in the item after it.

## The sentences for 3fdacef

*2026-11-08.* The design session for the pin's move settled the four decisions the plan named and wrote §1's, §4's and §9's sentences; the item that moves the pin builds them. Three probes ran on the scratch build of `3fdacef` first, and each found something the verification had not. A cold reader of the sentences found seven things, each then seen on the build: a thin ellipse does not cover its rectangle, a 2 by 8 drawing 6 of its 8 rows, so the design does not say it does; the half a radius or a border is measured against is exact, 2.5 for 5; the scroll's exception is for two amounts neither 0, since with `down` 0 the horizontal step reads the source; an outline writes a point once at a width of 1 alone, a crossing and a wider edge blending twice; §8's antialiasing is both shapes' and only at a border of 0, each row's end pixels blended by coverage; and `shape` is the glossary's, so the three places that said a border lies within its shape, a rectangle's among them, say within what it borders.

A scroll between two pixmaps by both amounts is fixed for a target no larger than the source alone. The new code shifts the common area vertically and then the whole target horizontally, so a 2 by 2 source into a 4 by 4 target by 1 and 1 moved every row of the target, and a wrap wrapped across the target's whole width. §4 states it as epx has it, `scroll(target, target, right, 0, backfill)` after the vertical shift, since one sentence predicts every pixel, as §9 did for 31 and 35; the bug file takes it as 39.

Every epx function the library calls was tried at the bottom right of a 4096 by 140,000 argb pixmap, 2.29 GB, and of a 4096 by 270,000 one, 4.42 GB, past 2^32. `pixmap_fill_area` crashed the VM above 2 GiB and wrote nothing above 4 GiB: it alone computes its address in an `int`, `epx_pixmap.c`'s `r.xy.y*wb + r.xy.x*psz`, where every other function goes through the `ptrdiff_t` macro. The other 31 steps held at both sizes, a get of the whole 4.4 GB as one binary among them; the bug file takes the fill as 40.

So the bound stays at `create`, where a program meets it once, its reason 40 in place of 7. A refusal needs a reason, principle 5, and this one has an exact one. Dropping the bound would leave a crash visible nowhere, principle 3, or put a refusal in `fillArea` shaped by one line of epx's, which no reader predicts, principle 1. The item that lifts the bound reruns the fill alone: the measurement is done.

The scaler's last rows come out transparent black at a height of 70,000, right at 131,072 and black again at 140,000, a 4 by 4 source scaled into 4096 columns. `epx_pixmap_scale_area` steps its source row by a single-precision increment once per target row, and the error carries the last rows past the source's edge, where the interpolation answers black. Nothing of the bound, and the design states no pixel rule for `scale`; the bug file takes it as 41.

§9 states epx's shape rule, the one the verification modelled, since the departures a reader could not predict are gone and the one thing left unpredictable, which pixels an edge covers, has a rule of three sentences that decided 42,274 cases: principle 1. The polygon's cost sentence goes with 30, the scan now bounded by the clip in `epx_poly.c`, and an outline writes a pixel two edges meet at once, 32, tried with a blended outline on a square, a two-point outline and a lone point.

§11 stays silent on a new window's first picture: the fix was seen on X11 alone, the library chooses no backend, and a sentence from X11 could be wrong on Wayland, which this machine cannot try; principle 5, against a backend distinction for one frame. 33 stays, cut to its clamp, since the file keeps a report until the pinned commit has its fix, and the library's own refusal, §5, never stated epx's.

## The pin at 3fdacef

*2026-11-08.* The item that moved the pin found 9 tests failing where the verification had counted 12, each an old rule, and the count is corrected there. The module page said every drawing function traces its shape whole and a filled polygon scans its height. At the coordinates' bounds the ellipse, the rounded rectangle and the filled polygon now return at once, a triangle takes about a fifth of a second and a line about 0.03 s, and the page says so.

Two things it found are not its own. §9 puts a pixel's center half a pixel right of and below "its `x`, `y`", in the paragraph whose `x`, `y` are the shape's, and a reader may take the one for the other: principle 1. The pages say "the pixel's own coordinates", and the design's sentence waits for a design session, since the design's sentences are its work. `drawLine`'s page lacks §9's sentence on a line whose two ends are one pixel, which the test `onePixelLine` holds; the page takes it in the `subPixmap` item, which writes the pages again.

## The sub-pixmap tried at 3fdacef

*2026-11-08.* Before `subPixmap`'s sentences are written, every epx function the library calls was tried on a sub-pixmap at the pin, each experiment in a node of its own. 137 calls, the scroll's amounts and backfills among them, ran on six subs of parents in `Rgb`, `Argb` and `Bgr` with padded rows: at an edge, as wide as the parent, and the whole of it. In all 822 cases a call on a sub answered and wrote as on a pixmap of its own holding the same pixels, and left the parent outside the sub as it was; 130 of the 137 change pixels, the rest being reads and scrolls that leave them. A sub of a sub, a sub outside its parent, a sub's own clip and a sub whose parent was collected held as the design before the release 0.2.0 had them.

36, 37 and 26 are fixed, each by its own experiment. The flip of a sub swaps the sub's columns alone, and 200 flips of the large one ran. A copy into and out of a sub as wide as its parent writes the sub alone. 200 subs answered `pixmap_info_(Sub, parent)` after their parent's collection. A sub shown in a window on X11 showed its own pixels beside its parent's, in `Rgb`, `Argb`, `Rgba` and `Bgr`, each window captured with `xwd`.

Two pixmaps that share pixels, a sub and its parent or two overlapping subs of one, were tried with each function of two pixmaps, 156 cases, against the same call from a copy of the source taken first. `copyTo` and `copyArea` matched in every case, since epx copies row by row with `memmove`, in the order the two addresses ask. The rest did not: `scroll` differed in 34 of 108, 30 of them `Wrapped`; `scale` in 4 of the 6 pairs; and the four blending functions wherever the target lies after the source in memory.

Recommended to the design session that writes `subPixmap`'s sentences, each weighed there. §4 lets the two rectangles of `copyArea`, and the two pixmaps of `copyTo`, share pixels, and states what `scroll`, `scale` and the four blending functions write where their two pixmaps share pixels as not stated. That is epx's rule, as for the blending functions in one pixmap, and no report. §5 names `epx:pixmap_sub_pixmap/5`'s cause for memory the host cannot allocate, since a context's is named and nothing else faults. §2 drops 26's clause, the fix having taken its reason. §4's sentence on a pixmap's bytes becomes a made pixmap's, since a sub's row is its parent's. And the glossary names the concept `sub-pixmap, parent`, not `sub`, which stood beside the constructor `Sub` as the function did and is an abbreviation `guide/style.md` refuses: principle 1.

## The sentences for subPixmap

*2026-11-08.* `subPixmap`'s sentences are written, §1, §2, §4, §5 and the glossary's, from the design `sub` had before the release 0.2.0 (*The four functions*) and what *The sub-pixmap tried at 3fdacef* found; the item builds them. The probes ran again in this session on the pinned build: 822 of 822 calls on a sub-pixmap as on a pixmap of its own, a sub-pixmap of a sub-pixmap, four empty ones, a sub-pixmap's own clip, 36's flip, 37's copy, 200 sub-pixmaps outliving their parent, and 50 of 156 cases of two pixmaps that share pixels differing from a copy of the source, none of them `copyTo`'s or `copyArea`'s. `epx_copy_area` was read beside them: it copies row by row with `memmove`, from the last row where the target's address is above the source's, so the copy holds for every overlap of one format, which two pixmaps that share pixels always have.

Two decisions on what is stated. §4 lets the two pixmaps of `copyTo` and `copyArea` share pixels, writing as from a copy of the source taken first, and states what `scale`, `scroll` and the four blending functions write there as not stated, as it did for the blending functions' rectangles in one pixmap: a reader predicts a copy to come out whole, principle 1, and what the rest write is the order of two addresses in memory, which no sentence predicts and no report asks epx to change, since a copy taken first is the program's to make. Copying the source first in Ernest would be a second way, principle 5. The old sentence's "must not" had no refusal behind it, and the new one states what is not stated and refuses nothing. §5 names `epx:pixmap_sub_pixmap/5`'s cause, since a sub-pixmap is a record the host allocates and §10 names a context's: principle 3, nothing invisible.

Two names. The glossary names the concept `sub-pixmap, parent`: `sub` stood beside the constructor `Sub` and is an abbreviation `guide/style.md` refuses, principle 1. §9's center is "half a pixel right of and below the pixel's own coordinates", the pages' words, since the paragraph's `x`, `y` are the shape's.

Three sentences followed. §2's "every pixel of a new pixmap is 0" is `create`'s pixmap's, since a sub-pixmap is new and holds its parent's pixels. §4's row and bytes are a pixmap's that is no sub-pixmap, a sub-pixmap's row being its parent's, which keeps the 2 GiB bound true of it. 26's clause, that nothing asks a pixmap for its parent, goes with the report: the table says it by leaving the function out.

A cold reader of the sentences, on the stronger model, found eighteen things, five of them rules a program relies on, and each was checked against epx's code before it was taken. A pixmap's life is one sentence now, "while a process holds it or a sub-pixmap of it lives", in place of a rule and an exception two paragraphs apart; `subPixmap` stands in §4's list of functions that do not read the clip, since epx cuts the rectangle to the parent's extent; a sub-pixmap taken of a sub-pixmap is cut to it and is a sub-pixmap of every pixmap that one is, which is what epx records; a row's bytes are stated once, a sub-pixmap's its parent's, so that the bound on a pixmap's bytes holds of it; and §1's "a new pixmap is filled" is `create`'s. The rest were register: "the first" without an antecedent, "both ways" where a rule was meant, a cite pointing nowhere, `scale`'s "rectangles", three verbs for making a pixmap, and two sentences that restated others and went, `copy` of a sub-pixmap among them.

## The subPixmap built

*2026-11-08.* `subPixmap` is built from the design as *The sentences for subPixmap* left it: `sub`'s code from before the release 0.2.0 under the glossary's name, its tests and its page, and 134 tests pass where 126 did. `sub`'s five tests return under the glossary's names, the copy of a sub-pixmap gone from the first with the design's sentence, and the one of a parent outliving its sub-pixmap holds a sub-pixmap of a sub-pixmap too, since §2 makes that a sub-pixmap of the parent. Two are new: a fill of a sub-pixmap writes its parent as `fillArea` of the rectangle does, in each of the six formats, and `copyTo` and `copyArea` between two pixmaps that share pixels write as from a copy of the source, along a row and down a column either way and between a sub-pixmap and its parent.

The pages say what §4 says of two pixmaps that share pixels, the blending functions' "must not" going as the design's did, and the module's page defines sharing once, where `copy` is. `drawLine`'s page takes §9's sentence on a line whose two ends are one pixel. The function has no `since` line yet: the release writes it with the version, `release.md`'s step 6.

Read back, the design was silent nowhere: a sub-pixmap is a pixmap, and every rule of a pixmap holds of it, `show` and `toPpm` among them, as *The sub-pixmap tried at 3fdacef* found of every function the library calls.

## The feedback checked against 0.10.0

*2026-11-10.* Ernest 0.10.0 answers the one line `language_feedback.md` held, its feedback 236, decided in Ernest's log entry *`Float.atan2` at the Origin*: Appendix E.9 states `0.0` at the origin, the host's answer. Installed from its archive into a directory of its own, the page says so, and `Float.atan2(0.0, 0.0)` answers `0.0` on 0.9.0 as on 0.10.0. §3.1 has no negative zero, so the one origin is the whole case. The line goes.

Until 2026-11-06 a line went from the file when it was carried, so the lines before it had never been checked against a release. An agent checked each against 0.10.0's installation and its probes, and the session read its citations again. 123, 124, 136 and 138 are built, and the library took each in milestone 6. 137 is decided: §8.4 states that a message foreign code sends to a process by its host identity crosses nothing and is not checked, the foreign side's promise (§4.7), a sentence 0.9.0's report already holds. It goes, agreed with: the library is the foreign side here and cannot keep the promise against epx, and §11 says how a program opens a window all the same. *The window built* called it a defect §8.4 said could not happen; the page now says it can.

The page answers none of the rest. For 133, 134 and 135 the report states the rules they were written against, §4.8, E.9 with shape rule 4, and §4.1 and §4.2, and nothing weighing their asks; 125 to 132, the 0.1.0 review's, went straight to Ernest's file and were never held here. Ernest's session gave each verdict with the entry of its log that decides it, each was read against the installation, and each is agreed with. Dropped: 133, `*` of a type by a number, since §4.8 gives an operator member one type for both operands and `2.0 * v` would fail where `v * 2.0` passes (*The Ray Tracer's Two Asks*); 134, since the `None` arm and its `fault` are the program's assertion where it holds, the cost shape rule 4 states (the same entry); 135, since a library is §11's build root and not the language's, and a third visibility would bring it into lookup (*The Window's Three Asks*); 126 and 132, labeled arguments and a named deadline, since a record and a `let` name a value already; 128 and 129, the crossing forms of a constructor and a record, which E.0 decides once and a shim converts (*The Later List Sorted*); and 130, a foreign function whose result depends on a key, which stays two declarations (*What the Feedback Left*).

Built: 127, a module's doc examples run by `ern test`, §11.2, taken in milestone 6; and 131, the source root's default in `ern build --help`. 125, a foreign call at two and a half times the host's, was measured in Ernest (*The Foreign Call Measured*) and is gone: a million calls of `epx:pixmap_put_pixel/4` through a bare `foreign fn` take 52 ms on 0.10.0 and 48 on 0.9.0, where Erlang's own loop takes 51 to 64, and through `Epx.putPixel`, its checks among them, 66 to 80. The file goes, empty.

What is left of 124 is three tests that read a return, not a fault, through a spawn, a monitor and a receive: the two *The fault helper* names, and the one of a parent outliving its sub-pixmap, which *The subPixmap built* added. `Process.run`, new in 0.10.0 (E.21), answers `Right` of the value or `Left` of the reason, and the two in `Epx` written with it pass in a probe. They take it at the floor's rise.

A clone built against 0.10.0, its floor check set to 0.10, builds, lays out and passes every test of the library, and its six examples write their pictures. Only `tools/docs.ern`, the template's, is refused: 0.10.0's `Os.Command` has `environment` and `workingDirectory` beside its fields (E.23). The rise takes it again from the template. Milestone 11 states both.

## The floor is 0.10

*2026-11-10.* The floor rose to 0.10 the day Ernest 0.10.0 was tagged, on the user's word through Ernest's session, and not when the reviews of Ernest's MVP 4.4 begin, as *The release at the launch* planned: the template stands on 0.10 at its tag `v0.10.0`, and a copy takes the template's files whole (Ernest's log, *The Release Review Before 0.10.0*, its last paragraph). The Makefile's floor and the README say 0.10, and `tools/docs.ern` is the template's of `v0.10.0`, which writes `Os.command`; `CLAUDE.md` and `docs/full_review.md` matched the tag already. No other rule of 0.10.0 meets the library, as *The feedback checked against 0.10.0* found.

The three tests that read a return through a spawn, a monitor and a receive take `Process.run` (E.21), comparing its `Right` where they compared the `Down`'s reason with `Returned`; the one of a parent outliving its sub-pixmap gets the sub-pixmaps back as the function's value, in place of a message and a second receive. The comment on `limited` in `examples/boids.ern` cites E.9 for the zero vector. `make test` passes against the 0.10.0 archive's `ern`, 134 tests, in 8 s with the rebuild. The floor rises again to the launch's minor, which milestone 11 keeps.

## One copy of the pages

*2026-11-11.* The template's `2121a30`, sent by its session: the pages are `make doc`'s alone, under `build/`, and `docs/man/` leaves the checkout, since a copy written at the last release showed sessions contracts changed since (the template's `TEMPLATE_LOG.md`, *One copy of the pages*). `make man` goes; `make release` runs `make doc` and mirrors a library's pages into the archive's `docs/man/`, their index its README; `tools/docs.ern` and the template's part of `docs/full_review.md` are the template's again; and `release.md`'s sixth step commits no pages.

Here: the README linked the three pages under `docs/man/`, which a checkout and GitHub no longer hold. It names them as the archive holds them, with no link, and says a checkout has them under `build/` once `make doc` has run, since a link that resolves in the archive and not where most readers open the README surprises (principle 1). The window reader reads `Epx.Window`'s page under `build/`. A dependent's `lib/` holds the pages as 0.2.0's archive did.

## The archive's sources

*2026-11-11.* The template's `20c9b09`, from Ernest's session: `make release` copied `src/` whole, so an untracked file under it, and one git ignores, went into the archive; the sources now go as the documents do, `SOURCES` naming the files git tracks under `src/` in a checkout and every file there in an unpacked archive, through the `tar` that copies `DOCS` (the template's `TEMPLATE_LOG.md`, *The archive's sources*). The Makefile takes the change unchanged.

## The done lines stay

*2026-11-11.* The plan's lines of done items, in milestones 9 and 11, were cut as saying twice what *Where we are* and the log say, and the template was asked to drop the rule that keeps them. The template refused (its `TEMPLATE_LOG.md`, *The done line stays*), and the lines are back. Until a milestone closes, its line is the one place that names the entries arguing its finished items, and the row is written from it: none of milestone 9's four entries names the milestone, and *Where we are* says only that the library is done (principle 2). *Where we are* keeps its new wording, that no more of the library is planned.

## The release read for readiness

*2026-11-11.* The tree read against the template's layout and the release's steps, before the release at Ernest's launch. A fresh clone's `make release` passes in 36 s, and its archive holds what the Makefile names. A program built and run against the unpacked archive, as the README's *Using it* says, draws through `subPixmap`. Five of the six pictures under `assets/` are their programs' output pixel for pixel, and the clock face draws the time it runs.

Three findings. `subPixmap`, the one export since 0.2.0, had no `since`: it says 0.3.0 now, since a release that adds a function raises the minor, and the plan names the release so. The README names its release, its archive's link and that archive's floor, and no step of `release.md` changed them: step 6 does now. tree_db still states no license, its repository last pushed 2024-06-12; the decision of *The release review of 0.2.0* stands, the archive carrying its compiled code with `THIRD_PARTY_LICENSES` saying so. Its author is not asked again, and a dependent begun from the template builds tree_db from its own submodule.

## The template's v0.10.1

*2026-11-11.* The template's files are its `v0.10.1`'s, tagged on `6e18a0c`: the Makefile's shared part, `tools/docs.ern`, `CLAUDE.md` and the template's part of `docs/full_review.md`, read against the tag. Its `2121a30` came in `d59bafb`, its `20c9b09` in `3219654` and its `b60935d` in `70f4654`, and its `6e18a0c` touches only a new copy. A fresh clone's `make release` passed at `70f4654`, its archive's `src/` the three tracked modules alone.

## The targets' block in the README

*2026-11-11.* The README's block of `make` targets takes the template's lines, from Ernest's session, each description after a `#`, as Ernest's own README writes them: a block of commands is shell a reader pastes, and one form across the repositories reads alike (principle 1). The template's lines are the truer ones here too. `make` compiles the Ernest dependencies and then the library, while `make lib` builds epx, and `make test` checks the design's citations, which the old line left out, and named the layout twice. The run, install and uninstall lines stay out, since a library has nothing to run or install.

## The commands held by the checker

*2026-11-11.* `tools/docs.ern` is the template's of `5797262`, ahead of its next tag: in a fenced block but an Ernest one, a command's description stands after `#`, and a line indented under it begins with `#` (the template's `TEMPLATE_LOG.md`, *The commands held by the checker*). The README's `make test` lines are the template's, the last naming the refusal. The check finds nothing here: the README's targets are written so since *The targets' block in the README*, and its two commands of *Using it* and the seven of `examples/README.md` that open a window have no description.

## The template's v0.10.2

*2026-11-13.* `CLAUDE.md` is the template's `v0.10.2`'s, tagged on `5397fae`, but for its title and the sentence under it. Five bullets of *The repository* stand where four did: the session designs, reasons and coordinates on the stronger model, and agents write the code. The two kinds of session and the switch between them go (Ernest's log, *The Session Designs, Agents Build*). The tag's other two commits were here already, its `7767f9b` in `f105b08` and its `5797262` in `e2de309`, and `tools/docs.ern` and the template's part of `docs/full_review.md` equal the tag's. Nothing else here named either kind of session but four entries of this log, which record sessions that were, and stay. Five entries named a model or its effort, which that file gives to the session's memory, and say the stronger effort or a lesser model now.

## The template's v0.10.3

*2026-11-15.* `CLAUDE.md` is the template's `v0.10.3`'s, tagged on `e00e193`, but for its title and the sentence under it. The tag changes that file alone since `v0.10.2`, and this copy had no difference of its own. It brings the rules of 2026-11-14: a no-brainer is stated and made and everything else is discussed first, a round takes a few issues at a time, a build's sentences hold while it runs, and a defense names its attacker (Ernest's log, *In Doubt, Discuss*, *A Few at a Time* and *A Defense Names Its Attacker*).

It brings the cuts of Ernest's reading of the file too. The cold reading of a batch's design sentences goes, a silence of the design is held to what a user meets, and a report names each thing that remains (Ernest's log, *The Rules Read Against Each Other*).

## The template's v0.10.4

*2026-11-15.* `CLAUDE.md` is the template's `v0.10.4`'s, tagged on `2113dd3`, but for its title and the sentence under it, and `docs/agents.md` comes from the tag whole. `CLAUDE.md` is rewritten where a rule could be taken two ways: a gap has one path, the design's silence is answered by a sentence, and "the report" alone is Ernest's (Ernest's log, *The Rules Read for Clarity*).

The agents' rules stand in `docs/agents.md`, which the template now gives: the brief, an agent's report, what is checked before and after, and the models. `docs/full_review.md` takes the template's three sentences that name the page, `docs/release.md` cites it for a reader's model, and `docs/README.md` lists it. This copy had no difference of its own in what it took.

## The template's v0.10.5

*2026-11-15.* `CLAUDE.md` is the template's `v0.10.5`'s, tagged on `66f949d`, but for its title and the sentence under it. The tag changes that file alone since `v0.10.4`, and this copy had no difference of its own. It brings one rule: a private function whose type names no type of the program's own is read against Appendix E.0's admission rules before it is written, and the reading at an item's close searches the Ernest the item wrote for one, by its count (Ernest's log, *A Library's Function in a Program*, *The Sweep's Reading*).

## The template's v0.10.6

*2026-11-15.* `CLAUDE.md` is the template's `v0.10.6`'s, tagged on `755d9ba`, but for its title and the sentence under it. The tag changes that file alone since `v0.10.5`, and this copy had no difference of its own. It brings the search Ernest's own file has, so that the repositories keep the same rules: a form the code repeats at site after site is a gap of Ernest's, a line of `language_feedback.md` with its count, and the reading at an item's close runs two searches, for such a form and for a private function over the library's types alone (Ernest's log, *The Sweep's Reading*).

## The template's v0.10.7

*2026-11-16.* `CLAUDE.md` is the template's `v0.10.7`'s, tagged on `8491145`, but for its title and the sentence under it. The tag changes that file alone since `v0.10.6`, and this copy had no difference of its own. It brings one rule, so that the repositories keep the same rules. A flake is hunted for two hours at most, and the hunt ends at its first sighting. One that does not show is closed as not reproducible. A fix that a probe shows is followed by no hunt, and otherwise the hunt runs to its third sighting, with three times a sighting's runs after the fix (Ernest's log, *Two Hours for a Hunt*).

## The template's v0.10.8

*2026-11-16.* `docs/agents.md` is the template's `v0.10.8`'s, tagged on `859bff5`, and `docs/full_review.md` is too but for the reader W. `docs/release.md` is this copy's own and took the tag's lines by hand, keeping its step for the window tried by hand and what its release step sets beside `VERSION`. Ernest's session wrote all three here.

The review documents were read against the rules (Ernest's log, *The Review Documents Read Against the Rules*). The full review states the clone step and the sorting, which it took from `release.md`. A reader is an agent whose brief stands in place of `CLAUDE.md`. An agent runs a finding's program before it makes the fix. The release names the full review's readers, puts the note before the tag, and leaves the push and the release on GitHub to the user's word.

## The template's v0.10.9

*2026-11-16.* `docs/full_review.md` is the template's `v0.10.9`'s, tagged on `8520ec0`, but for the reader W. The tag changes that file alone since `v0.10.8`, by one clause: a reader's brief says in one line that it stands in place of `CLAUDE.md`, since `CLAUDE.md` says of itself that it overrides and a reader has it in its context (Ernest's log, *The Review Documents Read Against the Rules*). Ernest's session wrote it here.

## The template's v0.10.10

*2026-11-16.* `CLAUDE.md` is the template's `v0.10.10`'s, tagged on `4fbc638`, but for its title and the sentence under it. The tag changes that file alone since `v0.10.9`, and this copy had no difference of its own. It brings one rule, so that the repositories keep the same rules. Hard work is done, and stupid work is not: nothing is left, or recommended left, for its size or its difficulty, and work is left only where it would hold nothing, decide nothing and remove nothing (Ernest's log, *Hard Work and Stupid Work*).

## The front page shows the library

*2026-11-16.* The README's top is put in another order, in the manner Ernest's own took the same day (Ernest's log, *The Front Page in the Announcement's Manner*). Ernest's session wrote it here, on the user's word, while this repository's session was idle.

**Why.** The collage was the page's best showing, and two paragraphs stood before it, the first saying what the library is not. The page showed no line of a program that uses the library.

**What it holds.** One sentence of what the library is, then the collage. Then `subdivide`, quoted from `examples/sierpinski.ern`, as the gasket's whole definition, with two sentences on the pixmap changed in place and the window. Then three lines from a clone to `make examples`.

**What moved, and what stayed.** The sentences on what the window leaves out, on the library being no program, and on the modules and their pages stand below the showing, word for word. *Using it* and everything after it are as they were. The sentence on the archive's floor stays too: the release at Ernest's launch, the plan's milestone 11, ends the difference between it and *Building*'s floor.

**Checked.** A fresh clone from GitHub, with `--recursive`, ran `make examples` under `ern 0.10.0` in 27 seconds and wrote the six pictures. `make test` passed. The quoted lines were compared with the example by a script; the template's next tag has `make test` hold them.

## The template's v0.10.11

*2026-11-16.* `tools/docs.ern` is the template's `v0.10.11`'s, tagged on `1fe427a`. The tag changes that file and the README's form since `v0.10.10`. The tool holds an Ernest block of the README to the program: each part of it, its lines between blank lines, stands as consecutive lines in one tracked module under `src/`, `test/` or `examples/`, once the module's comment lines are taken out, and `make test` refuses a part that stands nowhere. So `subdivide` on the front page cannot drift from `examples/sierpinski.ern`. The README's comment on `make test` names the check. Ernest's session wrote it here (the template's log, *The front page shows the program*).

## The template's v0.10.12

*2026-11-17.* `CLAUDE.md` is the template's `v0.10.12`'s, tagged on `5f109c3`, but for its title and the sentence under it. The tag changes that file alone since `v0.10.11`, and this copy had no difference of its own. It brings one sentence to the rule for a step that looks wrong, so that the repositories keep the same rules. A plan's item and the user's own idea are steps too: before work starts on one, the session says whether it is worth doing, and says no where it is not (Ernest's log, *Twenty-Six Hosts Are the Cost*). Ernest's session wrote it here.

## The template's v0.10.13

*2026-11-17.* `CLAUDE.md` is the template's `v0.10.13`'s, tagged on `b441cb5`, but for its title and the sentence under it. The tag changes that file alone since `v0.10.12`, and this copy had no difference of its own. It adds one clause to the rule for a step that looks wrong, so that the repositories keep the same rules. A suggestion of the session's own is a step too, beside a plan's item and the user's own idea: before work starts on one, the session says whether it is worth doing, and says no where it is not (Ernest's log, *The Session's Own Suggestion*). Ernest's session wrote it here.

## A pixmap across nodes and under load

*2026-11-17.* Ernest's session sent two points for the plan to weigh, from reviews of Ernest and its programs made outside (Ernest's log, *The Outside Reviews Read*): a pixmap captured by an adapted address that crosses nodes, and a pixmap's life under load. Both were run here on `ern 0.10.0` with epx at `3fdacef`, and decided with the user.

The address. An adapted address crosses with its function and what the function captured, and the node that made it keeps no original (report §6.5, §3.11). A program on two nodes made a pixmap that such a function alone held, the address held only by a process on a peer. The peer's send faulted the target with `foreign function epx:pixmap_put_pixel/4 raised error:badarg`; with the pixmap held by a process of its own node too, the same send wrote the pixel. epx reads every pixmap, context and window through one check of the host's resource (`get_res` and `get_object`, `epx_nif.c`), so a freed one is refused and nothing is read through it; `putPixel` alone was run.

So §2's "a process holds it" gains "of its node", the context's and the window's sentences with it, and the fault is stated: principle 1, since a reader may take the peer's process that holds the address to hold the pixmap, and then meets a live address whose function faults. The sentences wait for the floor's rise, milestone 11. The fault's sentence cites §6.5's paragraph on a captured value of a foreign type, which Ernest's next release brings, and no release of the library comes before it. Should Ernest's words change before then, the sentences follow them.

The load. Reading epx found a pixmap's life sound where the library reaches it: epx counts its objects atomically, a sub-pixmap keeps its parent, and a draw waiting in the backend's queue holds its pixmap. What is shared and not guarded is the clip. `epx_pixmap_set_clip` stores it field by field, and a write in another process reads it with no lock.

Three programs showed it. In each, one process set the clip between a last column or pixel and the whole pixmap, and another wrote a pixel neither clip holds, 20,000,000 times each, a run taking about 2 s. On a 64 by 4 `Argb` pixmap a write at `70, 0` landed at `6, 1` in 2 runs of 4; with no second process, and with the clip left at the last column, it did not, in one run each. On a sub-pixmap of the first four rows of a 64 by 8 pixmap, a write at `70, 3` landed in the parent at `6, 4`, below the sub-pixmap, in 4 runs of 4. On a 2048 by 2048 pixmap, a write at `4000, 4000`, 16 MB past its bytes, ended the node with a segmentation fault in 1 run of 4.

The bug file takes it as 42, and §2 and §4 state it as epx has it: principle 1, since §2 promised that sharing costs interleaved pixels and nothing worse, and a reader predicts a write under the old clip or the new. A lock or an owning process in the library was weighed and left out: it would go around epx's defect, and change how every call shares a pixmap to close one function's race, principle 5. No test holds the sentence, since a test of a race passes or fails by the scheduler.

42 is carried to epx's tracker, where *The release waits on Ernest alone* asked nothing more of epx's author. The defects left then and since write wrong pixels or lie beyond the library's bounds, and this one writes the node's memory within them.

The run the review asked for is milestone 12, before 0.3.0. One probe of its kind found 42, so a run over every function that reads a clip, the context's setters and a pixmap shown and dropped would hold or break §2's sentence where no reading has. A run that finds nothing ends the item, its result written here once.

The run's first part is wider than 42's probes. epx reads a source's clip too, where it copies, scales and blends, at four places in `epx_pixmap.c`, and its backend reads one at a `show`; a clip read half set there would read outside the pixmap, which no program here has tried. §4's sentence names a write alone, and follows what the run finds.

## The calls from many processes

*2026-11-17.* Milestone 12's three runs were built and run on `ern 0.10.0` with epx at `3fdacef`: the library's calls from several processes on one pixmap, one context and one window. Each program ran 4 times on the checkout's build and 4 times on a scratch clone whose epx was compiled with gcc's address sanitizer at the pin's `-O3`. valgrind is not installed, so the item's first probe took the sanitizer. The suite passes on that build with no report. The programs were probes and are not kept.

The sanitizer sees a write or a read outside a pixmap's bytes, and reported 42's 2048 by 2048 probe on its first run. It does not see one that lands in another pixel of the same allocation, which a program's own check does: a sub-pixmap within a parent whose other pixels hold a marker.

**The clip.** One process set a clip between two rectangles while another called a function at a place neither holds. On the plain build each function that writes within a clip wrote outside both, the seven drawing functions among them, but `putPixels`, which showed nothing in 4 runs. Under the sanitizer, with the clip set between a 2048 by 2048 pixmap's last pixel and the whole, 12 of them wrote 16 MB past the pixmap, `putPixels` among them. `drawLine`, `drawRoundedRectangle` and `drawPolygon` reported nothing there in 4 runs each, and `scale`'s write could not be run at that size.

A read escapes as a write does. `getPixel` answered a pixel outside the clip, 136,459 times in one run of 10,000,000, and the five area functions read outside a source's clip into the target; under the sanitizer each read past the pixmap. `scale`'s read of its source showed nothing in 4 runs, by a marker that could not have shown what epx's code gives: `epx_interp` bounds a sample by the clip alone, so a clip half set lets it read one pixel or one row past the source. No probe was written for it, since §4's sentence holds `scale` either way.

Two processes that each set the clip once, at once, left a clip that neither had set in 10 rounds of 200,000, and in 14 of a second 200,000: one's corner with the other's size, reaching past the pixmap in 4 and in 10 of them. A fill made afterwards, with no other process running, wrote the parent below the sub-pixmap.

So 42 is one defect with a wider reach than its probes showed, and no new report. §2, §4 and `setClip`'s page name a function where they named a write, and the clip two sets may leave. Principle 1 decides, as it did for 42: a reader who takes a clip for a bound predicts neither a read past it nor a clip nobody set.

**The context.** One process set a key between two values while two others drew with the context, read it or copied it: 30 pairs of a key and a draw that reads it, 4,000,000 draws a run each. The sanitizer reported nothing and nothing faulted. A key is one aligned word, stored and loaded whole, so every getter and every `copy` held a value that was set, and two setters left one of theirs.

What broke is §9's sentence that a key set meanwhile is read before the change or after it. epx's draws read a key more than once. A triangle's and a polygon's edges and a polygon's rows each read anew, so one draw holds both values, in 51 to 99 draws of 100. Three draws put two reads together: a point takes its color from one read of the foreground and its alpha from another, an ellipse with no fill chooses its path on one read of the border's width and draws with a second, and a filled polygon reads the fill's style for each row and writes a row it reads as no fill solid. Each showed in every run on both builds.

This is report 43, and §9 states it as epx has it. A copy of the context taken by each drawing function was weighed and left out, as the lock was for 42: it would go around epx's defect, and add a call and an allocation to every draw, principle 5. 43 writes wrong pixels within its draw and nothing else, so by milestone 9's rule nothing is asked of epx's author for it.

**The window.** The runs with a window used a nested X server, so that nothing opened on the user's screen. A pixmap shown and dropped while its draws waited in the backend's queue held, the queue still 0.6 s deep when the last of 600 was dropped, and so did a sub-pixmap whose parent was dropped, a window dropped or closed with draws waiting, 16,000 shows into a closed window, and eight processes showing one pixmap while another wrote it. The sanitizer reported nothing in any of them.

Two first shows of one pixmap at once did not hold. §12 stated the fault of the one that attaches second, and the run met it 137 to 194 times in 5,000 rounds. The same race ended the node with a segmentation fault in 6 plain runs of 10 and in 4 of 6 under the sanitizer, all on a loaded machine. On a quiet one it ended the node in 6 plain runs of 8, each within a second, so the load is not what makes it. `pixmap_attach` marks the pixmap attached before it queues the attach, the library's `attach` then finds it attached, and its draw reaches the backend first, where `x11_draw` passes `XPutImage` an image that is not there.

This is report 44, and §12 and the pages state it, principle 1: a reader of §12 predicted a fault a monitor can catch, and may meet the node's end. §12's rule already avoids it, one process showing a pixmap before others do. A lock or an owner of the first show in the library was left out as for 42. 44 is carried to epx's tracker with 42, decided with the user: it ends the node within the library's bounds, where the defects not asked for write wrong pixels or lie beyond them.

A `show` against a clip being set drew 48,000,000 rectangles with no report: Xlib cuts the rectangle to the image, and epx cuts the two formats it copies itself, so the read stays within the pixmap. It does leave the clips. With the clip set between columns 0 to 9 and column 100, and a marker in columns 101 to 120, the window held the marker in columns 101 to 109 after 400,000 shows, the new corner with the old width. §11 states both.

Left, each with its reason. A process that waits on a message from epx alone is read as deadlocked (report §8.6); the library has no function that waits on one, so no program meets it through the library. No line of `language_feedback.md` came of the runs. No test holds the new sentences, as none holds 42's: a test of a race passes or fails by the scheduler.

## The reports filed at epx's tracker

*2026-11-17.* The seven reports of `epx_bugs.md` are issues 6 to 12 of epx's repository on GitHub, filed the day milestone 12 closed: 42 and 44, then 40, 39, 41, 43 and 33. They are the first issues there: the reports of October did not go through it.

*The release waits on Ernest alone* asked nothing more of epx's author, and its reason was the release, which waits for nothing that has no date. That stands: no release waits on an issue. What changes is that the author has each report. Milestone 9 closes only as epx fixes them, 39 to 41 were found after the list the author was given, and an issue is a record to take up at will, where a message asks for an answer.

So 43 is filed too, where *The calls from many processes* asked nothing for it.

33 was weighed against: its author has had it since October and left it, the clamp reads as epx's choice, and the library never makes the call. Decided with the user that it is filed all the same, so that the tracker holds the bug file whole and the clamp is a choice on record. Its text says that nothing of the library depends on it.

42 to 44 were seen from Ernest programs through the library, and their issues say so; no Erlang program was written for them.

## The template's v0.10.14

*2026-11-17.* `docs/agents.md` is the template's `v0.10.14`'s, tagged on `7e736ca`. The tag changes that file alone of those a copy takes since `v0.10.13`, and this copy had no difference of its own. It adds one sentence to *The brief*: agents whose work is bound by the processor, a race's probe, a run under a sanitizer or a load test, run one at a time, each its programs one after another.

The rule came of this repository's milestone 12, whose three runs went to three agents side by side and took the machine's load past 200 for about an hour, where one run at a time would have found the same. It went to the template by its issue 2 (the template's log, *Agents bound by the processor run one at a time*). The template left out two parts of the ask, a clause on cores and duration in the first message to the user and a pointer in `CLAUDE.md`, which did not change.

## The template's v0.10.15

*2026-11-17.* `docs/agents.md` is the template's `v0.10.15`'s, tagged on `00aef74`. The tag changes that file alone of those a copy takes since `v0.10.14`, and this copy had no difference of its own. It adds one sentence after `v0.10.14`'s: a session reads the machine's load before it starts an agent bound by the processor, and a load another session makes is said to the user, who says whether the agent waits.

The sentence of `v0.10.14` binds the agents of one session, and the machine is shared by several (the template's log, *The load another session makes*). Milestone 12 met that too: another session's suite ran beside its runs, and took the load to 231 during one of them.

## The template's v0.10.17

*2026-11-17.* `CLAUDE.md` is the template's `v0.10.17`'s, tagged on `8df58f8`, but for its title and the sentence under it. The tags `v0.10.16` and `v0.10.17` change that file alone of those a copy takes since `v0.10.15`, and this copy had no difference of its own. Each adds one rule to *Tests*, taken whole from Ernest's file so that the repositories keep the same rules.

A timing test that fails under another session's load is run again on a quiet machine and not hunted, the load said to the user (the template's log, *A timing test under another session's load*). A long run's first step, a pull or a build, is checked in a call of its own before the run starts (*A long run's first step is checked alone*). The first follows from the day's load: milestone 12's runs and another session's suite loaded each other.

## The template's v0.10.18

*2026-11-17.* `CLAUDE.md` is the template's `v0.10.18`'s, tagged on `ef5e4c4`, but for its title and the sentence under it. The tag changes that file alone of those a copy takes since `v0.10.17`, and this copy had no difference of its own. It rewords the rule of `v0.10.16` in *Tests*, before this copy had pushed the first wording.

The rule now says what a timing test is, one whose failing assertion compares a measured time or a ratio of measured times, and has the failure's text read first: a test whose wait ran out of its deadline is a flake, whatever the load (the template's log, *What a timing test is*). The template asked each repository, and this one agreed. Milestone 12 had shown the same cut: 44's crash was first seen under load alone and crashed on a quiet machine too.

## The suite on the 0.11.0 development archive

*2026-11-17.* The suite was run on Ernest's development archive of 0.11.0, `ern 0.11.0+18f98a7a.dirty`, built that evening, ahead of the floor's rise (milestone 11). The archive was installed as a user installs it, under a scratch prefix, and the suite run in a fresh clone of `24bdaf1` with epx at the pin: `make test ERN=... ERN_VERSION=0.11`.

It passed whole: the layout, 141 passing tests as on `ern 0.10.0`, the examples and the documents. Five of the six examples' pictures are byte for byte those of 0.10.0, and the clock face's differs as it does from run to run, since it draws the time. The pages of `make doc` are those of 0.10.0 but for the line naming the `ern` that made them. So nothing of the library changes with this archive, and the rise is the Makefile's floor and the sentences milestone 11 names.

Two things the archive brings were looked for. `"a" ++ "b"` is refused with the help ``write `<>` to concatenate``, Ernest's 251; the line of `language_feedback.md` stays until a release brings it. The report's §6.5 holds the paragraph on an adapted address held on another node, which milestone 11's sentences cite.

## The front page read against the design

*2026-11-17.* The README's top, reordered by Ernest's session (*The front page shows the library*), was read by this repository's session against the design's §1, §2, §3 and §11 and the glossary, and against the examples and the Makefile.

**What held.** The first sentence is §1's. The quoted `subdivide` is the example's, which `make test` holds, and its calls are §3's and §11's. "Changed in place" is §2, and the order the gasket grows in is §11's, the backend drawing requests in the order it takes them. The design changes nothing.

**What changed.** Five sentences, two of them older than the reordering. "Each a page or two" went: the six programs run from 130 lines to 675. The sentence under the collage says that Whitted's spheres are drawn with sixteen samples there, where `make examples` takes one, since the top then says "to draw all six". The word `show` "shows the picture in a window as well", where it opened a window "while it is drawn": `mandelbrot.ern` and `clock_face.ern` show the picture once drawn. Under `subdivide`, the word `show` is said to be the program's, after its file, since it stood beside `showArea` before the page had introduced it. And the three calls write one pixmap, the glossary's name and the example's own comment, where they wrote one picture.

**What was left.** `subdivide` calls `showArea` once a pixel, 6,561 times, each of which §11 prices at a copy of the whole window and a round trip to the X server. It stays: the call is what makes the gasket grow, and the page teaches it as no pattern.

## The template's v0.10.19

*2026-11-18.* `CLAUDE.md` and `docs/agents.md` are the template's `v0.10.19`'s, tagged on `c2a31b4`, the first but for its title and the sentence under it. The tag changes those two files alone of those a copy takes since `v0.10.18`, and this copy had no difference of its own.

*Done* gains a run of items. Where the plan's next items stand alone, the session takes them one after another, an agent for each, and closes and commits each before the next starts. It stops at the first thing that needs the user, however small: a decision, a surprise, a departure from the brief, a check that fails. Where nothing stops it, it stops after three items, and one report to the user covers the run. `docs/agents.md` says that each item of a run has an agent of its own (the template's log, *A run of items*).

## The template's v0.10.20

*2026-11-19.* `CLAUDE.md` is the template's `v0.10.20`'s, tagged on `ed0716d`, but for its title and the sentence under it. The tag changes that file alone of those a copy takes since `v0.10.19`, and this copy had no difference of its own.

*Before code* gains a rule: an item is read against the items left when it is written. Before an item is written into the plan, moved or changed there, the plan is searched for each section, file and name the item names. Each item left that names the same is read beside it: whether one needs what the other shows, builds or decides, whether both write one sentence, and whether a condition one states of the other can still be met. The item's paragraph names each item it follows, with the reason (the template's log, *An item read against the items left*).

## The template's v0.10.21

*2026-11-19.* `docs/agents.md` is the template's `v0.10.21`'s, tagged on `6396318`. The tag changes that file alone of those a copy takes since `v0.10.20`, and this copy had no difference of its own.

*The brief* gains a sentence. A brief sorts its agent's runs: a race's probe and a run whose time is measured are bound by the processor and run one at a time, and a run that only waits, a test that fails by running out its deadline among them, goes side by side (the template's log, *A brief sorts its runs*).

## The template's v0.10.22

*2026-11-21.* `CLAUDE.md`, `docs/agents.md` and `tools/docs.ern` are the template's `v0.10.22`'s, tagged on `80c34d5`, written here by Ernest's session on the user's word. This copy had no difference of its own in them but the file's title and the sentence under it.

`CLAUDE.md` is cut again, from Ernest's short file: what is the user's, who decides and what the user wants of the program, about 1,500 words where it was 4,900. It keeps facts and the questions asked once before work starts, and drops what is done at every act. A mistake adds no rule to it (the template's log, *The short rules*).

New in it: whether a first user meets an item is asked when the item is written and before it starts; a corner that only a built program meets is a line of `known_issues.md` under `docs/`, begun at its first line, and becomes an item when the user takes it up; what a reading shows to be deterministic is verified once; a question about what Ernest or the code does is the session's own.

`docs/agents.md` says that an agent's report comes back as its answer and that a question is no diagnosis. `docs/full_review.md`, `docs/release.md` and `docs/README.md` name the file's new sections, and a comment of `tools/docs.ern` does. What this repository's own pages and comments cite of the old sections is left to its session.


## The documents' list completed

*2026-11-22.* The repository's files were read for what should not be there before a full review, and none was found. `docs/README.md` says what each document is, and two were missing from it: `CHANGES.md` and `SECURITY.md`. Each gains its line.

## The template's v0.10.23

*2026-11-22.* `docs/agents.md` is the template's `v0.10.23`'s, tagged on `4f94fa6`, and `docs/full_review.md` is too but for the window reader this copy adds. The two pages cited sections of `CLAUDE.md` that the short rules dropped: *The brief* says that where the user has said to go on, each item has an agent of its own, and a reader lists what it reports of Ernest's in place of citing *Defects and gaps*. `CLAUDE.md` and `tools/docs.ern` equal the tag's but for the title and the sentence under it.

The tag fixed three files a copy does not take whole, and two had the same faults here. `.gitignore` ignored `.swp` where it meant `*.swp`, and `docs/README.md` called `proposals/` what is designed, where it is what is designed and not decided. Its line for `CHANGES.md` stood already (*The documents' list completed*).

## The template's v0.10.24

*2026-11-22.* `tools/docs.ern` is the template's `v0.10.24`'s, tagged on `7554df5`, written here by Ernest's session on the user's word. It names the file of a list item's paragraph past the measure that a line at or before the item's indentation ends, where it named none, and its test `readsItems` compares the file beside the line (the template's log, *A long item's file*). Nothing else changes.

## The template's v0.11.0

*2026-11-23.* The floor rises to 0.11, written here by Ernest's session as a change across the repositories. `package.conf` names `ern 0.11.0` and takes the place of the Makefile's `ERN_VERSION` and `version` target; the Makefile, `CLAUDE.md` and `tools/docs.ern` are the template's `v0.11.0`'s (the template's log, *Packages*). epx and tree_db are named from `erl/` by `--libs-dir erl` and no longer linked under `lib/`, and the README says so, its archive's sentence among it. The release's host part, the examples' run lines and `THIRD_PARTY_LICENSES` are this repository's to change.

## The floor is 0.11

*2026-11-23.* Ernest's archive for its full review, `ern 0.11.0+93a13b13`, was installed under a prefix of its own, and `make test` passes on `479b1c6`, the template's `v0.11.0` as Ernest's session wrote it: 142 tests, the six examples and the documents. The rest of the rise is written before ernest-epx's full review begins, so that its readers meet none of what was known: the user's word, 2026-11-23.

The sentences for the report's §6.5 are written as *A pixmap across nodes and under load* decided them. §6.5 now says that what the host holds for a captured value of a foreign type lives only while a process of that node reaches it, and that a foreign function given a value the host holds nothing for does what the host's function does. So §2, §7 and §11 say that a pixmap, a context and a window live while a process of its node holds it. §5 states the fault of a freed pixmap with `putPixel`'s cause, and that only an adapted address's function, run for a message from another node, can be given one, since §3.11 lets no value of a bound type cross but as such a function's capture.

§10 and §12 state the same of a context and a window. The three pages say it in their paragraphs on a value's life.

`"a" ++ "b"` is refused with the help ``write `<>` to concatenate``, Ernest's 251, so the one line of `language_feedback.md` goes.

What the new layout left stale goes with it: the examples' run lines, `examples/README.md` and `assets/README.md` name epx and tree_db by `--libs-dir erl`; `THIRD_PARTY_LICENSES` says the archive's `ebin/` and `priv/` hold them; and the issue template's example is `ern 0.11.0`. Whether the archive carries epx's C compiled or its source is a named decision of milestone 11, taken with the release.

The test of §2's and §5's new sentences is `test/two_nodes.ern`, a program run end to end. `ern test` runs a test as no node, so the test starts both: a bare node b on a port the host picks, and the node a's program, `observed`, run to its end, each from a directory under a temporary directory of the test's own, with b stopped by `ern stop`. On a, each case makes a pixmap and an adapted address whose function writes a pixel of it, and hands the address to a relay on b. While a process of a holds the pixmap, b's send writes the pixel. Once the one holder has ended, its `Down` seen before the send, the target faults with `foreign function epx:pixmap_put_pixel/4 raised error:badarg`. With that holder kept alive the test fails. What writing it met of Ernest's is three lines of `language_feedback.md`.

## The full review

*2026-11-23.* The full review ran at `aeeb37d` by `full_review.md`: the readers K, C, D and W, S left out since nothing reads outside input, and 89 findings. The user sorted them with the session in the second leg, `docs/findings.md` holding each line's verdict until the third leg's fixes closed it. Of the 89, 52 were fixed, 6 more on the user's decisions below, and 7 went with the line they repeat; 5 were dropped; 6 are the template's; and 13 are Ernest's, 5 new lines of `language_feedback.md`, 2 lines it held already, and 6 dropped.

tree_db goes. *tree_db Returns* brought it back because epx's application listed it, and epx's `84af6dc`, 2026-10-23, an ancestor of the pin, lists only `kernel` and `stdlib`: the reason is gone, and the fault the page named never comes (principle 5). `create`'s fill goes too. *The first cut* filled because epx left a new pixmap's memory as the host gave it, and epx allocates with `calloc` since its `23a0ed2`; the fill cost the pixmap's whole size in resident memory and closed no difference.

`open` faults where epx opens the backend `none`, the user's word: a window that shows nothing and says nothing is principle 3's failure, and stating it would only write it down. The library still does not choose the backend (*The sentences for 3fdacef*), so the framebuffer stays as epx has it. A window keeps the size `open` gave it, its size hints fixed as epx's own `epx_askpass` fixes them: a resize left the window white until the next `show`, and a program that reads no event cannot redraw (principle 1). A window has no title, and the page says so; a title the program gives waits for a program that needs one (principle 5).

`toPpm` reads an Rgb pixmap's own bytes: the copy was a third of its peak and bought nothing, `getPixels` reading no clip. The archive's `priv/` carries epx's NIF alone, since it held eight of Microsoft's core fonts that their license lets no one pass on, and the 0.2.0 archive, which holds them, comes off its release the day 0.3.0 is published. The copy of `priv/` is the Makefile's shared part, so the means is the template's, and 0.3.0 waits on it rather than this Makefile parting from the template's (principle 2). `sierpinski.ern` shows its pixmap once: *The front page read against the design* kept a `showArea` a pixel since it made the gasket grow, and W measured the first draw reading the finished pixmap, the 65,536 calls after it changing nothing and holding `close` back by a second.

A filled triangle and a filled polygon leave out pixels their outlines draw, and a flat triangle draws nothing: `epx_bugs.md` 45, which waits for the user's word to be filed, and §9 states the fill as epx draws it. What is the template's stays in `findings.md` for the template, and what is Ernest's is a line of `language_feedback.md` or dropped with its reason, the user's word that no message goes to another repository.

## The library's renames

*2026-11-25.* Ernest's 0.11.0 renames names and answers of its library in its MVP 4.4's full review (Ernest's log, *The Renames of the Library's Names*), and an `ern` built from `0a0a14ea` meets two of them here. `List.span` is `List.splitWhile`: `tools/docs.ern` takes the template's `8f56e88` alone, its eight calls, on the template's word, and the rest of the template's file comes whole from its tag after 0.11.0 is released. `Random.nextFloat` answers the seed first, `#(Seed, Float)`: boids binds the seed first at each draw, and whitted's own functions that carry a seed answer it first too, the order of the library and of boids, their comments naming it first (principle 1, the user's word). The pictures are byte for byte those `93a13b13` wrote, but for the clock face, which draws the time, and Whitted's at four samples, which draws from the seed, runs. The library, `test/`, the design and the pages meet none of the renames.

## The release of 0.11.0

*2026-11-26.* Ernest's 0.11.0 is tagged at `8dedd59f`. Its archive, installed as a user installs it, builds the library, passes its tests and draws the examples' pictures as `0a0a14ea` did, but for the clock face, which draws the time. Four of its changes meet the repository. `--main` takes the function's name alone, so the end-to-end tests name `opened` and `observed`. A `Command`'s `environment` is an `Os.Environment`, and `no_backend` sets its variables over the inherited one with `Os.Inherited`. `ernest.conf` holds no `public-key`, the node's key being `private-key.pem`'s, so `two_nodes` takes b's key from what `ern config --config-dir b` prints; the port is still read from b's `listening on` line and a's entry for b still written with `Json`, and the node's refusal of an `ernest.conf` that others may write does not meet it, since the write keeps the file's mode. A foreign call whose module the load path lacks faults with `no module epx on the load path` in its cause (report §12.3), and design §5 and the module's page say so, the `undef` cause staying where epx's `ebin` is there and its NIF is not.

## The template's tag v0.11.0

*2026-11-27.* The template's `v0.11.0` is tagged at `f9fc250`, after its full review and Ernest's reading (the template's log, *The full review*, *The library's renames*, *The log split by day* and *Ernest agrees*); what this repository took at `0155cf2`, and the `List.span` rename after it, came before the tag. On the user's word, `CLAUDE.md`, `docs/agents.md`, the new `docs/build.md`, `docs/full_review.md`, `docs/release.md`, `tools/docs.ern` and the Makefile below its variables are the tag's, but for what is this repository's own: the title and the sentence under it, the reader W, the window tried by hand, and the release step's clause on what `VERSION` brings with it. `CLAUDE.md` now names the release, the build and the Makefile among the template's files, and a line of `language_feedback.md` goes to Ernest as an issue the session files.

The rest follows from those files. A library's archive carries its module pages under `docs/modules/` and its manual pages under `docs/man/man3/`, so the README says where the pages stand. `tools/docs.ern` refuses a step's number in `CHANGES.md`, so its preface takes the template's. The README's *Building* says the floor as the template does, and `make release`'s refusals; its `test/` names the two modules there. `docs/README.md` lists `build.md`, and the plan's preface and `.gitignore`'s private key are the template's. The plan drops the unpushed commits, pushed on 2026-11-26. `language_feedback.md`'s preface waits, with its lines, for the user to take them up with Ernest.

## The template's tag at f1eb2bd

*2026-11-27.* The template's tag `v0.11.0` moved to `f1eb2bd`, signed, after this repository took `f9fc250` (the template's log, *The launcher and the run*). Its diff over `f9fc250` is taken on the user's word. Between them, `ab5b257` wrote `examples/build` without its slash in `docs/build.md`, which `make test` refuses here, since `examples/` is tracked here and the template has none; `f1eb2bd` writes the slash. `CLAUDE.md` names the launcher among the template's files, which a library lacks, and files a line of `language_feedback.md` by the form of Ernest's tracker that fits it, Defect or Feedback. The Makefile counts `EXAMPLES_MADE`, `RUN_ARGS` and `RUN_NEEDS` among the variables a copy edits: `EXAMPLES_MADE` stays `examples/build`, and the two others stay empty, since a library has nothing to run. `docs/build.md` says so. Nothing else of the repository changes.

## The template's findings filed

*2026-11-27.* On the user's word, `findings.md`'s lines for the template were read against its tag as taken here, `f1eb2bd`, and only what still stood was filed. C16, D5, D8 and D17 are fixed there: `tools/docs.ern` holds no `isNumber` and no `== false`, a reader hands its list back as its answer, `full_review.md` names the `ern` of the release `package.conf` names, and `CLAUDE.md` lists the Makefile, `full_review.md` pointing at that list. D15 is settled: the checker no longer cites `CLAUDE.md`'s *Writing*, and in a copy the checker owns the rules it enforces. K5 with D2 is settled by the narrower promise, the README's sentence that an `ern` before 0.11.0 stops `make` at `ern unpack`. D1's means stands and is ernest-template#5, filed by the Defect form with what a local `make release` put under `priv/`. A second issue, ernest-template#6, asks that the template's `make test` meet a path a copy's would refuse, as `ab5b257`'s `examples/build` was (*The template's tag at f1eb2bd*).

## The template's v0.11.1

*2026-11-27.* The template's `v0.11.1`, tagged at `c2226e4`, closes ernest-template#5 and #6 (the template's log, its entries of this day from *The index a paragraph a day* on), and is taken over `f1eb2bd` on the user's word. `tools/docs.ern`, `docs/agents.md` and `docs/build.md` are the tag's, and `docs/full_review.md` and the Makefile below its variables too, but for W and this repository's variables. `ERL_PRIV` names what of epx's `priv/` the archive carries, and is `epx_nif.so`, so the archive's `priv/` holds the NIF alone and none of Microsoft's fonts, as *The full review* decided; a trial's `make release` showed it, the archive less than half its size. `.gitignore` takes `stage/`, where `make release` now stages. `make test` now builds a dependent of the library, and the README says so; `make doc` writes under `build/doc/` and `build/man/`, and the README says that too, and names the NIF the archive carries. `findings.md` drops D1's means, done, and the plan names `ERL_PRIV`. `known_issues.md` begins with the template's line on how the checker reads Markdown, a copy carrying the checker, pointing at Ernest's feedback 320, which holds the template's ask, since `language_feedback.md` here has no such line. The template's second line, on what its own `make test` passes and a copy refuses, is the template's alone, and is not taken.

## The feedback closed with Ernest

*2026-11-27.* On the user's word, the eight lines carried to Ernest's session by message on 2026-11-26 close by message, as its answers of that day give them. Ernest's 0.11.0 fixes two, checked on the released archive: report §6.5 reads "where the host keeps it only while a process of that node reaches it", and a build without the load path says `no module Epx under the source root or on the load path`. A function in `Fs` that removes a tree is not taken, by Appendix E.0's rule 3 and what a removal does with links, so `removedTree` stays. `--peer-dir` still lists no node on port 0, since Ernest's own tests pick a port, try to listen on it, close it and give it to `--listen`; whether `test/two_nodes.ern` takes that way is the user's. `Optional.forEach` is not taken, by rules 2 and 4, nor a foreign application's info reports, the library faulting there itself (design §11). The `..` message is not taken, and the near names are Ernest's feedback 289, to which the line narrows. A check of what foreign code sends unchecked is not taken: epx sends the opener `{epx_event, W, close}` from `rawAttach`, declared without `receiving`, which report §4.7 does not allow, a defect of this library's that the user decides next.

## The undef cause filed with Ernest

*2026-11-27.* On the user's word, a new line goes to Ernest as its issue 1, by the Feedback form. Where epx's `ebin` stands on the load path and its NIF does not, `ern 0.11.0` faults a foreign call with `raised error:undef`, and why the module did not load stands only in the host's warning reports. Report §12.3 names a cause for a module the load path lacks and for one that does not export the function, and is silent on one that is there and does not load (principle 3). Design §5 says both causes meanwhile, and `language_feedback.md`'s line points at the issue until it closes.

## The window made in a process of its own

*2026-11-28.* Ernest's answer to the eighth feedback line showed a defect of the library's: epx sends `{epx_event, W, close}` to the process that made the window, and `rawCreate` and `rawAttach` are declared without `receiving`, which report §4.7 reads as a promise to deliver nothing into the caller's mailbox. No `receiving` could be honest, since the message is of no Ernest type, and design §11's rule that a program open a window only in a process that receives nothing, or by constructor, was a narrower promise the library could not keep for a first user, who meets it at the close button. The user chose to fix it at once. epx's NIF records the window's maker as its owner in `window_create` (`epx_nif.c:7353`), sends each event and a sync's answer to that owner (`:6988`, `:7101`), and watches no process. A probe on the desktop's display made one window in the caller, whose mailbox took `{epx_event, W, synced}` after `window_sync`, and one in a process that had ended, whose maker's mailbox took nothing in two seconds while the window lived on. So `open` makes the window in a process of the library's own that ends once it answers, and waits by `Address.callForever`, whose answer never reaches the caller's mailbox and which carries a fault's cause unchanged (report §6.6), so that §12's faults keep their text. A process the library keeps for each window was weighed and left: it holds memory for the window's life to drop what nothing reads (principle 3; *Lean*). Design §11 says so, and the rule on a program's `receive` goes, with the page's paragraph that stated it; the examples' comments, that the close button does nothing, stand. The opener receives the one request of `OpenerMsg = Open(Reply(Epx.Window))`, answers it with the window it makes and ends; a probe on the display, a sync after `show`, found nothing in the caller's mailbox in two seconds where a window made in the caller took `{epx_event, W, synced}`. Both of §12's causes reach `open` unchanged, and standard error now carries the opener's fault before the caller's, which names the opener as its callee: §12 and the page say so, since a first user meets it. No test holds the rule, since `open` answers a window only on a backend that shows one and no test opens such a window.

## The port the host picks, kept

*2026-11-28.* Ernest's way of giving two nodes a port, a port read from a listener on port 0 that is then closed and given to `--listen`, so that `ern config --peer-dir` lists the node, is not taken by `test/two_nodes.ern`, on the user's word. Between the close and the node's listen another program can take the port, a second `make test` among them, and the test would then fail for no fault of the library's. The test keeps b on the port the host picks and a's entry for b written with `Json`: sound first, then the simplest thing that holds it.

## Ernest's 0.11.1 at the launch

*2026-11-28.* Milestone 11 named no release of Ernest's, and its order begins at Ernest's tag, so with 0.11.0 published on 2026-11-26 a reader of the plan predicted 0.3.0 that week (principle 1). On the user's word, Ernest's release at the launch is 0.11.1, its last before the launch: the template, this library and ernest-httpd follow its tag, and 0.11.0 is not that release. 0.11.1 is of the minor Ernest's reviews read, so the floor stays 0.11 (*The floor is 0.11*). Ernest naming another release as its last before the launch would change it.

## The findings closed

*2026-11-28.* On the user's word, W's screen checks of *The full review* join the release's step 2, the window tried by hand, so that 0.3.0's round runs them where it runs the examples, and they stand in no file that waits on a review (principle 3). W's question of what reached the screen when it opened the framebuffer becomes a run on the framebuffer. `icon.png` is the library's icon on Ernest's site, which shows it where it lists projects written in Ernest, and `assets/README.md` says so, closing D32's last part. `findings.md` held these two lines alone and goes, so that the release's readers can run (`full_review.md`). A check of the step that a test of `make test` came to hold would leave the step.

## Ernest's 0.12.0 at the launch

*2026-11-28.* Ernest's release at the launch is 0.12.0, and there is no 0.11.1, on the user's word, which Ernest's session carried the same day: Ernest's `VERSION` on its `main` names 0.12.0 already. This replaces *Ernest's 0.11.1 at the launch*. 0.12 is a new minor, so the floor rises to it, as *The release at the launch* has it rise to the launch's minor, so that a user who installs the launch's Ernest finds the library builds there (principle 1). The library builds against the candidate archive Ernest's session gives, with its commit, and the commit that raises the floor is pushed once 0.12.0 is published (CLAUDE.md, *The work*). Ernest's issue 1 ships in 0.12.0, and its line of `language_feedback.md` is checked against that archive. The release's readers run after the rise, since a new minor may change what they read. Ernest naming another release for the launch would change it.

## The window's probe kept

*2026-11-28.* On the user's word, the probe of *The window made in a process of its own* is kept, as `probe/window.ern`, which `make probe`, a target of this library's own, builds against the library and runs on a display. No step by hand tells the two `open`s apart: with the old one the close button's message sat unread in the program's mailbox and nothing on the screen differed (principle 3). It runs before a release and at each move of epx's pin, since the rule rests on epx sending a window's messages to its maker. `examples/` was weighed and left, its programs being a user's and each run by `make examples`; so was `test/`, which holds the modules of tests `make test` runs, and which needs no display.

The probe opens window A by `open`, makes window B in its own process, asks epx for a sync of A and then of B, and passes where the first message to reach it is B's `synced`. epx's backend takes both syncs on one queue and answers them from one thread in the order it took them, each to the window's maker (`epx_nif.c` at the pin, 3635-3652, 1105-1113, 7087-7101, 7353), so where B's answer comes first nothing of A's is coming, and the probe waits on that and not on a fixed time; 10 seconds bound a hang. That one thread's messages to one process arrive in the order sent is OTP 29's implementation, its `enif_send` from a thread of no process carrying the one sender `undefined`, and not a promise of its documentation, which names only entities. A copy that makes A in its own process fails with `window A's synced reached the probe before window B's synced`. A test `make test` could run without a display would replace it, and an order the host stops keeping would end it.

## The NIF compiled

*2026-11-28.* On the user's word, the archive carries epx's NIF compiled on the machine that made the archive, and not epx's C source with a target that compiles it where the archive is unpacked, which milestone 11 held as a named decision. `ERL_PRIV = epx_nif.so` carries the compiled NIF already (*The template's v0.11.1*), and the README says the archive is built on Linux x86-64 with the NIF compiled there. Compiling where the archive is unpacked would ask a C compiler and the X11 and xcb headers of every user, and a target the template has not, for no user who has asked for it (principle 5). A clone's `make lib` compiles the NIF where the clone is. A first user whose machine the archive's NIF does not load on would change it.

## Pull requests for epx

*2026-11-28.* epx's author asked, through the user, for a pull request in place of an issue. On the user's word, each defect of `epx_bugs.md` left goes to epx as a pull request of ours: 45 first, in place of its issue, then those of issues 6 to 12 one at a time. epx's author has given the library its fixes, and a pull request gives back. No principle of §0 decides it: CLAUDE.md's *Nothing routes around a defect* has a defect fixed where it is, and this puts our hands to it. The work stands in a clone of epx outside this repository, on a branch of a fork under the user's account, and `erl/epx` stays at its pin; the fork, each push and each pull request wait on the user's word. The design changes as milestone 9 says once the pin moves to a commit that holds a fix, and not when its pull request opens. 42, 43 and 44 ask how epx locks what several processes share, which is the author's to design, so each of theirs begins with his view.

45's is epx's pull request 13, opened the same day on the user's word from the fork `joagre/epx`, its branch `fill-covers-edges` one commit over epx's `master` at `339671a`. A filled triangle is, on each row, every pixel from the leftmost to the rightmost of those its edges draw with no fill, and a filled polygon its even-odd interior joined with its edges' pixels, each pixel written once: the rectangle, the ellipse and the rounded rectangle already cover their border with their fill. Of the 2000 random triangles and 2000 four-point polygons, none leaves out a pixel of its edges, where 1109 and 295 did, and five regression cases of epx's own fail before it and pass after. The pull request names what epx's author weighs: two filled triangles that share an edge both write it, and the pixels the old fill wrote outside its outline are gone.

39's is epx's pull request 14, opened the same day on the user's word from the branch `scroll-common-area`, one commit over `339671a`, and it fixes issue 9. A scroll by both amounts now takes its horizontal step within the common area, as its vertical one did. A model of that rule matches it in 100,000 seeded random cases, where 41,866 differed before, each a scroll of two pixmaps by both amounts into a larger target, and no case right before changed; three regression cases of epx's fail before it and pass after.

41's is epx's pull request 15, opened the same day from the branch `scale-row-index`, and it fixes issue 10. Its report had the count wrong: a 4 by 4 pixmap scaled to a height of 70,000 ends in 49 transparent rows, not two, and to 140,000 in 153, at any width, the count having read only the last two rows; `epx_bugs.md` now says so, and the pull request too. Its first commit computes each row's and column's source coordinate from its index, which fixes every target to about 11 million rows or columns. Its second clamps only the samples that float rounding would carry past the source's edge beyond that, since the library lets a pixmap be 16,777,216 high (§5), and changes no pixel the first writes, the 3000 random scales byte for byte; the two are apart so that epx's author may take the first alone. Building it found 46: `epx_interp` gives `bilinear` the pixel to the right where it weighs the one below, so a sample 0.9 of the way down answers what 0.9 of the way right should. It has no issue, and its pull request follows in the order milestone 9 keeps.

46's is epx's pull request 16, opened the same day on the user's word from the branch `interp-weights`. Its first commit weighs each neighbor by its own position. Its second mends the edge path, where a pixel outside the clip took the value of the wrong neighbor, past the bottom edge the one to its right, which the report now says too; the two are apart so that epx's author may take the first alone. A reference interpolation with clamp to edge agrees with it at 100,000 random samples, where before a third of them differed. Every scale that is not 1:1 or a halving changes its pixels, and the library states no pixel rule for `scale` (§4), so nothing of the design changes until the pin moves. Building it found, by reading, that `pixmap_shrink_x2` reads a row and a column past an area of odd size; it becomes a report once a run shows it.

47 is found the same day, building 46's pull request, and goes on the list: `pixmap_shrink_x2`, the halving a scale runs on a copy of its source while both factors are 2 or more, reads the row past an odd height and the pixel past each row of an odd width. A green 12 by 9 pixmap scaled to 4 by 4 shows it, two pixels of its last row not green and one of them changing from run to run, read from beyond the copy's allocation. Its pull request is one of ours with no issue, as 46's is.

## 40 left to the library's bound

*2026-11-28.* epx's author holds the pixmaps past 2 GB and 4 GB of issue 8, 40, a corner not worth a fix, and on the user's word it goes to epx as no pull request; its agent was stopped before it wrote anything. Least surprise (§0's first principle) decides: the library already bounds a pixmap's bytes below 2 GiB because of 40 (§4), so a program that asks for more meets `create`'s fault with its reason and never epx's crash, and the narrower promise holds with nothing of epx's. Report 40 stays in `epx_bugs.md`, since the bound cites it, and issue 8 is its author's to close. A fix of epx's would lift the bound, and a program that needs a pixmap of 2 GiB would reopen it.

## The corners left

*2026-11-28.* On the user's word, the session weighs each defect left by the measure epx's author gave of 40, and two more go as no pull request. 43, a draw that reads a key of its context twice while another process sets it, touches nothing outside the pixmap, and §9 already says that one draw may hold both values. 33, epx's clamp of a channel outside 0 to 255, is met on no call the library makes, since §10 faults first. Least surprise (§0's first principle) decides each: what the library states is all a program meets. 42 and 44 stay, since each touches memory outside a pixmap or takes the node down within the library's bounds, and so does 47, which reads past a pixmap's copy on one ordinary `scale`. The second commit of pull request 15, for targets past about 11 million rows, stays as offered, apart for epx's author to drop. Issues 11 and 12 are his to close. A program that meets one would reopen it.

47's is epx's pull request 17, opened the same day on the user's word from the branch `shrink-odd-area`, one commit over `339671a`. The halving read past its area, and each halving rounded the area down, so that a second one left the samples a pixel of the level before; now it reads within the area, an odd last row or column taking itself for the one past it, and the area rounds up. Under the address sanitizer the 12 by 9 scale overflows the copy before and reports nothing after, and a source of one color scales to that color at every one of 160,000 sizes on the shrink path. It conflicts with 15 on the two lines of the halving, and keeping both sides merges them, which the pull request says. An area with a source offset scales wrong on every path, which the library's `scale` never asks for, so it is a corner and no report.

## 42 and 44

*2026-11-28.* Of the defects left, 42 and 44 had no pull request, held for epx's author's view on locking, which no document said and no one had asked. On the user's word, 44's goes now: `pixmap_attach` marks a pixmap attached before it queues the attach, so another process's draw may reach the backend first, and a fix that orders the two, or a draw that skips a pixmap with no image yet, needs no lock. 42's waits on its author's word, which the user asks: the clip is four fields set with no lock, and how a pixmap is guarded against a set from another process is his design's to choose. Least surprise (§0's first principle) keeps both: each touches memory outside a pixmap or ends the node within the library's bounds (§4, §11, §12). His answer would change 42's.

On the user's word the question goes to epx's issue 6 as a comment, the same day: a lock per pixmap in the NIF, each call copying the clip once under a lock, or none, with the rule the library states today (§4), that a pixmap's clip is not set while another process uses it.

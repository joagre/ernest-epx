# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), whose entries a parenthesis names in italics, and how the program is arranged to [`design.md`](design.md).

Each milestone to come says what is left, what is decided and what is done, each with its date; the finished ones end the page in a table. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

The library is done: a 2-D library of pixmaps, pixels and the drawing functions, with its six examples, and no more of it is planned. Its last release is 0.4.0, 2026-12-06, and the full review is done. The floor is 0.13, on Ernest's 0.13.0, and epx is pinned at `1a7089a`.

What is left: the end of the release 0.4.0, milestone 13, and 42, the one defect epx has not fixed, milestone 9, which waits on epx's author.

## Milestone 13: the release on the day of Ernest's 0.13.0

**Left.**

- The release 0.4.0's round, its tag and its archive, as `docs/release.md` runs them, and on the user's word the push and the release on GitHub. 2026-12-02 (*The floor is 0.13*).

**Decided.**

- A release the day Ernest publishes 0.13.0, on the user's word, since the library's first user is told that day to type `make install` in it: Ernest's 0.13.0 first, then the template's tag, then this release. 2026-12-02 (*The floor is 0.13*).
- The floor is 0.13, and the sources are written with string interpolation and `errorText`, by 0.13.0's style guide. 2026-12-01 (*The floor is 0.13*).

**Done.**

- 2026-12-01: the floor 0.13 and the rewrite committed, `make test` passing on Ernest's candidates, and Ernest's 33 and 34 filed, 33 taken and 34 not (*The floor is 0.13*).
- 2026-12-02: the published 0.3.0 built and run as a dependency on a candidate of 0.13.0 (*The floor is 0.13*).
- 2026-12-06: Ernest's 0.13.0 published, `make test` passing on its archive, and `language_feedback.md` gone, each of its lines, Ernest's 14 to 19 and 33, answered by the release and seen on its installation (*The floor is 0.13*). The commits that raise the floor pushed, on the user's word, and the template's `v0.13.0` and `v0.13.1` taken, which give a library's `make install` and `make uninstall` by `ern install` and `ern uninstall` (*The template's v0.13.0 and v0.13.1*), its `v0.13.2`, by which a library's `make release` works on 0.13.0 (*The template's v0.13.2*), its `v0.13.3`, the README's paragraph on installing where only root may write (*The template's v0.13.3*), and its `v0.13.4`, that paragraph made to promise only what holds (*The template's v0.13.4*).
- 2026-12-06: the probe writes a term by `Io.show`, and its two foreign functions that wrote one, `io_lib:format/2` and `unicode:characters_to_binary/1`, gone; the two that take a tuple apart stay, since Ernest's 14 takes no tuple reader (*The floor is 0.13*).
- 2026-12-06: the release review of 0.4.0 at `7e1ff80`, K and C, and its findings worked on the user's word: eight fixed by a sentence, §2 and §9 among them, two to the template as its 27 and 28, and two to Ernest as its 61 and 62 (*The release review of 0.4.0*).

## Milestone 9: what epx has not fixed, after 0.2.0

**Left.** 42, whose fix waits on epx's author's word on how a pixmap's clip is guarded against a set from another process, a lock of the NIF's for each pixmap or another way, which epx's issue 6 asks him. 2026-11-28 (*42 and 44*).

**Decided.**

- Each defect of `epx_bugs.md` left goes as a commit of epx's that fixes it, and the pin moves; a fix that changes what the design states changes the design first, then the page and the test. No release waits on one. 2026-10-23 (*The release waits on Ernest alone*).
- A fix of 42 changes §2, §4 and §11 first. 2026-11-17 (*A pixmap across nodes and under load*, *The calls from many processes*, *The reports filed at epx's tracker*).
- Each defect goes to epx as a pull request of ours, built in a clone of epx outside this repository, one at a time, each on the user's word, as are the fork, each push and each pull request; 42's, for epx's issue 6, is the one left. 2026-11-28 (*Pull requests for epx*).
- A commit of epx's that moves the pin is followed by a release, and each move of the pin runs `make probe` on a display (design §11). 2026-11-28 (*The window's probe kept*).
- 40 goes as none, since epx's author holds it a corner, and its report stays as the reason of the library's bound below 2 GiB (design §4). 2026-11-28 (*40 left to the library's bound*). 43 and 33 go as none too, corners by the same measure, their reports the reasons of §9's sentence and §10's fault. 2026-11-28 (*The corners left*).

**Done.**

- 2026-11-08: the fixes of `3fdacef` verified, its sentences written and the pin moved to it, and `subPixmap` built (*The second fixes verified*, *The sentences for 3fdacef*, *The sentences for subPixmap*, *The subPixmap built*).
- 2026-11-17: the seven reports filed at epx's tracker, its issues 6 to 12 as `epx_bugs.md` names them, so that their author has each, 42 and 44 first, since each takes the node down within the library's bounds.
- 2026-11-28: six pull requests, 45's, epx's 13, 39's, its 14, 41's, its 15, 46's, its 16, 47's, its 17, and 44's, its 18, merged the same day, and the pin moved to `b043041` (*The pin at b043041*). §12 and `Epx.Window`'s page say that, rarely, two first shows of one pixmap at once both attach and neither faults (*42 and 44*).
- 2026-11-29: the round-up of 47's that the merge of 15 dropped, epx's 19, opened the day before on the user's word, merged, and the pin moved to `1a7089a` (*The pin at 1a7089a*).

## Finished milestones

| | What | Done | Its log entries |
|---|---|---|---|
| Milestone 1 | the design and the first cut | 2026-10-20 | *epx and tree_db as submodules*, *The first cut*, *The first cut built*, *The clip correction dropped* |
| Milestone 2 | what epx must fix first, and the next cut: the clip correction dropped and then closed by epx's fix, `Epx.Gc` and the drawing functions, the wide line's band kept and then epx's, the reports filed, fixed and verified, the pin moved, and `sub`, now `subPixmap` and held back from 0.2.0, `scroll`, the rounded rectangle and the polygon | 2026-10-23 | *The clip correction dropped*, *The second cut*, *The second cut built*, *The reports verified*, *The fixes verified*, *The pin moved*, *The four functions* |
| Milestone 3 | the release 0.1.0 | 2026-10-20 | *The release review* |
| Milestone 3b | the release 0.2.0, with the floor 0.5, the docs tool holding the design's citations, the proposals read and gone, and `release.md`'s round | 2026-10-25 | *The release review of 0.2.0*, *The proposals' reading*, *What epx offers that the library leaves*, *The floor is 0.5*, *The release 0.2.0* |
| Milestone 4 | the ray tracer | 2026-10-20 | *The ray tracer*, *The ray tracer built* |
| Milestone 5 | Whitted's spheres, the slow tracer | 2026-10-21 | *Whitted's spheres decided*, *Cook's Sampling*, *Whitted's spheres built* |
| Milestone 6 | what Ernest's MVP 3.28 brought: the foreign answers declared `Unit`, `Test.faults`, the doc examples under `ern test`, the rules read from Ernest's installation, `Epx.Window` named for itself, `List.mapFold` in Whitted's row, and the Makefile's `--libs-dir lib`, as it was then, with Ernest's libraries off `make lib` | 2026-10-22 | *The window named for itself*, *What MVP 3.28 brought* |
| Milestone 7 | the release 0.3.0 after `sub` and `scroll`, merged into milestone 2 | 2026-10-23 | *The last milestone* |
| Milestone 8 | a window that shows, `Epx.Window` | 2026-10-21 | *A Window That Shows*, *The window decided*, *The window built*, *The window named for itself* |
| Milestone 10 | the flock, `examples/boids.ern`, and the window at animation speed: no wait for the backend | 2026-11-06 | *The flock* |
| Milestone 11 | the release at Ernest's launch, each step on the user's word: Ernest's 0.12.0, the template's `v0.12.0` and `v0.12.1`, ernest-httpd's 0.2.0, then this library's 0.3.0, which adds `subPixmap`; on the way, the floor 0.11 and then 0.12, the template's `v0.11.0` and `v0.11.1`, the sentences for the report's §6.5 and their test on two nodes, the full review and the release's, and the archive's `priv/` epx's NIF alone, compiled on the machine that made it; the 0.2.0 archive off its release, and the site live last | 2026-11-29 | *The release at the launch*, *Ernest's 0.12.0 at the launch*, *The release read for readiness*, *The full review*, *The NIF compiled*, *The template's v0.11.0*, *The floor is 0.11*, *The template's tag v0.11.0*, *The template's tag at f1eb2bd*, *The template's v0.11.1*, *The template's v0.12.1*, *The floor is 0.12*, *The release review of 0.3.0*, *The release 0.3.0* |
| Milestone 12 | the calls from many processes, run under the address sanitizer: the clip against each function that reads one, a context's setters against a draw, and a pixmap shown and dropped; 42 found wider, and 43 and 44 reported | 2026-11-17 | *A pixmap across nodes and under load*, *The calls from many processes* |

# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to the log, [`log/`](log/README.md), whose entries a parenthesis names in italics, and how the program is arranged to [`design.md`](design.md).

Each milestone to come says what is left, what is decided and what is done, each with its date; the finished ones end the page in a table. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

The library is done: a 2-D library of pixmaps, pixels and the drawing functions, with its six examples, and no more of it is planned. Its last release is 0.9.0, 2026-12-31. The last full review is that of 2026-12-28, at `9563339`. The floor is 1.0, on Ernest's 1.0.0, and epx is pinned at `1a7089a`.

What is left is milestone 9: 42, which waits on epx's author, and the pull requests for 48 to 58 but 51, each on the user's word. The pin moves in the next release.

## Milestone 9: what epx has not fixed, after 0.2.0

**Left.** 42, whose fix waits on epx's author's word on how a pixmap's clip is guarded against a set from another process, a lock of the NIF's for each pixmap or another way, which epx's issue 6 asks him. 2026-11-28 (*42 and 44*).

The pull requests for 48 to 58 but 51, which epx has mended since the pin, each on the user's word. The fix for 50 is written and not sent. With 50, 51 and 52 fixed at the pin, design §11 and `Epx.Window`'s page promise again that a window keeps its picture and its size, and that a closed one stays closed. With 57 fixed there, design §8 and `Epx.Gc`'s page say that an antialiased line lies where it is asked. With 48 and 58 fixed, §5 and §10 and the pages of `scale` and `drawPolygon` say that the call faults. 2026-12-28 (*What a window keeps, until epx keeps more*).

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
| Milestone 13 | the release 0.4.0 on the day of Ernest's 0.13.0: the floor 0.13, the template's `v0.13.0` to `v0.13.4`, `make install` by `ern install`, and the probe writing by `Io.show` | 2026-12-06 | *The floor is 0.13*, *The template's v0.13.0 and v0.13.1*, *The template's v0.13.2*, *The template's v0.13.3*, *The template's v0.13.4*, *The release review of 0.4.0*, *The release 0.4.0* |
| Release 0.5.0 | the floor 0.14, issue 1's work, `make install` with the manual pages, and the backend's rule stated | 2026-12-13 | *The template's v0.14.1 and the floor 0.14*, *The rest of issue 1*, *The release review of 0.5.0*, *The release 0.5.0* |
| Release 0.6.0 | the floor 0.15, the icon and the social preview, and what machine the archive's NIF serves | 2026-12-20 | *The icon and the social preview*, *The NIF serves the machine that built it*, *The floor is 0.15, and the template's v0.15.0 and v0.15.1*, *The release review of 0.6.0*, *The release 0.6.0* |
| Release 0.7.0 | the floor 0.16, and Ernest's answers to 115 to 118 | 2026-12-23 | *The template's v0.15.3 to v0.16.2, and the floor 0.16*, *Ernest's 115 to 118 answered*, *The release review of 0.7.0*, *The release 0.7.0* |
| Release 0.8.0 | the floor 0.17, the log split by day, the full review at `9563339`, the archive's files root's own, the window's promises as epx keeps them, and `open` by `Process.run` | 2026-12-28 | *The template's v0.17.0, v0.17.1 and v0.17.2, and the floor 0.17*, *What a window keeps, until epx keeps more*, *The window made by `Process.run`*, *The tests hold each argument*, *The template's v0.17.3*, *The full review and the release review of 0.8.0* |
| Release 0.9.0 | the floor 1.0, the style's sweep for it, and what the pages say of an antialiased line, `scale` and a window's life | 2026-12-31 | *The template's v1.0.0, v1.0.1 and v1.0.2, and the floor 1.0*, *The style's sweep for 1.0.0*, *The release review of 0.9.0* |

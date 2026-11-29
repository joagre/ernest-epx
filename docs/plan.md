# Plan

The roadmap: what will be built, in what order, and what is built already. Why anything is the way it is belongs to [`log.md`](log.md), and how the program is arranged to [`design.md`](design.md).

Read *Where we are* first; the milestones to come follow in order, and the table of the finished ones ends the page. A gap stands in the milestone whose item closes it, and a decision the user must make stands as `CLAUDE.md`'s *The work* says.

## Where we are

The library is done: a 2-D library of pixmaps, pixels and the drawing functions, with its six examples, and no more of it is planned. Its last release is 0.3.0, 2026-11-29, tagged and not yet published, and the full review is done. The floor is 0.12, and epx is pinned at `1a7089a`.

What is left: of milestone 11, the push of 0.3.0, its release on GitHub and the 0.2.0 archive off its own, each on the user's word, and then the site; and the defects epx has not fixed, milestone 9.

## Milestone 11: the release at Ernest's launch

The release follows Ernest's: Ernest's release is tagged; the same week ernest-template releases, then this library, then ernest-httpd; and the site, which lists the library, goes live last. Each step comes on the user's word. The release does not wait on milestone 9. Decided 2026-11-05 (the log's *The release at the launch*). Ernest's release is 0.12.0. Decided 2026-11-28 (the log's *Ernest's 0.12.0 at the launch*). Done 2026-11-29: Ernest's 0.12.0, the template's `v0.12.0` and `v0.12.1`, and ernest-httpd's 0.2.0, which came before this library's.

The release is 0.3.0, since it adds `subPixmap`. Decided 2026-11-11 (the log's *The release read for readiness*). The archive's `priv/` carries epx's NIF alone, by the Makefile's `ERL_PRIV` (ernest-template#5); and the day 0.3.0 is published the 0.2.0 archive comes off its release on GitHub, on the user's word. Decided 2026-11-23 (the log's *The full review*).

The archive `make release` writes carries epx's NIF compiled on the machine that made it, and not epx's C source. Decided 2026-11-28 (the log's *The NIF compiled*).

Done 2026-11-23: the floor is 0.11, with the template's `v0.11.0`; the sentences for the report's §6.5 and their test on two nodes; and the `++` line of `language_feedback.md` gone, Ernest's 251 (the log's *The template's v0.11.0*, *The floor is 0.11*). Done 2026-11-23: the full review, its findings fixed, dropped, or left for the template and Ernest (the log's *The full review*). Done 2026-11-27: the template's `v0.11.0` from its tag (the log's *The template's tag v0.11.0*, *The template's tag at f1eb2bd*). Done 2026-11-27: the template's `v0.11.1`, the archive's `priv/` its NIF alone (the log's *The template's v0.11.1*). Done 2026-11-29: the template's `v0.12.1`, and the floor is 0.12, `language_feedback.md` gone with its two lines (the log's *The template's v0.12.1*, *The floor is 0.12*).

Done 2026-11-29: the release review of 0.3.0, its findings fixed, dropped, or carried to Ernest and the template, and the release tagged (the log's *The release review of 0.3.0*, *The release 0.3.0*).

## Milestone 9: what epx has not fixed, after 0.2.0

Each defect of `epx_bugs.md` left, 42, goes as a commit of epx's fixes it and the pin moves; a fix that changes what the design states changes the design first, then the page and the test. No release waits on one. Decided 2026-10-23 (the log's *The release waits on Ernest alone*). A release after the launch's follows a commit of epx's that moves the pin. Each move of the pin runs `make probe` on a display (design §11). Decided 2026-11-28 (the log's *The window's probe kept*).

Each defect goes to epx as a pull request of ours, built in a clone of epx outside this repository: 45 first, in place of an issue, then those of issues 6, 7, 9 and 10, and 46 and 47, which have no issue either, one at a time, each on the user's word, as are the fork, each push and each pull request. Decided 2026-11-28 (the log's *Pull requests for epx*). Done 2026-11-28: 45's, epx's pull request 13, 39's, its 14, 41's, its 15, 46's, its 16, 47's, its 17, and 44's, its 18.

epx merged the six the same day, and the pin moved to its `b043041` (the log's *The pin at b043041*). The round-up of 47's that the merge of 15 dropped went as one more pull request of ours, epx's 19, opened the same day on the user's word; epx merged it, and the pin moved to its `1a7089a` 2026-11-29 (the log's *The pin at 1a7089a*).

40 goes as none, since epx's author holds it a corner, and its report stays as the reason of the library's bound below 2 GiB (design §4). Decided 2026-11-28 (the log's *40 left to the library's bound*). 43 and 33 go as none too, corners by the same measure, their reports the reasons of §9's sentence and §10's fault. Decided 2026-11-28 (the log's *The corners left*).

42's waits on epx's author's word on how a pixmap's clip is guarded against a set from another process, a lock of the NIF's for each pixmap or another way, which epx's issue 6 asks him. Decided 2026-11-28 (the log's *42 and 44*). Done 2026-11-28: §12 and `Epx.Window`'s page say that, rarely, two first shows of one pixmap at once both attach and neither faults.

The seven are filed at epx's tracker, 2026-11-17, its issues 6 to 12 as `epx_bugs.md` names them, so that their author has each: 42 and 44 first, since each takes the node down within the library's bounds. A fix of 42 changes §2, §4 and §11 first. Decided 2026-11-17 (the log's *A pixmap across nodes and under load*, *The calls from many processes*, *The reports filed at epx's tracker*).

Done 2026-11-08: the fixes of `3fdacef` verified, its sentences written and the pin moved to it, and `subPixmap` built (the log's *The second fixes verified*, *The sentences for 3fdacef*, *The sentences for subPixmap*, *The subPixmap built*).

## Finished milestones

| | What | Done | Where its reasons are |
|---|---|---|---|
| Milestone 1 | the design and the first cut | 2026-10-20 | the log's *epx and tree_db as submodules*, *The first cut*, *The first cut built*, *The clip correction dropped* |
| Milestone 2 | what epx must fix first, and the next cut: the clip correction dropped and then closed by epx's fix, `Epx.Gc` and the drawing functions, the wide line's band kept and then epx's, the reports filed, fixed and verified, the pin moved, and `sub`, now `subPixmap` and held back from 0.2.0, `scroll`, the rounded rectangle and the polygon | 2026-10-23 | the log's *The clip correction dropped*, *The second cut*, *The second cut built*, *The reports verified*, *The fixes verified*, *The pin moved*, *The four functions* |
| Milestone 3 | the release 0.1.0 | 2026-10-20 | the log's *The release review* |
| Milestone 3b | the release 0.2.0, with the floor 0.5, the docs tool holding the design's citations, the proposals read and gone, and `release.md`'s round | 2026-10-25 | the log's *The release review of 0.2.0*, *The proposals' reading*, *What epx offers that the library leaves*, *The floor is 0.5*, *The release 0.2.0* |
| Milestone 4 | the ray tracer | 2026-10-20 | the log's *The ray tracer*, *The ray tracer built* |
| Milestone 5 | Whitted's spheres, the slow tracer | 2026-10-21 | the log's *Whitted's spheres decided*, *Cook's Sampling*, *Whitted's spheres built* |
| Milestone 6 | what Ernest's MVP 3.28 brought: the foreign answers declared `Unit`, `Test.faults`, the doc examples under `ern test`, the rules read from Ernest's installation, `Epx.Window` named for itself, `List.mapFold` in Whitted's row, and the Makefile's `--libs-dir lib`, as it was then, with Ernest's libraries off `make lib` | 2026-10-22 | the log's *The window named for itself*, *What MVP 3.28 brought* |
| Milestone 7 | the release 0.3.0 after `sub` and `scroll`, merged into milestone 2 | 2026-10-23 | the log's *The last milestone* |
| Milestone 8 | a window that shows, `Epx.Window` | 2026-10-21 | the log's *A Window That Shows*, *The window decided*, *The window built*, *The window named for itself* |
| Milestone 10 | the flock, `examples/boids.ern`, and the window at animation speed: no wait for the backend | 2026-11-06 | the log's *The flock* |
| Milestone 12 | the calls from many processes, run under the address sanitizer: the clip against each function that reads one, a context's setters against a draw, and a pixmap shown and dropped; 42 found wider, and 43 and 44 reported | 2026-11-17 | the log's *A pixmap across nodes and under load*, *The calls from many processes* |

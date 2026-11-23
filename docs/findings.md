# Findings

What is left of the full review of 2026-11-23, at `aeeb37d`, on `ern 0.11.0+93a13b13`, run as [`full_review.md`](full_review.md) runs it, with the readers K, C, D and W. Its other findings were fixed, dropped or carried to `language_feedback.md` (`log.md`, *The full review*), and the readers' lists stand whole in `822a2b1`. What stays is the template's, by the user's word that no message goes to another repository, and two things that wait for the user.

## The template's

- K5. `make` does not say an earlier `ern` is too early: 0.10.0 prints `no job unpack` and its list of jobs. With D2, the same: an `ern` before 0.11 stops `make` at `ern unpack`, and the README says so meanwhile.
- D1's means. The archive `make release` writes copies an Erlang application's `priv/` whole, by the Makefile's shared `erlang` macro, `cp -RL erl/$$app/priv`, and an application cannot name the part its archive carries. epx's `priv/` holds eight of Microsoft's core fonts, which their license lets no one pass on, beside the NIF, the only file the library loads. Ask: a way for an application to name what of an Erlang application's `priv/` its archive carries. 0.3.0 waits on it (`plan.md`, milestone 11).
- C16. *The template's*: `tools/docs.ern`'s `isNumber` checks only the first character, and `== false` is written 22 times.
- D5. *The template's*: `full_review.md` says a reader writes its list to a file, `agents.md` that an agent cannot.
- D8. *The template's*: `full_review.md` says the Makefile names the `ern`; `package.conf` does.
- D15. *The template's*: the 150-word measure and the rule against history in comments are owned by no document since `CLAUDE.md`'s *Writing* was cut.
- D17. *The template's*: the template's files are listed in `CLAUDE.md` and `full_review.md`, neither with the Makefile.

## For the user

- D32's last part: `assets/README.md` calls `icon.png` "the repository's icon", and nothing says where it is used.
- W's screen checks, asked of the user when the lists came in, each with mandelbrot's `show` unless another program is named: the close button pressed three times by hand; the window covered and uncovered; minimized and brought back; resized by its corner and maximized, now refused by its size hints; whitted with `8 16 show`, boids' `show` and the clock's `live` watched for flicker and torn frames; the gasket's `show`, now shown once; the title bar and the overview's name and icon, the window having no title; and whether anything appeared on the screen at about 18:26, when the framebuffer was opened.

## The readers' words

Each line's finding as its reader wrote it, since a line is too short to fix from.

**K5. `make` does not say that an earlier `ern` is too early.** `README.md:64`: "`make` says so where an earlier is found". The first thing `make` runs is `ern unpack`, a job 0.10.0 lacks: `ERN=/home/jocke/opt/ernest/bin/ern make` gives `ern: no job unpack; the jobs are build, doc, format, run, test, shell, config, reload and stop; …` and `make: *** [Makefile:92: lib] Error 1`. Fix: compare `ern --version` with `package.conf`'s `ernest` before the first job and say "written for ern from 0.11.0, and this is ern 0.10.0".

**D2. `make` does not say so where an earlier `ern` is found.** README.md:64: "`make` says so where an earlier is found". An `ern` before 0.11.0 has no `unpack` job and reads no `package.conf`: `make` stops with `ern: no job unpack; the jobs are build, doc, …`, and `make build` compiles without a word. Shows it: `ERN=$OLD make`; `ERN=$OLD make build`. Fix: the Makefile compares `ern --version` with `package.conf` before `ern unpack` (the template's), or the README says what an `ern` before 0.11 prints.

**C16. tools/docs.ern is the template's file, so these are the template's.** `isNumber` (lines 863-867) checks only the first character, so "4x" counts as a number; its callers (lines 782-799) need "4.4" in "MVP 4.4" to pass, so its real work is "begins with a digit". `== false` is written 22 times where `!` would read. Fix: rename it `startsWithDigit`, and use `!`.

**D5. `full_review.md` contradicts `agents.md` on where a reader's list goes** (the template's). docs/full_review.md:20 against docs/agents.md:17: "A reader hands its list back as text and writes it to a file under the review's session's scratchpad, as `agents.md` says of an agent." `agents.md` says "an agent cannot write a file of its report. The session keeps what it needs of it in a file". Fix: "…hands its list back as text, and the session keeps it in a file under its scratchpad".

**D8. The Makefile no longer names the `ern`** (the template's). docs/full_review.md:16: "with the `ern` the Makefile names". Since 479b1c6 `package.conf` names it, as CLAUDE.md:52 says. Shows it: `grep -n 'ERN' Makefile`. Fix: "the `ern` `package.conf` names".

**D15. Two rules the checker enforces are owned by no document** (the template's). tools/docs.ern:10 and :45; README.md:70-71: "(CLAUDE.md, *Writing*)". `CLAUDE.md`'s *Writing* no longer states the 150-word measure or the rule that keeps the project's history out of comments; only the checker's comment and the README's `make test` comment state them. Shows it: `grep -n '150\|history' CLAUDE.md` prints nothing. Fix: the rules go back into a document, or the checker's comment stops citing one.

**D17. The template's files** are listed in CLAUDE.md:36 and docs/full_review.md:49; neither names the Makefile's shared part, which the Makefile's own header calls the same in every application (the template's). Fix: one list, in `CLAUDE.md`, with the Makefile in it.

**D32. Small ones.** docs/epx_bugs.md:7 says "each is a wart the library ships around" of 42 and 44, which crash the node, beside CLAUDE.md:53's "Nothing routes around a defect"; assets/README.md:5 says "the repository's icon", nothing says where `icon.png` is used; docs/README.md:11 says "none is open", a state that will go stale; README.md:88 names epx's license and not tree_db's standing, which `THIRD_PARTY_LICENSES` says is "no license".

# The release

What a release runs to be ready, and nothing else. Between releases a change runs `make test` before every commit (CLAUDE.md, *The work*).

1. **The template's newest tag**, the newest under *Tags* on `ernest-template`'s GitHub page, taken over the tag the log last names: each file `CLAUDE.md`'s *What is the user's* calls the template's, as it says, and what the message of each tag since says a copy changes in its own files, in the tags' order; an entry of the log names the tag, even where nothing changed.
2. **A fresh clone builds and passes**, as [`full_review.md`](full_review.md)'s *How it runs* has it.
3. **The window tried by hand**, on a machine with a screen, since `make test` opens none: each example of `Epx.Window`'s page, and each line of `examples/README.md`'s *Seeing them*, run and looked at, and its window closed with Enter. The cold reader is among those who try. Then what design §11 and §12 say of a window, each with mandelbrot's `show` unless another program is named, the user looking where the session cannot see:
   - the close button pressed three times;
   - the window covered and uncovered, minimized and brought back, and resized by its corner and maximized, which its fixed size refuses;
   - whitted with `8 16 show`, boids' `show` and the clock face's `live`, watched for flicker and torn frames, and the gasket's `show`, whole at its first draw and gone at once on Enter;
   - the title bar, and the name and icon the desktop gives the window, which has no title;
   - a run with neither `DISPLAY` nor `WAYLAND_DISPLAY` set, on the framebuffer, and what it puts on the screen;
   - `make probe`, which passes where nothing epx sends of a window reaches the program that opened it (design §11).
4. **The readers** of [`full_review.md`](full_review.md), run as its *How it runs* has them, each given the quoted text of its bullet as its brief. For a release before the program is first recommended to others, K, the cold reader, over what its bullet names. From the first release so recommended on, K so, and C, the code reader, beside it, over its area: what its bullet names but the template's files, as `CLAUDE.md`'s *What is the user's* lists them, and the template's lines of the Makefile. For a patch, a reader runs only where the patch changed what it reads.

   C reads its whole area where no earlier release's or full review's C has read it whole, or where the last release has no tag. Otherwise it reads the area's diff since the later of the last release's tag and the last full review, against the design's diff over the same commits and the sections it touches. Counted as changed are each changed declaration with its callers, each `foreign fn` whose function a moved pin under `erl/` changed, and, where the floor rose, each declaration that the new Ernest releases' notes touch. The release's log entry says what C read: the whole area, or the diff and its base. What a release no longer reads, a full review reads, when the user says so.

   The session reads [`known_issues.md`](known_issues.md) against the code, at a patch only the lines whose code the patch changed: each line still true, a fixed line gone, and each other sent on its way out by its kind, as the file says.
5. **The findings**, sorted and worked as [`full_review.md`](full_review.md)'s *The findings* says.
6. **The round:** once the findings are fixed, K again over the diff, from the commit the review started on to the release's commit, of what it reads: the lines the review's own fixes wrote there and no reader has read. The session reads the code's lines back as each agent returns them (CLAUDE.md, *Honest reports*).
7. **The note**, the release's section of `CHANGES.md`, first in the file and committed, `make test` passing, before *The release* sets `VERSION`, which the release step copies as the notes of the release on GitHub so that it is written once: what the release is, naming no milestone, review or log entry, since its reader is a user; what a program or an operator of the previous release changes; read against the design's diff between the last release's tag and this one's; and one line a change naming the design's section where it is read. It restates no change, and its date stands in its heading alone.

   Between releases the section stands headed `## x.y.z, unreleased`, each item's build writing its lines in its commit, and the release dates the heading and writes what the release is.
8. **The release:** `VERSION` set, and with it the README's release, its archive's link and the floor that archive was built on, the plan's *Where we are*, and the examples of `.github/ISSUE_TEMPLATE/defect.yml`; every exported declaration that appeared since the last release ending its doc block with its own `since`, and, at the first release, the module's doc block alone, since a declaration takes its module's `since` (report Appendix E.0).

   The tag, signed, `git tag -s v<version>`, with an SSH key GitHub holds as a signing key, so that GitHub marks it verified; and the archive `make release` writes, `build/<name>-<version>.tar.gz`, published beside the tag with its checksum, `build/<name>-<version>.tar.gz.sha256`, so that another repository's `package.conf` can name it by its URL and its digest and a user can check it.

   The session runs the release to the tag and the archive; the push and the release on GitHub wait for the user's word (CLAUDE.md, *What is the user's*). Once the tag is pushed, each open issue of the tracker that the release answers is closed with a comment that names the release and the design's section where its answer is read.
9. **`language_feedback.md`'s lines carried to Ernest**, as CLAUDE.md's *The work* says, so that a release leaves nothing the language has not heard.

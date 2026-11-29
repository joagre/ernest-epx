# Changes

Each release's note, newest first, from the release after 0.2.0 on; the release step writes a release's section before its tag and copies it to the release on GitHub, so that the note is written once (`docs/release.md`). In the repository, `docs/release.md` says what a section holds.

## 0.3.0, 2026-11-29

The third release, built with `ern 0.12.0`, from Ernest's archive `ern-0.12.0.tar.gz`, where 0.2.0 was built with `ern 0.5`, and the first whose archive is a package a program names in its own `package.conf`. epx is pinned at its `1a7089a`, which holds the fixes this library sent it.

**Moving from 0.2.0.** What a program of 0.2.0 changes:

- Ernest is installed anew, `ern 0.12.0`, the release `package.conf` names: README, *Building*.
- The archive is named in the program's `package.conf`, with its name, its version and its digest, and put under its `lib/`, where `ern unpack` unpacks it; a program run from a clone takes epx by `--libs-dir <repo>/erl`, where it stood under `lib/`: README, *Using it*.
- A window's close button reaches no process: 0.2.0 sent `{epx_event, Window, close}` to the process that opened the window, and a program that received it receives nothing now: §11.
- `open` faults where epx opens the backend `none`, with `epx opened no backend that shows a window`, where it made a window that showed nothing: §11, §12.
- A window keeps the size `open` gave it, and the window manager offers no resize: §11.
- What the drawing functions draw changes where 0.2.0 drew it wrong, by epx's fixes, so that a picture 0.2.0 drew may differ at those pixels: a line holds both its ends, and so does a polygon's edge; a filled triangle and a filled polygon cover their edges, each pixel once; and an ellipse and a rounded rectangle are the pixels whose centers they cover, with a border of one width all round: §9.

The other changes, each where the design holds it:

- `subPixmap` takes a rectangle of a pixmap as a pixmap that shares its pixels: §2.
- A pixmap a living process drops is freed at a collection of that process: §2.
- A clip that another process sets meanwhile may be read half set, and a function may then write or read outside the pixmap: §2, §4.
- `copyTo` and `copyArea` write as from a copy of the source where the two pixmaps share pixels: §4.
- A scroll by 0 and 0 copies the common area, where it wrote nothing, a scroll between two pixmaps by both amounts writes as §4 says, where it was not stated, and a wrapped scroll takes no memory of its own: §4.
- A call with epx's NIF missing faults with `foreign function epx:pixmap_create/3: epx's on_load function failed`, and one given a pixmap or a context the host has freed with epx's `badarg`: §5, §10.
- `Antialiased` smooths the edge of an ellipse's or a rounded rectangle's fill where the border's width is 0: §8.
- A drawing function may read a key more than once, so that one draw may hold both values of a key another process sets meanwhile: §9.
- `close` takes the window off the screen once the backend has drawn what was shown before it: §11.
- `EPX_BACKEND` names `x11`, `wayland`, `fb` or `none`, another name being `none`: §11.
- Two first shows of one pixmap at once fault in the second or, rarely, in neither: §12.

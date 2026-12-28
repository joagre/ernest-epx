# Examples

Complete programs that use the library, each larger than a doc block's example can hold. They are listed by topic:

- a picture computed pixel by pixel, `mandelbrot.ern`;
- a figure drawn by recursion, `sierpinski.ern`;
- a scene traced by several processes into one pixmap, `raytracer.ern`;
- a picture drawn with a graphics context and redrawn live every second, `clock_face.ern`;
- a richer scene traced slowly enough to watch, `whitted.ern`;
- a flock animated thirty times a second, `boids.ern`.

## Seeing them

On a machine with a screen, once `make examples` has built them, each one runs from the repository's root as below, with `ern` on your `PATH`. From the top of an unpacked archive, each runs without `--libs-dir erl`, as the paragraphs after the table show. The window closes on Enter, typed in the terminal the program runs in. The window takes the keyboard when it opens but reads no key, so click the terminal before you press Enter:

```
ern run --load-path build --libs-dir erl examples/build/mandelbrot.erc build/examples/mandelbrot.ppm show
ern run --load-path build --libs-dir erl examples/build/sierpinski.erc build/examples/sierpinski.ppm show
ern run --load-path build --libs-dir erl examples/build/raytracer.erc build/examples/raytracer.ppm 8 show
ern run --load-path build --libs-dir erl examples/build/clock_face.erc build/examples/clock_face.ppm show
ern run --load-path build --libs-dir erl examples/build/clock_face.erc build/examples/clock_face.ppm live
ern run --load-path build --libs-dir erl examples/build/whitted.erc build/examples/whitted.ppm 8 4 show
ern run --load-path build --libs-dir erl examples/build/boids.erc build/examples/boids.ppm show
```

The ray tracers take a count of workers, 8 above, and Whitted's spheres take a count of samples after it: a pixel is traced by a square of rays, that many on a side. Sixteen samples are 256 rays a pixel, the picture at the top of the README. With 8 workers, 4 samples fill the window in well under a minute on a laptop of four cores, and sixteen took about five minutes there, in 2026-10. On a processor of 24 threads sixteen took 51 seconds, in 2026-12. Each row appears as a worker finishes it.

The word `show` opens a window of the picture's size before the program draws (`Epx.Window`), and shows the picture in it as the program's comment says. The program writes the file all the same, and leaves the window until Enter is pressed. Without the word nothing of the window happens, which is how `make examples` runs them. The clock's word `live` opens the window the same way and draws the face again at every whole second until Enter is pressed, writing the last face to the file. The boids' `show` animates in the same way, thirty frames a second, and writes the last frame once Enter is pressed.

Each file begins with a comment that says what the program does, what to look at in it, and how to run it. The table's column *On the page* says where to read about what each program uses. An entry in italics is a paragraph of a page's opening part, before its functions, named by the bold words that open it. Any other entry is a function. An entry that names no module is on `Epx`'s page.

`make examples` builds every program here and runs each, writing its picture under `build/examples/`, and fails where one ends with a status other than 0; `make test` runs it before its check of the documents.

| Program | What it is | What it shows | On the page |
|---|---|---|---|
| [`mandelbrot.ern`](mandelbrot.ern) | the Mandelbrot set, written to the file named as a PPM image | a pixmap written in place one pixel at a time, pure arithmetic beside the parts that act, the bytes of a file from `toPpm` | *In place and shared*, `toPpm`, `Epx.Window.show` |
| [`sierpinski.ern`](sierpinski.ern) | the Sierpinski gasket by recursive subdivision, written to the file named as a PPM image | a figure's definition as a function that calls itself three times, one pixmap written by every call | *In place and shared*, *Bounds*, `toPpm`, `Epx.Window.show` |
| [`raytracer.ern`](raytracer.ern) | the Boing ball above a mirror floor, ray traced by the count of workers named after the file, 1 where none is, and written to the file named as a PPM image | one pixmap captured by every worker and written a row at a time, `Process.runEach` running the workers and answering how each ended, vector and color arithmetic beside the parts that act | *In place and shared*, *Rectangles*, `putPixels`, `toPpm`, `Epx.Window.showArea` |
| [`clock_face.ern`](clock_face.ern) | a clock's dial at the time the program runs, in UTC, written to the file named as a PPM image, or with `live` drawn again in a window at every whole second until Enter | one context set before each part it draws and read by the drawing functions, a hand drawn as a triangle so that it tapers to its tip, a thin line smoothed by `Antialiased`, two pixmaps shown in turn as the window page asks, and a wait until the next whole second in a `receive` with `after`, derived from the clock | `Epx.Gc`'s *The keys* and *In place and shared*, `drawEllipse`, `drawLine`, `drawTriangle`, `toPpm`, `Epx.Window.show` |
| [`whitted.ern`](whitted.ern) | a glass sphere and a mirror sphere over a checkered floor, ray traced by the count of workers named after the file with the count of samples named after that, each 1 where none is, and written to the file named as a PPM image | Cook's distributed ray tracing over a seed from `Random`, each ray of a pixel drawing its own point of the light and its own scattered reflection; each row traced from its own seed, so that the picture is the same whatever the count of workers; refraction and Fresnel beside reflection; the acting half of `raytracer.ern` unchanged | *In place and shared*, *Rectangles*, `putPixels`, `toPpm`, `Epx.Window.showArea` |
| [`boids.ern`](boids.ern) | a flock of 150 boids steering by separation, alignment and cohesion, five of them leaders the others chase, all turning back from the edges, flown 200 steps and written to the file named as a PPM image, or with `show` animated in a window at 30 frames a second until Enter | the flock a list threaded through a recursive loop in one process, a pure `step` from one flock to the next with the leaders' seed carried in it, a starting flock from a fixed seed of `Random`, a trail kept by fading the last frame over the sky with `fadeArea`, a boid drawn as a triangle along its heading, two pixmaps shown in turn and how far that protects a frame, and each frame's due time on the clock, so that a late frame waits for nothing and delays none after it | `Epx.Gc`'s *The keys*, `drawTriangle`, `fadeArea`, `toPpm`, `Epx.Window.show`, `Epx.Window`'s *Shown later* and *A call's cost* |

Each is built with the library on the load path, `--load-path build`, and run with epx beside it, `--libs-dir erl`, as its first comment shows. From the top of an unpacked archive, `--libs-dir erl` is left out. The top is a package, and its own `ebin`, which holds epx's modules, stands on the load path of every run (Ernest's report §11.9):

```
ern run --load-path build examples/build/mandelbrot.erc build/examples/mandelbrot.ppm show
```

Keep the name of the archive's directory, or rename it to `epx` and to nothing else: epx finds its NIF by the name of the directory that holds its `ebin`.

## The pictures

What each program draws, from `assets/`, where [`assets/README.md`](../assets/README.md) says how a picture is made.

`mandelbrot.ern`:

![The Mandelbrot set](../assets/mandelbrot.png)

`sierpinski.ern`:

![The Sierpinski gasket](../assets/sierpinski.png)

`raytracer.ern`:

![The Boing ball above a mirror floor](../assets/raytracer.png)

`clock_face.ern`:

![A clock face](../assets/clock_face.png)

`whitted.ern`, with one sample, as `make examples` runs it, and with sixteen:

![A glass sphere and a mirror sphere over a checkered floor, with one sample](../assets/whitted.png)

![The same with sixteen samples](../assets/whitted16.png)

`boids.ern`, the last of its 200 steps, as `make examples` runs it:

![Two flocks of pale triangles trailing streaks across a dark sky, with orange leaders among them](../assets/boids.png)

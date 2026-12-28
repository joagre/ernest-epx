# The pictures

What the examples draw, as PNG, for the READMEs. A picture is made again when its program changes what it draws.

- `mandelbrot.png`, `sierpinski.png`, `raytracer.png`, `clock_face.png`, `whitted.png` and `boids.png` are each program's own output, `build/examples/<name>.ppm` after `make examples`, converted with ImageMagick's `convert <name>.ppm <name>.png`.
- `whitted16.png` is `whitted.ern`'s picture with sixteen samples, converted the same way from what `ern run --load-path build --libs-dir erl examples/build/whitted.erc whitted16.ppm 8 16` writes.
- `collage.png`, 1280 by 640 pixels, is all of them laid out together by hand, for the top of [`README.md`](../README.md), with Whitted's spheres at sixteen samples.

Two more are not the examples' output:

- `icon.png`, 128 by 128, is a crop of Whitted's glass sphere on a dark ground. It is the library's icon on [Ernest's site](https://ernest-lang.org), which shows it where it lists the packages written in Ernest. It is copied into the site when it changes.
- `social.png`, 1280 by 640, is Whitted's glass sphere beside the library's name, the repository's social preview on GitHub. GitHub takes it from the repository's settings and not from this file, so it is uploaded there by hand when it changes. The archive leaves it out.

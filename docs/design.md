# Design

How the library is arranged, stated as rules: its modules and what each owns, its types, what each function does and faults, and the glossary of its names. This is the program's normative document, which changes first and whose every section has a test (`CLAUDE.md`, *Who decides* and *The work*).

## 1. What the library does

The library is three modules over epx, the pixel library for Erlang. `Epx`, over epx's pixmaps, makes a pixmap, fills, reads and writes it pixel by pixel and in rectangles, takes a rectangle of one as a sub-pixmap (§2), copies, scales, scrolls and blends one into another, draws points, lines, rectangles, rounded rectangles, ellipses, triangles and polygons into it with a graphics context, and writes one as a PPM file.

`Epx.Gc`, over epx's graphics context, makes a context and sets and reads its keys (§7). `Epx.Window`, over epx's windows, opens a window on the screen and shows a pixmap in it (§11).

The library reads no event and holds no Erlang of its own; what it starts is §2's and §11's.

`Epx` declares the types of §3, the context's type `Context` and the window's type `Window` among them, and the drawing functions (§9). `Epx.Gc` declares `Style` (§8) and the functions of §7's table, which name `Epx`'s `Context` and `Color`. `Epx.Window` declares the functions of §11's table, which name `Epx`'s `Window` and `Pixmap`. `Epx`'s code names nothing of `Epx.Gc`'s or `Epx.Window`'s; its doc examples may.

Each function but `toPpm` and the window's calls the epx functions its table names, each at most once: the table below for the pixmap's functions, §7's for the context's, §9's for the drawing functions. The window's call those §11's table names, as §11 says. Where one epx function does a function's work exactly, the function is a `foreign fn` over it, and where it differs, Ernest closes the difference around the call.

The differences closed are these: epx's `ok` is `Unit`, and `scroll`'s `down` moves the pixels down where epx's vertical amount moves them up. The others are stated where their rules are: how a `Color`, a `Format`, an `Operation` and a `Style` cross (§3, §8), a width or a height below 0 (§4), and the preconditions checked before the call (§5, §10, §12). Each module checks with functions of its own, since Ernest has no function private to a library (report §4.2).

Also closed: a new context's border lies within what it borders (§7).

| Function | epx | What it does |
|---|---|---|
| `create(width, height, format)` | `pixmap_create/3` | a new pixmap, every pixel 0 in every channel |
| `copy(pixmap)` | `pixmap_copy/1` | a new pixmap with the same size, format and pixels |
| `subPixmap(pixmap, x, y, width, height)` | `pixmap_sub_pixmap/5` | a pixmap over a rectangle of the first, sharing its pixels (§2) |
| `width(pixmap)`, `height(pixmap)`, `format(pixmap)` | `pixmap_info_/2` | what the pixmap is |
| `fill(pixmap, color)` | `pixmap_fill/2` | every pixel the color |
| `fillArea(pixmap, x, y, width, height, color)` | `pixmap_fill_area/6` | the rectangle the color |
| `getPixel(pixmap, x, y)` | `pixmap_get_pixel/3` | the color at a point |
| `putPixel(pixmap, x, y, color)` | `pixmap_put_pixel/4` | the point the color |
| `getPixels(pixmap, x, y, width, height)` | `pixmap_get_pixels/5` | the rectangle's pixels as bytes in the pixmap's format |
| `putPixels(pixmap, x, y, width, height, format, bytes)` | `pixmap_put_pixels/7` | the rectangle's pixels from bytes in the format |
| `copyTo(source, target)` | `pixmap_copy_to/2` | the source's pixels into the target |
| `copyArea(source, target, sourceX, sourceY, targetX, targetY, width, height)` | `pixmap_copy_area/8` | a rectangle of the source into the target |
| `scale(source, target, width, height)` | `pixmap_scale/4` | the source scaled into the target |
| `flip(pixmap)` | `pixmap_flip/1` | the rows in reverse order |
| `scroll(source, target, right, down, backfill)` | `pixmap_scroll/6` | the source's pixels shifted into the target, the uncovered part wrapped or filled (§4) |
| `blendArea(source, target, alpha, sourceX, sourceY, targetX, targetY, width, height)` | `pixmap_alpha_area/9` | a rectangle of the source blended into the target by `alpha` |
| `fadeArea(source, target, fade, sourceX, sourceY, targetX, targetY, width, height)` | `pixmap_fade_area/9` | a rectangle of the source blended into the target by its own alpha, scaled by `fade` |
| `shadowArea(source, target, sourceX, sourceY, targetX, targetY, width, height)` | `pixmap_shadow_area/8` | the target darkened by the luminance of a rectangle of the source |
| `operationArea(source, target, operation, sourceX, sourceY, targetX, targetY, width, height)` | `pixmap_operation_area/9` | a rectangle of the source combined with the target by the operation |
| `setClip(pixmap, x, y, width, height)` | `pixmap_set_clip/2` | the pixmap's clip (§4) |
| `rgb(red, green, blue)` | none | an opaque color |
| `toPpm(pixmap)` | Ernest over `width`, `height` and `getPixels`, the format read with `pixmap_info_/2`, and `create` and `copyTo` for a pixmap of another format than `Rgb` | the pixmap as a PPM file (§6) |

## 2. Pixmaps

A pixmap is a rectangle of pixels held by epx outside any process. Its width, its height and its format are fixed when it is made. Every pixel of a pixmap `create` makes is 0 in every channel its format holds.

A pixmap is not a value. A function that writes it changes it in place, and every process that holds it sees the change, a process it was sent to or that captured it among them. Nothing orders the writes of two processes but the order in which they run. epx takes no lock: two calls on one pixmap from two processes may interleave pixel by pixel, a read may see a write half done, and a function may read a clip half set (§4). `copy` makes a new pixmap, which shares nothing with the first.

A pixmap lives while a process of its node holds it or a sub-pixmap of it lives, and the host frees it once neither does, a process that drops it and lives on letting it go at a collection of its own, which its pixels, held outside it, do not bring nearer, and which a process that waits does not run (report §10); there is no `close`. A pixmap is bound to the node that made it (report §3.8, §3.11).

`subPixmap` makes a sub-pixmap, a pixmap over the pixels of a rectangle of another, its parent: the rectangle cut to the parent (§4), the sub-pixmap's pixel at `0`, `0` the parent's at the cut rectangle's corner, its width and height the cut rectangle's, and its format the parent's. The two share the pixels: a write to either is read in the other, and two calls on the two interleave as two processes' calls on one pixmap do. A sub-pixmap taken of a sub-pixmap is cut to it, and is a sub-pixmap of every pixmap that one is a sub-pixmap of. Two pixmaps share pixels where one is a sub-pixmap of the other, or both are sub-pixmaps of one pixmap over rectangles that overlap.

A sub-pixmap of a rectangle wholly outside its parent, or of width or height 0, has width and height 0 and no pixels.

The library keeps no process of its own: the one `open` starts ends before `open` answers (§11). No function receives or names a mailbox (report Appendix E.0 shape rule 5).

No function of epx's is a long native call: a call holds its caller's scheduler until epx's function returns, and a process killed meanwhile ends then (report §12).

## 3. The types

```
export foreign type Pixmap

export type Format = Argb | Rgba | Abgr | Bgra | Rgb | Bgr

export type Color = Color(alpha : Int, red : Int, green : Int, blue : Int)

export type Operation = Clear | Src | Dst | SrcOver | DstOver | SrcIn | DstIn | SrcOut | DstOut
                      | SrcAtop | DstAtop | Xor | Copy | Add | Sub | SrcBlend | DstBlend

export type Backfill = Wrapped | Filled(Color)

export foreign type Context

export foreign type Window
```

`Pixmap` is epx's pixmap, which the host compares exactly (report §3.10). `Context` is epx's graphics context (§7), and `Window` epx's window (§11), each compared so too.

A `Format` names the order of a pixel's bytes, one byte a channel: `Argb` is alpha, red, green and blue, and each other format the channels its name lists in that order. `Rgb` and `Bgr` hold no alpha and take three bytes a pixel, and the other four take four. A pixel of a format without alpha is read with alpha 255, and the alpha it is written with is dropped. A `Format` crosses to epx as the atom of its name in lower case, `argb`.

A `Color` is four channels, each from 0 to 255, alpha 255 being opaque and 0 transparent. It crosses to epx as `{Alpha, Red, Green, Blue}`, and a pixel epx answers crosses back the same way. A channel is stored as it is given, not multiplied by its alpha. `rgb(red, green, blue)` is the color of those channels and alpha 255.

An `Operation` is one of epx's seventeen ways of combining a pixel of the source with a pixel of the target, crossing as the atom of its name in lower case with `_` between its words, `src_over`. What each does is its constructor's doc block.

A `Backfill` says what `scroll` leaves in the part of the target its shift uncovers (§4): `Wrapped`, the pixels shifted out of the other side, which crosses as epx's rotate `true` and a color it does not read, or `Filled(color)`, that color, crossing as `false` and the color's tuple.

## 4. Coordinates and the clip

A pixel is at `x`, `y`, where `0`, `0` is the top left pixel, `x` grows to the right and `y` downward. A rectangle is its top left pixel, its width and its height.

A coordinate is from −16,777,216 to 16,777,216, and a width or a height at most 16,777,216 (§5). A width or a height below 0 is 0 (report §7.4), and a rectangle of width 0 or of height 0 has no pixels: a function reads and writes nothing of it.

A row's bytes are the pixmap's width times its format's bytes a pixel, rounded up to a multiple of 16, or a sub-pixmap's parent's; a pixmap's bytes are its row's times its height. A pixmap's bytes are below 2,147,483,648, 2 GiB (§5).

Each pixmap has a clip, a rectangle within it, which is the whole pixmap when the pixmap is made. `setClip` sets the clip to the part of its rectangle within the pixmap, which may be empty. The parent's clip does not reach a sub-pixmap, nor a sub-pixmap's its parent.

A function that reads the clip while another process sets it may read it half set, part of the new clip with the rest of the old, and two processes that set it at once may leave it so. Under such a clip a function may write outside both clips, or read there, and outside the pixmap, in the node's memory, which may crash the node (`epx_bugs.md` 42). A `show` reads within the pixmap all the same (§11).

The clip bounds what a function writes and what it reads:

- `putPixel`, `putPixels`, `fillArea`, `scale` and the five area functions, `copyArea`, `blendArea`, `fadeArea`, `shadowArea` and `operationArea`, write only within the target's clip, and the area functions read only within the source's.
- `scale` reads the source's clip. What it writes from a source whose clip is not the whole pixmap is not stated: a program sets the source's clip to the whole pixmap first.
- `getPixel` answers opaque black, `Color(alpha = 255, red = 0, green = 0, blue = 0)`, for a point outside the clip, and for one outside the pixmap.
- `fill`, `flip`, `copyTo`, `scroll`, `getPixels` and `subPixmap` do not read the clip.

A rectangle that reaches outside what a function reads or writes is cut to the part within it, and one wholly outside is empty.

In an area function the source's pixel at `sourceX + i`, `sourceY + j` goes to the target's at `targetX + i`, `targetY + j`, and a pixel outside the target's clip is left out; one outside the source's clip is not read, and the rest land at their places all the same.

`copyTo` and `copyArea` write as from a copy of the source taken first, where the source and the target are one pixmap or share pixels (§2). What `blendArea`, `fadeArea`, `shadowArea` and `operationArea` write where their two pixmaps share pixels, or are one and their rectangles overlap, is not stated. Nor is what `scale` writes where its two pixmaps are one or share pixels, or `scroll` where its two share pixels and are not one.

`scale` mixes the target's pixel in column `x` from the source's pixels around the column `x` times the source's width divided by `width`, weighed by how near each is, and takes the row in the same way from the heights. Where `width` and `height` are both half the source's or less, the source is first halved in both, each pixel the mean of four and an odd last column or row halved with itself, and the places are halved with it. Where both are a quarter of the source's or less, it is halved a second time, where both are an eighth or less a third time, and so on. Where only one of them is small enough for a halving, that halving is not made. A column or a row that lies between the places taken, or after the last, is not read.

`getPixels` answers the bytes of the part of its rectangle within the pixmap, row by row from the top, and no bytes for a rectangle that has no pixels.

`scroll` writes the source's pixels into the target shifted by `right` columns to the right, or to the left where it is below 0, and `down` rows down, or up where it is below 0, within the common area of the two, the smaller width by the smaller height from `0`, `0` of each; the target outside it is left as it was, and a pixel crosses into the target's format.

The part of the common area the shift uncovers is as the `Backfill` says (§3): `Wrapped` takes the shift modulo the common area's width and height, so a shift by a whole width or height copies the source as it is; `Filled(color)` fills the uncovered part with the color, the whole area where the shift reaches its width or height.

The source and the target may be one pixmap. A scroll by 0 and 0 copies the common area into the target, as a wrap by a whole width or height does.

## 5. What faults

An argument the library refuses faults the calling process before epx is called (report §7.4):

- a coordinate outside −16,777,216 to 16,777,216: `Fault("a coordinate is beyond 16777216")`;
- a width or a height above 16,777,216: `Fault("a width or height is beyond 16777216")`;
- a width, a height and a format given to `create` whose pixmap's bytes reach 2 GiB (§4): `Fault("the pixmap's bytes reach 2 GiB")`;
- an amount given to `scroll` outside −16,777,216 to 16,777,216: `Fault("a scroll's amount is beyond 16777216")`;
- a `Color` with a channel outside 0 to 255, given to `fill`, `fillArea`, `putPixel` or `scroll`'s `Filled`: `Fault("a channel of a Color is outside 0 to 255")`;
- an `alpha` outside 0 to 255, given to `blendArea`: `Fault("the alpha is outside 0 to 255")`;
- a `fade` outside 0 to 255, given to `fadeArea`: `Fault("the fade is outside 0 to 255")`;
- bytes given to `putPixels` that are not `width` times `height` pixels in the format, a width or a height below 0 being 0 (§4): `Fault("the bytes are not width times height pixels in the format")`.

`toPpm` of a pixmap that foreign code made faults as `create` and `getPixels` refuse it: one wider or higher than 16,777,216 with `Fault("a width or height is beyond 16777216")`, and one in another format than `Rgb` whose copy in `Rgb` reaches 2 GiB with `Fault("the pixmap's bytes reach 2 GiB")`.

Memory the host cannot allocate faults as a foreign function that raises does, with epx's function in the cause (report §7.4): a new pixmap's pixels, in `create`, `copy` and `toPpm` of a pixmap of another format than `Rgb`, with `Fault("foreign function epx:pixmap_create/3 raised error:badarg")` or `epx:pixmap_copy/1`'s; a sub-pixmap, in `subPixmap`, with `epx:pixmap_sub_pixmap/5`'s; and the bytes `getPixels` answers, in `getPixels` and `toPpm`, with `epx:pixmap_get_pixels/5`'s. `scale` to half the source or less, in width and height both, takes a copy of the source first, and ends the node with no fault where the host cannot allocate it, a crash of epx's own. `format` faults with `Fault("the pixmap's format is none of Format's")` on a pixmap that foreign code made in another format.

A function given a pixmap the host has freed faults as a foreign function that raises does, with epx's function and `badarg` in the cause: `Fault("foreign function epx:pixmap_put_pixel/4 raised error:badarg")` in `putPixel`. Only an adapted address's function, run for a message from another node once no process of the pixmap's node holds it, can be given one (report §6.5).

Run without epx's `ebin` on the load path, a call faults with epx's function and the missing module in the cause (report §12.3), `Fault("foreign function epx:pixmap_create/3: no module epx on the load path")` for `create`. Run with it and without epx's NIF in the `priv` beside it, or with one the host cannot load, a call faults with epx's function and its failed load in the cause (report §12.3), `Fault("foreign function epx:pixmap_create/3: epx's on_load function failed")` for `create`; before the first such call faults, the host writes why on standard error.

In a checkout where `make` has run, the checkout's top holds epx's `ebin` and `priv`, and a run of a program under it, started there, has that `ebin` on its load path as the root package's own (report §11.9). Where `--libs-dir erl` does not put epx's own before it, a call faults as with no NIF, unless the checkout's directory is named `epx` up to its first `-`, the name by which the host finds that `priv`.

Nothing else faults but what §10 and §12 list. A read outside the pixmap or its clip answers as §4 says, and a write outside the clip writes nothing.

## 6. The PPM writer

`toPpm(pixmap)` answers the pixmap as a PPM file in its binary form, `P6`: the text `P6`, a line feed, the width and the height in decimal with a space between them, a line feed, `255` and a line feed, and then the pixels, row by row from the top, each as its red, green and blue bytes. A pixel's alpha is dropped and its color channels are written as they are.

## 7. The context

A context is epx's graphics context, of type `Context`: the colors, the styles and the widths the drawing functions draw with (§9). It is held by epx outside any process, as a pixmap is (§2). A setter changes it in place, and every process that holds it sees the change. `copy` makes a new context with the same keys, which shares nothing with the first. A context lives while a process of its node holds it, and is bound to the node that made it (report §3.8, §3.11).

A context has eight keys, each with a setter and a getter in `Epx.Gc`. A getter answers what its setter last set, or the key's default:

| Key | Setter | Getter | Type | epx's key | Default |
|---|---|---|---|---|---|
| the fill's style | `setFillStyle(context, style)` | `fillStyle(context)` | `Option(Style)` | `fill_style` | `Some(Solid)` |
| the fill's color | `setFillColor(context, color)` | `fillColor(context)` | `Epx.Color` | `fill_color` | opaque red, `rgb(255, 0, 0)` |
| the line's style | `setLineStyle(context, style)` | `lineStyle(context)` | `Style` | `line_style` | `Solid` |
| the line's width | `setLineWidth(context, width)` | `lineWidth(context)` | `Int` | `line_width` | 1 |
| the border's style | `setBorderStyle(context, style)` | `borderStyle(context)` | `Style` | `border_style` | `Solid` |
| the border's color | `setBorderColor(context, color)` | `borderColor(context)` | `Epx.Color` | `border_color` | opaque black, `rgb(0, 0, 0)` |
| the border's width | `setBorderWidth(context, width)` | `borderWidth(context)` | `Int` | `border_width` | 0 |
| the foreground | `setForeground(context, color)` | `foreground(context)` | `Epx.Color` | `foreground_color` | opaque blue, `rgb(0, 0, 255)` |

The defaults are epx's. A width below 0 is 0 (§4), and one above 16,777,216 faults (§10). A color crosses as §3 says, and one with a channel outside 0 to 255 faults (§10).

| Function | epx | What it does |
|---|---|---|
| `create()` | `gc_create/0`, `gc_set/3` | a new context of the defaults, its border placed within what it borders (§8) |
| `copy(context)` | `gc_copy/1` | a new context with the same keys |
| each setter | `gc_set/3` | the key set |
| each getter | `gc_get/2` | the key read |

## 8. Styles

```
export type Style = Solid | Blend | Antialiased
```

A style says how a drawing function writes a pixel in a color. `Solid` writes the color as it is, its alpha among its channels. `Blend` combines the color with the pixel as the operation `SrcBlend` combines a source pixel with a target pixel (§3), except that an opaque color is written as it is, whereas `SrcBlend` may write it one short.

`Antialiased` is `Blend`, except in two places. The first is a line one pixel wide that is neither horizontal nor vertical. Its first pixel is written as `Blend` writes it. From there on, each column of a line wider than it is high, and each row of any other, has the color's alpha shared by two neighboring pixels, or whole in one. The shares are those of a line up to half a pixel beside the one asked, by its slope, and on the other side where the line is drawn from its other end (`epx_bugs.md` 57). The second is the edge of a shape's fill where the border's width is 0, where the first and the last pixel of each row are blended by how much of each the shape covers.

The fill's style is an `Option(Style)`, and `None` is no fill. The line's style and the border's are a `Style`.

A style crosses to epx as a list of atoms: `Solid` as `[solid]`, `Blend` as `[blend]` and `Antialiased` as `[blend, aalias]`. A border's style adds `inside`, which places the border within what it borders (§9), and `create` sets the border's style so. A fill of `None` crosses as `[]`. A style read back is the one whose atoms epx answers, the border's `inside` left out; a list that is none of these faults (§10).

## 9. The drawing functions

A drawing function draws into a pixmap with a context, the pixmap first and the context second, and writes only within the pixmap's clip (§4). It reads the context's keys the table names, and no other:

| Function | epx | Keys read |
|---|---|---|
| `drawPoint(pixmap, context, x, y)` | `pixmap_draw_point/4` | the foreground, the line's style |
| `drawLine(pixmap, context, x1, y1, x2, y2)` | `pixmap_draw_line/6` | the foreground, the line's style and width |
| `drawRectangle(pixmap, context, x, y, width, height)` | `pixmap_draw_rectangle/6` | the fill's style and color, the border's style, color and width |
| `drawEllipse(pixmap, context, x, y, width, height)` | `pixmap_draw_ellipse/6` | the fill's style and color, the border's style, color and width |
| `drawRoundedRectangle(pixmap, context, x, y, width, height, radiusX, radiusY)` | `pixmap_draw_roundrect/8` | the fill's style and color, the border's style, color and width |
| `drawTriangle(pixmap, context, x1, y1, x2, y2, x3, y3)` | `pixmap_draw_triangle/8` | the fill's style and color; with no fill, the foreground and the line's style and width |
| `drawPolygon(pixmap, context, points)` | `pixmap_draw_poly/3` | the fill's style and color; with no fill, the foreground and the line's style and width |

A point is the pixel at `x`, `y`, in the foreground by the line's style.

A line of width 0 draws nothing, and one of width 1 every pixel from `x1`, `y1` to `x2`, `y2`, both ends among them. A line whose two ends are one pixel is a horizontal line of one pixel's length.

A horizontal or vertical line wider than 1 is the rectangle that runs from one end of the line to the other and is the line's width across, `width / 2` of its rows or columns above or left of the line, rounded down. Any other line wider than 1 is a band centered on the line, and which pixels it covers is not stated.

A rectangle is its border and its fill. The border is the outermost pixels of the rectangle, the border's width of them on each side, in the border's color by the border's style; the fill is the rest, in the fill's color by the fill's style. With a fill, a border of width 0 is none. With no fill, the border alone is drawn, one pixel wide where its width is 0. A border wider than the rectangle's width or height writes nothing outside the rectangle.

An ellipse and a rounded rectangle are shapes. A shape is the rectangle at `x`, `y` of `width` and `height` with each corner a quarter of an ellipse of radii `radiusX` and `radiusY`. A radius above half its side, `radiusX` against the width and `radiusY` against the height, is that half, 2.5 for a side of 5. A pixel is within the shape where its center is, the point half a pixel right of and below the pixel's own coordinates.

The shape's border is the shape less the shape inset by the border's width on every side, each radius less the border's width, one below 0 being 0; the fill is the shape within the border. With a fill, a border of width 0 is none. With no fill, the border alone is drawn, one pixel wide where its width is 0. A border whose width doubled reaches the shape's width or height is the whole shape.

An ellipse is the shape whose radii are half its width and half its height. A rounded rectangle's radii are `radiusX` and `radiusY`, one below 0 being 0 as a width or a height is (§4); with both 0 its corners are square. A shape whose width or height is 0 draws nothing, and one of width or height 1 is a line of pixels in the border's color, or in the fill's where there is a fill and no border.

A polygon is the closed figure of its points, each joined to the next and the last to the first. With a fill it is the pixels within the figure by the even-odd rule as epx scans them and the pixels of the edges it draws with no fill, each written once, in the fill's color by the fill's style.

With no fill it is its edges, each a line from point to point in the foreground by the line's style and width, one pixel wide where the width is 0 or 1 as a triangle's edges are. Where the width is at most 1, the pixel at a point is written once; where two edges cross, or the width is above 1, a pixel two edges cover is written by each.

A polygon of no points draws nothing. With a fill, one point is that pixel and two points the line between them, both ends among them, in the fill's color and one pixel wide whatever the line's width; with no fill, one point is a line of no length, that pixel where the line's width is at most 1, and two points the line between them, drawn as an edge is.

A triangle with a fill is, on each row, every pixel from the leftmost to the rightmost of the pixels its three edges draw with no fill, each written once, in the fill's color by the fill's style: one whose corners lie on one row is the line between them, and one whose corners are one pixel is that pixel. With no fill it is its three edges, each a line from corner to corner in the foreground by the line's style, one pixel wide where the line's width is 0 or 1; where the width is at most 1, the pixel at a corner is written twice, by each of the two edges that meet there, and where it is above 1, which pixels the edges cover is not stated.

A drawing function reads each key it needs as it runs, and may read one more than once. A key another process sets meanwhile is read before the change or after it at each read (§2), so that one draw may hold both values, each pixel one of them: a triangle's edges, each by the foreground and the line's style and width as it is drawn; a polygon's edges, each by the foreground and the line's width; and a polygon's fill, each row by the fill's style and color.

Three draws put two reads of one key together into what neither value draws (`epx_bugs.md` 43). A point is blended in one foreground's color by the other's alpha. An ellipse with no fill draws nothing where it reads the border's width above 0 and then 0. A polygon with a fill writes a row as `Solid` does where it reads the fill's style `None` for that row.

## 10. What the context and the drawing functions fault

An argument the library refuses faults the calling process before epx is called (report §7.4), as §5's do:

- a coordinate given to a drawing function outside −16,777,216 to 16,777,216, a polygon's points among them: `Fault("a coordinate is beyond 16777216")`;
- a width or a height given to `drawRectangle`, `drawEllipse` or `drawRoundedRectangle`, or a width given to `setLineWidth` or `setBorderWidth`, above 16,777,216: `Fault("a width or height is beyond 16777216")`;
- a radius given to `drawRoundedRectangle` above 16,777,216: `Fault("a radius is beyond 16777216")`;
- a `Color` with a channel outside 0 to 255, given to `setFillColor`, `setBorderColor` or `setForeground`: `Fault("a channel of a Color is outside 0 to 255")`.

A getter of a style faults with `Fault("the context's style is none of Style's")` on a style that foreign code set and that is none of `Style`'s (§8). Memory the host cannot allocate for a new context faults as a foreign function that raises does, with epx's function in the cause: `Fault("foreign function epx:gc_create/0 raised error:badarg")`, or `epx:gc_copy/1`'s. A function given a context the host has freed faults as one given a freed pixmap does (§5), with epx's function and `badarg` in the cause. A polygon whose points the host cannot allocate faults in the same way, with `epx:pixmap_draw_poly/3`'s, or ends the node with no fault, a crash of epx's own (`epx_bugs.md` 58). Nothing else faults. A filled polygon whose rows' tables the host cannot allocate draws nothing.

## 11. Windows

`Epx.Window` shows pixmaps on the screen, each in a window, through epx's backend, a thread of epx's that draws on the screen. A window is epx's window, of type `Window` (§3). It is held by epx outside any process, as a pixmap is (§2). It lives while a process of its node holds it, and the host frees it and takes it off the screen once none does, as it frees a pixmap (§2); a window still open when the program ends goes with the program. It is bound to the node that made it (report §3.8, §3.11).

| Function | epx | What it does |
|---|---|---|
| `open(x, y, width, height)` | `epx:start/0`, `window_create/4`, `window_attach/1`, `epx_backend:default/0`, `backend_info/2`, `window_adjust/2` | a window at that place and of that width and height on the screen, epx's application started where it is not running |
| `show(window, pixmap)` | those of `showArea`, and `pixmap_info_/2` for the pixmap's width and height | the pixmap within its clip drawn at the same place in the window |
| `showArea(window, pixmap, x, y, width, height)` | `pixmap_info_/2`, `pixmap_attach/1`, `pixmap_draw/8` | the rectangle of the pixmap at `x`, `y`, within its clip, drawn at the same place in the window |
| `close(window)` | `window_adjust/2` | the window taken off the screen |

`open` starts epx's application with `epx:start/0`, which starts it where it is not running and answers at once where it is. It makes the window with no event flag and attaches it to epx's backend, which puts it on the screen. It then reads the backend's name with `epx_backend:default/0` and `backend_info/2`, and faults where it is `none` (§12). It fixes the window's size with `window_adjust/2`'s `min_width`, `max_width`, `min_height` and `max_height`. epx sends the window manager these with the first `show` or `showArea`: from then on it offers no resize, and until then the window may be resized. The first `show` sets it to the size asked.

A window has no title. Its place and its size are asked of the window manager, which may place it elsewhere, or give it another size until the first `show`. A coordinate given to `open` is from −32,767 to 32,767, and a width or a height from 1 to 32,767, one below 1 being 1 (§12). What a window shows where no pixmap was shown in it is not stated.

`showArea` reads whether the pixmap is attached to the backend with `pixmap_info_/2`, attaches it with `pixmap_attach/1` where it is not, and draws the rectangle with `pixmap_draw/8`. A pixmap is attached by the first `show` or `showArea` that shows it and stays attached while it lives.

The rectangle `showArea` shows is cut to the pixmap's clip, the cut moving its place in the window with it, and to the first 32,767 columns and rows, beyond which no window reaches. The pixmap's pixel at `x + i`, `y + j` is drawn at the window's pixel at `x + i`, `y + j`, and a pixel outside the window is not drawn. `show` is `showArea` of the rectangle at `0`, `0` of the pixmap's width and height.

A `show` or a `showArea` that reads the clip half set (§4) may draw pixels outside both clips, and draws none outside the pixmap.

`show` and `showArea` answer once the backend has the request, before the pixels are on the screen, and the backend draws the requests in the order it takes them, each on the screen without a sync. The backend reads the pixmap's pixels when it draws them, so that a write made after `show` answered may be shown, and, since epx takes no lock, a write half done may be seen (§2). A pixmap may be shown in a window by any process that holds both.

The backend draws each request into a copy of the window kept off the screen, `use_off_screen` as epx starts it, and copies the copy to the screen whole. A row shown at a time is so seen without flicker.

A part of a window that was out of sight, covered, minimized or on another workspace, keeps its picture where the display server kept it. Where it did not, the part is white until the next `show` or `showArea` in the window, which brings the whole picture back, one pixel shown being enough. No function tells a program that a part is white.

`close` takes the window off the screen with `window_adjust/2` and not `window_detach/1`, and a window closed while it is on the screen is not brought back. The backend takes the request in its turn, after the rectangles shown before it, and the window stays on the screen until those are drawn. A window closed is epx's until no process holds it: a `show` into it draws into it off the screen, where nothing is seen, and a second `close` does nothing. An `open` after a `close` makes a new window. A window closed while it is minimized stays with the window manager, which may bring it back, white: a `show` into it is then seen, and a `close` takes it off.

`open` makes the window in a process of its own by `Process.run` (report Appendix E.21): the process starts epx's application, makes the window, attaches it, reads the backend, fixes the window's size, and ends with the window as its value. `open` takes nothing into its caller's mailbox, and a fault of that process's faults `open` with its cause unchanged (§12). epx sends what it sends of a window to the process that made it, the close button's `{epx_event, Window, close}` among it whatever the window's flags, and that process has ended, so that no process takes it. The window's close button does nothing, and the window stays on the screen.

epx chooses the backend, and the library does not. Where `EPX_BACKEND` is set to the name of a backend epx was built with, in lower case, that backend is chosen; any other value chooses `none`, the empty one and `X11` among them. On Linux epx is built with `x11`, `xcb`, `fb` and `none`, and with `wayland` where `pkg-config` finds Wayland's headers and `wayland-scanner` is on `PATH`. On Linux, where `EPX_BACKEND` is not set, the backend is X11 where `DISPLAY` is set; otherwise its Wayland backend where `WAYLAND_DISPLAY` is set and it was built with one; otherwise the framebuffer, `/dev/fb0`, where neither is set; and else `none`.

Where epx cannot open the backend it chose, X11 where `DISPLAY` names no X server or the framebuffer where `/dev/fb0` cannot be opened, epx's application starts with no backend, writing a warning of its own on standard error, which the library does not stop, and `open` faults; where epx opens `none`, which shows nothing, `open` faults too (§12). Under `xcb`, where no X server answers, `open` may crash the node, a crash of epx's own, with no fault and nothing on standard error. What a window on the framebuffer or on `xcb` shows is not stated. epx chooses and opens its backend once, when its application starts, so that an `open` that found none faults for as long as the node lives.

A window shows nothing on an X display that is not 24 bits deep. epx writes each error the X server reports on standard error, and the program goes on. Where the X server ends after the node has opened a window, the program ends with status 1, with a line of Xlib's on standard error and no fault.

The copy off the screen takes four bytes a pixel of the X server's memory, and a window whose copy the server cannot allocate shows nothing. Each request costs the backend a copy of the whole window to the screen and a round trip to the X server: requests made faster than the backend draws them wait in epx's queue, and are drawn after the program has gone on.

`make test` runs with or without a display, and no test opens a window that shows. §12's refusals come before epx is called and are tested, those of `showArea` on a window `window_create/4` makes with no display, and so are `open`'s two faults, on epx's backend `none` and on a `DISPLAY` that names no X server; the rest of this section and of §12 is tried by hand before a release (`release.md`). `make probe`, run on a display, opens a window by `open` and makes a second itself, asks epx for a sync of the first and then of the second, and passes where the first message to reach it within 10 seconds is the second's `{epx_event, Window, synced}`. It runs before a release and at each move of epx's pin.

## 12. What the window functions fault

An argument the library refuses faults the calling process before epx is called (report §7.4), as §5's do:

- a coordinate given to `open` outside −32,767 to 32,767: `Fault("a window's coordinate is beyond 32767")`;
- a width or a height given to `open` above 32,767: `Fault("a window's width or height is beyond 32767")`;
- a coordinate given to `showArea` outside −16,777,216 to 16,777,216: `Fault("a coordinate is beyond 16777216")`, and a width or a height above 16,777,216: `Fault("a width or height is beyond 16777216")`.

`show` of a pixmap that foreign code made wider or higher than 16,777,216 faults as `showArea` refuses it, with `Fault("a width or height is beyond 16777216")`.

`open` where epx cannot open the backend it chose faults with epx's cause, `Fault("foreign function epx:window_attach/1 raised error:{no_backend,default}")`, and where epx opened the backend `none` with `Fault("epx opened no backend that shows a window")`. Standard error then carries the fault twice: that of the process that makes the window (§11), and then the caller's. Where another process kills that process, `open` faults with `Fault("Killed")`.

Two processes that make the first `show` of one pixmap at once may each find it not attached, and the second to attach it faults with `Fault("foreign function epx:pixmap_attach/1 raised error:badarg")`, or, rarely, neither faults. Or one may find it attached and have its draw reach the backend before the other's attach, and that show then leaves the window as it was. A program makes a pixmap's first `show` from one process, and shows it from another only once that `show` has answered. A function given a window or a pixmap the host has freed faults as §5 says, with epx's function and `badarg` in the cause. Nothing else faults.

## Glossary

The names that recur across modules, one for each concept, in every module. A name the report states takes the report's; the names of the glossary of Ernest's `guide/style.md` hold here too.

- **pixmap**: a rectangle of pixels held by epx, of type `Pixmap` (§2); many are `pixmaps`. Not `image`, `bitmap`, `canvas`, `pm`.
- **sub-pixmap, parent**: a pixmap `subPixmap` makes over a rectangle of another, sharing its pixels, and that other (§2); many are `sub-pixmaps`. Not `sub`, `view`, `child`, `region`.
- **color**: a `Color`, four channels (§3). Not `pixel` for the value, nor `c`, `col`.
- **channel**: one of a color's four values, `alpha`, `red`, `green` or `blue`, from 0 to 255 (§3). Not `component`.
- **format**: a `Format`, the order of a pixel's bytes (§3). Not `pixelFormat`, `fmt`.
- **backfill**: a `Backfill`, what a scroll leaves in the part it uncovers (§3). Not `fill`, `mode`, `wrap`.
- **area function**: one of the five functions that write a rectangle of a source into a target at a place of their own, `copyArea`, `blendArea`, `fadeArea`, `shadowArea` and `operationArea` (§4). Not `blit`.
- **source, target**: the pixmap a function of two reads and the one it writes; their rectangles' corners are `sourceX`, `sourceY`, `targetX` and `targetY`. Not `src`, `dst`, `destination`.
- **clip**: a pixmap's clip (§4). Not `clipRect`.
- **function, operation**: one of the library's functions, `fill` or `copyArea` (§1), and an `Operation`, one of epx's ways of combining two pixels (§3). Not `operation` for a function.
- **context**: epx's graphics context, a `Context` (§7), which `Epx.Gc` makes, sets and reads; many are `contexts`. Not `gc`, `graphicsContext`: `Gc` is the module's name alone.
- **key**: one of a context's settings, read by the drawing functions and set by `Epx.Gc`'s setters (§7). Not `setting`, `attribute`, `property`.
- **style**: a `Style`, how a drawing function writes a pixel in a color (§8). Not `flags`, `mode`.
- **shape**: an ellipse or a rounded rectangle, the rectangle with each corner a quarter ellipse, which a pixel is within where its center is (§9). Not `figure`, which is a polygon's, nor `form`.
- **fill**: what a rectangle, a rounded rectangle, an ellipse, a triangle or a polygon holds within its border or its edges, and the two keys it is drawn by, the fill's style and color (§9). Not `interior`, `body`.
- **border**: the edge of a rectangle, a rounded rectangle or an ellipse, within it, and the three keys it is drawn by, the border's style, color and width (§9). Not `outline`, `stroke`, `frame`.
- **line**: what `drawLine` draws, and the two keys a line, a point and a triangle's or a polygon's edges are drawn by beside the foreground, the line's style and width (§9). Not `stroke`, `pen`.
- **window**: a window on the screen, of type `Window` in `Epx`, in which a pixmap is shown, and `Epx.Window`, the module of its functions, one name for the two (§11); many are `windows`. Not `win`, `view`, `frame`, `display`, `screen`.

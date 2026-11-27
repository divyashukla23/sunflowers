# 🌻 Code Sunflowers

**Who needs flowers when you can code them?**

A sunflower bouquet painted entirely in code, then redrawn from about 120,000 tiny brush strokes, with glowing "fur" along every edge that ripples as it animates.

No images, no libraries, no build step. Just JavaScript and the HTML Canvas.

![preview](preview.gif)

## Run it

1. Download or clone this repo.
2. Open `index.html` in Chrome, Edge, Safari or Firefox.

That's it. A laptop or desktop works best; phones run a lighter version.

**Click** anywhere to replay the bloom. **Drag and drop** your own image onto the page to paint it in the same style. Photos with a dark or black background work best, because the glow is drawn wherever the subject meets the dark.

## How it works

Everything lives in `index.html`:

1. **Paint the source.** `paintBouquet()` draws three sunflowers, a bud, stems and leaves on a hidden canvas: shaded petals with veins, and seed heads arranged in a golden-angle spiral (the same pattern real sunflowers grow in).
2. **Sample brush strokes.** `setup()` picks about 120k random points on the flowers, stores each one's colour, and works out which way the colour is changing there, so every stroke follows the shape.
3. **Find the edges.** Every point where the flower meets the dark background becomes a strand of fur pointing outward.
4. **Animate.** Each frame, the strokes sway a little, the fur ripples, and faint threads shimmer behind the bouquet. On start, everything blooms from the stems upward.

## Make it yours

- Change the flowers: edit the `sunflower(...)`, `leaf(...)` and `stem(...)` calls at the end of `paintBouquet()`.
- Longer or shorter fur: change `30` in `L=3+e[3]*e[3]*e[3]*30`.
- Slower bloom: change the `5` in `(t - .3) / 5`.

## License

MIT. Use it, remix it, send it to someone. A shout-out to [@insyncwithdivya](https://www.instagram.com/insyncwithdivya/) is appreciated.

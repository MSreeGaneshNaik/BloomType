<p align="center">
  <img src="assets/icon.svg" width="128" height="128" alt="The Jericho petal mark: six white petals on a tomato-red glass tile">
</p>

<h1 align="center">BloomType <sub>by Jericho</sub></h1>

<p align="center">
  Type a word. A garden grows around it.<br>
  Vines climb the letters, flowers open, and the whole poster loops — ready for a reel or your website.
</p>

<p align="center">
  <a href="https://msreeganeshnaik.github.io/BloomType/"><b>Open BloomType</b></a>
</p>

<p align="center">
  <img src="assets/demo.webp" width="100%" alt="The word Growth on a cream poster. Blue vines climb around its letters, weaving over and under the strokes, and red swirl roses sway in a seamless loop.">
</p>

## Try it

Open **[msreeganeshnaik.github.io/BloomType](https://msreeganeshnaik.github.io/BloomType/)**. It runs in your browser: no install, no account, no upload.

## How it works

| You | BloomType |
|---|---|
| Type a word, and press <kbd>Enter</kbd> for a new line | Vines sprout from each letter's own outline, climb it like ivy and weave over and under its strokes |
| Pick a garden | Roses, tulips, daisies, wisteria, blossom, or a mix of all of them |
| Drag **Intensity** | The garden fills in from a few sprigs to overgrown, live, as you drag |
| Press **Regrow garden** | A new random garden at the same intensity, every time |
| Pick a motion, typeface and palette | The poster changes instantly and keeps looping |
| Export | A seamless MP4, every frame as PNG, a still, an HTML page or embed code for your site |

<p align="center">
  <img src="assets/preview.png" width="100%" alt="The BloomType editor. A dark panel on the left holds the word, Regrow garden, the Intensity slider, six garden cards, six typefaces and the motions. On the right the word Growth is wrapped in climbing blue vines and red roses.">
</p>

## Gardens

<p align="center">
  <img src="assets/styles.png" width="100%" alt="The word Bloom in six gardens: roses on black, tulips on butter yellow, daisies on navy, wisteria on cream, blossom on moss green and a mixed garden on dark green.">
</p>

| Garden | What grows |
|---|---|
| **Roses** | Climbing vines with swirl roses, buds and corkscrew tendrils |
| **Tulips** | Tall stems rising out of the letters, broad folded leaves, and cupped tulips, some flame-tipped, some still in bud |
| **Daisies** | Climbing vines with open daisies |
| **Wisteria** | Climbing vines with flower clusters that hang and swing |
| **Blossom** | Angular branches with clusters of five-petal blossom, and petals that fall in every motion |
| **Mixed** | Roses, tulips, daisies, poppies and wisteria together |

## Motions

| Motion | What happens | Loop |
|---|---|---|
| **Static** | A still poster | — |
| **Breathe** | Stems sway and flowers breathe | 3s |
| **Grow & wither** | The garden grows in, blooms, then pulls back | 6s |
| **Typed** | The word types itself out, is cut, and starts again | 5s |
| **Gust** | A gust sweeps across and petals fly | 4s |
| **Reach** | Stems lean toward a moving light; in the editor it follows your cursor | 6s |
| **Scatter** | Flowers bloom and fade at random | 6s |
| **Visitor** | A butterfly flies in, rests on a flower and flies off | 7s |

Every loop is seamless: the last frame flows straight into the first.

**Typefaces:** Newsreader, Playfair Display, Instrument Serif, Fraunces, Bricolage Grotesque and Pinyon Script. Switching typeface re-grows the garden from the new letter shapes.

**Palettes:** Rose noir, Paper, Midnight, Citrus, Orchid, Moss, Tomato and Butter.

## Export

| Format | What you get |
|---|---|
| **MP4** | H.264 at 30 fps, one seamless loop, rendered frame by frame |
| **PNG frames** | Every frame of the loop, zipped |
| **Still PNG** | The frame on screen |
| **HTML file** | A standalone page that draws the poster live, sharp at any size |
| **Embed code** | An HTML snippet or a React component for your own site |

Pick the ratio when you export: **Full** (exactly what you see), **1:1**, **4:5**, **9:16** or **16:9**. Each ratio re-composes the poster for its frame, so nothing is ever cropped. Turn on **Transparent background** to lay a PNG, HTML page or embed over your own design.

### Put it on your website

Open **Export → Embed code**, choose **HTML** or **React**, and press **Copy code**.

- **Webflow, Framer, WordPress or plain HTML:** paste the snippet into an embed or custom HTML block. It scales to its box, pauses when it scrolls off screen, and holds a still frame for visitors who prefer reduced motion.
- **React or Next.js:** save it as `BloomTypePoster.jsx` and render it:

```jsx
import BloomTypePoster from "./BloomTypePoster";

export default function Hero() {
  return <BloomTypePoster style={{ maxWidth: 960, margin: "0 auto" }} />;
}
```

The snippet is self-contained (about 42 KB) and only fetches its typeface from Google Fonts.

## Private by design

BloomType has no server, no account and no analytics. Your word is drawn in your browser and never leaves it. The only outside request is Google Fonts for the typefaces; the two small export libraries ship with the site.

## Shortcuts

| Key | Does |
|---|---|
| <kbd>Space</kbd> | Play or pause |
| <kbd>R</kbd> | Regrow the garden |
| <kbd>\\</kbd> | Hide or show the panel |

## Build from source

```bash
git clone https://github.com/MSreeGaneshNaik/BloomType.git
cd BloomType
npx serve .            # or just open index.html in a browser
```

Then open `/test.html` to run the checks: every garden and motion loops without a seam, embed code survives any word, two embeds on one page stay in their own boxes, saved settings from any version open on a drawn poster, the poster scrolls on phones, and exports load from the site itself.

There is no build step and no framework — one HTML file, about 1,300 lines.

| File | What it does |
|---|---|
| [`index.html`](index.html) | The whole app. `<script id="bloom-engine">` is the engine: letter outlines as distance fields, climbing growth, the flowers, the motions and the renderer. The script after it is the editor: the panel, the live preview and every export. The engine is also what the HTML file and embed code ship. |
| [`test.html`](test.html) | The checks, in one page with no dependencies |
| [`assets/`](assets) | The Jericho petal mark as a vector (`icon.svg`, also the favicon) and a 1024 px PNG, plus the README media: a retina screenshot, a supersampled garden grid and the demo as a full-colour animated WebP |
| [`assets/vendor/`](assets/vendor) | The two export libraries, pinned and unmodified with their licences: fflate 0.8.2 (zip) and mp4-muxer 5.1.3 (MP4). They load only when you export |
| [`.nojekyll`](.nojekyll) | Tells GitHub Pages to serve the files as they are |

## Good to know

- Up to three lines of 16 characters; press <kbd>Enter</kbd> for a new line. Emoji are not allowed.
- Your last word, garden and settings are remembered in your browser.
- MP4 export needs WebCodecs (current Chrome, Edge, Safari and Firefox). Browsers without it record the loop in real time instead: a WebM, or an MP4 in Safari.
- On a phone, swipe over the poster to scroll to the controls, or tap it to type.
- Lighthouse, measured locally: Performance 95+ on mobile and 100 on desktop; Accessibility, Best Practices and SEO 100.
- Hosted on GitHub Pages from the `main` branch.

## Credits

BloomType is made by Jericho, and the petal mark is Jericho's. The idea of flowers growing around typed words was inspired by Type Garden. BloomType is an independent, from-scratch implementation; no code from Type Garden was used. Typefaces come from Google Fonts, and the MP4 and zip exports use mp4-muxer and fflate (both MIT, bundled in `assets/vendor/`).

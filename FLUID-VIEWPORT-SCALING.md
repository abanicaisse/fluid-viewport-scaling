# Fluid Viewport Scaling — How cubezoo.co.za keeps perfect proportions on any screen

## The problem you saw

When you zoomed your browser out to 25% (to simulate a huge monitor):

- **cubezoo** — every element stayed in exactly the same proportion. The page
  just looked like a bigger version of itself. Text was still readable relative
  to everything around it.
- **Your site** — the layout stayed locked at its pixel sizes, so the content
  looked tiny and lost in a sea of whitespace.

The difference is **which CSS unit the sizes are written in.**

---

## Why your site behaves differently

Most sites size things in **fixed units** — `px` (and `rem`, which is just a
fixed multiple of the 16px root font). A fixed unit means "always this many
hardware-ish pixels, no matter how wide the window is."

```css
.title   { font-size: 48px; }     /* always 48px            */
.section { padding: 80px; }       /* always 80px            */
.card    { width: 360px; }        /* always 360px           */
```

When you zoom out to 25%, the browser reports a viewport that is **4× wider in
CSS pixels**. Your `48px` title is still `48px`, so it now occupies a *quarter*
of its old share of the screen → it looks tiny. The layout is "anchored" to
absolute sizes, so making the canvas bigger just exposes more empty space.

> Note: zooming and ultra-wide monitors are the same situation to CSS — both
> just mean "the viewport is very wide in CSS pixels." So a site that survives
> 25% zoom is the same site that looks right on a 49" ultrawide.

---

## What cubezoo does instead: size everything in `vw`

`1vw` = **1% of the viewport width.** It is a *relative* unit — its pixel value
changes as the window changes.

cubezoo writes **practically every dimension** — font sizes, padding, margins,
widths, heights, gaps, border-radius, even `1px` borders — in `vw`. I confirmed
this in their stylesheet: **1,514 `vw` values, and zero `clamp()`**.

Because every size is a percentage of the window width, the whole page scales
**together and linearly** with the window. Make the window 4× wider → every
single value becomes 4× larger → the proportions are byte-for-byte identical.
That is the "stays the same at 25% zoom" effect.

### The conversion rule

They design the page on a **fixed pixel canvas** — a 1920px-wide mockup — and
convert each pixel measurement to `vw` with one formula:

```
vw value  =  ( designPx  ÷  canvasWidth )  ×  100
```

Examples from their actual CSS (canvas = 1920):

| In the mockup | Formula              | In their CSS              |
|---------------|----------------------|---------------------------|
| 20px          | 20 / 1920 × 100      | `font-size: 1.0416667vw`  |
| 120px         | 120 / 1920 × 100     | `font-size: 6.25vw`       |
| 192px         | 192 / 1920 × 100     | `font-size: 10vw`         |

Those ugly decimals are the giveaway that the values were **generated** from a
px design, not hand-typed.

---

## The cleaner way to write it (used in `index.html`)

Typing `calc(designPx / 1920 * 100)` everywhere is error-prone. Define **one
custom property** that means "the size of one design-pixel right now":

```css
:root {
  --vw: calc(100vw / 1920);   /* 1920 = your desktop design canvas */
}
```

Then every value is just the mockup number times that property:

```css
.hero h1     { font-size: calc(132 * var(--vw)); }  /* the 132px headline */
.section     { padding-top: calc(110 * var(--vw)); }
.card        { border-radius: calc(24 * var(--vw)); }
.shell       { width: calc(1680 * var(--vw)); }
```

This is self-documenting: anyone reading `calc(132 * var(--vw))` instantly knows
"that was 132px in the Figma file." It is mathematically **identical** to
cubezoo's baked-in decimals — `132 * (100vw / 1920)` *is* `6.875vw`.

---

## Handling phones and tablets: switch the canvas at breakpoints

If you only ever scaled the 1920 desktop design down, a phone would get a
desktop layout shrunk to thumbnail size — unreadable. So you do **two** things
at each breakpoint:

1. **Re-point `--vw` at a smaller design canvas** (a 430px phone mockup, an
   834px tablet mockup), so design-pixels are measured against the device you're
   actually on.
2. **Reflow the layout** — collapse multi-column grids to single column, hide
   the desktop nav, etc.

```css
/* tablet: design canvas becomes 834px */
@media (max-width: 1199px) {
  :root { --vw: calc(100vw / 834); }
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* phone: design canvas becomes 430px */
@media (max-width: 639px) {
  :root { --vw: calc(100vw / 430); }
  .grid    { grid-template-columns: 1fr; }
  .hero h1 { font-size: calc(74 * var(--vw)); }  /* 74px on the 430 canvas */
}
```

Within each range the design stays perfectly proportional; at the breakpoints it
"jumps" to a layout shaped for that device class. This is exactly cubezoo's
structure — their `vw` values live inside Bootstrap's
`min-width: 1200px` / `576px` media queries, each with its own design canvas.

---

## Try it yourself

1. Open `index.html` in a browser.
2. Zoom to **25%** (Cmd/Ctrl + minus a few times) — notice the layout is an
   identical, smaller copy of itself, just like cubezoo. Nothing reflows, nothing
   gets lonely in whitespace.
3. Zoom to **200%** — still proportional, just bigger.
4. Now drag the window narrow past ~1200px and ~640px — watch the **layout
   reflow** at the breakpoints (columns collapse, nav turns into a ☰).

---

## How to apply it to your own designs — a checklist

1. **Pick a design canvas width** that matches your mockup (commonly 1920, 1512,
   or 1440 for desktop).
2. **Add the helper** to `:root`:
   `--vw: calc(100vw / <canvasWidth>);`
3. **Write every dimension** as `calc(<designPx> * var(--vw))` — font-size,
   padding, margin, width, height, gap, border-radius, top/left, even borders.
   *Be consistent:* one stray `px` size will refuse to scale and break the
   illusion.
4. **Add breakpoints** that (a) repoint `--vw` to a tablet/phone canvas and
   (b) reflow the layout.
5. **Keep `line-height` unitless** (e.g. `1.5`) — it already scales with the
   font-size, no `vw` needed.
6. **Images:** give the wrapper a `vw` height and use
   `img { width:100%; height:100%; object-fit:cover; }`.

### Want a fast way to convert a whole existing stylesheet?
Use Sass/PostCSS with a function so you keep typing px in source:

```scss
@function vw($px, $canvas: 1920) { @return #{math.div($px, $canvas) * 100}vw; }
.title { font-size: vw(132); }   // compiles to 6.875vw
```

(This is essentially how cubezoo's build produced those long decimals.)

---

## Trade-offs — read before you ship

Pure `vw` scaling is a deliberate choice with real downsides. Know them:

| ✅ Strength | ⚠️ Cost |
|------------|---------|
| Pixel-perfect proportions at **any** width / zoom level. | Text **never stops growing** — on a 50" display the headline can become enormous. cubezoo accepts this; it's the price of the effect you liked. |
| One mental model: "everything is a % of width." | It **ignores the user's browser font-size / zoom-for-readability preference**, which `rem`-based sizing respects. This is an **accessibility regression** for low-vision users. |
| No min/max breakpoints needed for *sizing* (only for layout). | Tying text size to **width** means a short, wide window can yield oversized text and vice-versa. |

### The middle-ground alternative: `clamp()`
If you want *most* of the fluidity but with safety rails, `clamp()` fluid-scales
between a floor and a ceiling and respects `rem`:

```css
/* min 32px · scales with viewport · never exceeds 132px */
font-size: clamp(2rem, 6.875vw, 132px);
```

cubezoo chose **not** to do this — they wanted the design to scale forever and
look identical at every size, which is precisely the behaviour you were chasing.
Use pure `vw` (like the demo) when "looks identical at any scale" is the goal;
reach for `clamp()` when accessibility and a sane maximum matter more.

---

## One-paragraph summary

cubezoo designs on a fixed 1920px canvas and writes **every** measurement as
`vw` — `(designPx ÷ 1920) × 100` — so the entire page is expressed as
percentages of the window width and therefore scales as one rigid, perfectly
proportional unit at any zoom or monitor size. They swap to narrower design
canvases (and reflow the layout) at breakpoints for tablet and phone. Your site
looked tiny at 25% zoom because it's sized in fixed `px`/`rem`, which don't grow
with the window. Switch your sizes to the `calc(designPx * var(--vw))` pattern in
`index.html` and you get the same behaviour.

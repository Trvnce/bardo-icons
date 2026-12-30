# Bardo Icons

The icon set of Bardo, a Plex client for film lovers: 122 still icons and 34 animated ones, all plain SVG.

![Animated icons](preview/animated.svg)

## What's inside

| Folder | Contents |
|---|---|
| [`icons/`](icons) | Still icons. Those with two states come as `-outline` and `-solid`. |
| [`animated/`](animated) | Self-contained animated SVGs. No JavaScript, no CSS, no dependencies. |

Every icon is drawn on a 24 × 24 grid with a 1.75 stroke, round caps and continuous-curvature corners, and takes its color from `currentColor`.

## Usage

Inline the SVG to color it from CSS:

```html
<span style="color: #e0e0e0">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">…</svg>
</span>
```

An `<img>` works too, animations included, but `currentColor` is then black:

```html
<img src="animated/home.svg" width="24" height="24" alt="Home">
```

The animated icons loop with a pause between gestures. To play one once, inline it and replace `repeatCount="indefinite"` with `repeatCount="1"`. To honor `prefers-reduced-motion`, show the still icon instead.

The cut-outs in some animated icons use `id`s. If you inline the same file twice on a page, both copies share them, which is fine as long as neither is hidden with `display: none`.

## All still icons

![Still icons](preview/icons.svg)

## License

[MIT](LICENSE). The Bardo name and logo are not part of this set.

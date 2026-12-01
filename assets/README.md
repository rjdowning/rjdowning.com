# Background and video assets

Generated locally by `/workspace/rjdowning-site-tools/make-bg.sh` and `make-video.sh`. Sources live in `/workspace/rjdowning-site-tools/src/` (copies; do not edit the originals in `/workspace/tattoo/`).

## Hero stills

Switch the page hero with the `data-hero` attribute on `<html>` (`back` or `armsout`).

| Prefix | Desktop (2560×1440, no crop) | Mobile |
|--------|------------------------------|--------|
| `bg-back` | `bg-back-desktop.{webp,jpg}` | `bg-back-mobile.{webp,jpg}` — 1200×1600, 3:4 center crop of the full frame (wings and 11 dots in frame) |
| `bg-armsout` | `bg-armsout-desktop.{webp,jpg}` | `bg-armsout-mobile.{webp,jpg}` — 1600×900, landscape scaled with no crop (hands, saucer, and bolt in frame) |

A 3:4 center crop of the arms-out full frame cuts the hands, so that variant does not use one.

Regenerate:

```
/workspace/rjdowning-site-tools/make-bg.sh src/web-bg-landscape.png src/web-bg-full.png /workspace/rjdowning-site/assets --prefix bg-back
/workspace/rjdowning-site-tools/make-bg.sh src/web-bg-arms-out-landscape.png src/web-bg-arms-out-full.png /workspace/rjdowning-site/assets --prefix bg-armsout --mobile-from landscape
```

## Videos

`video/progression-back.{mp4,webm}` and `video/progression-canvas.{mp4,webm}`, plus `-poster.jpg` for each.

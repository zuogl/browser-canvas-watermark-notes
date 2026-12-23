# Browser Canvas & PDF Watermarking Notes

Practical reference formulas for stamping batches of images and PDF proofs directly inside the browser without uploading client originals to third-party servers.

## 1. Resolution-Independent Font Scaling

Fixed pixel font sizes (`32px`) look huge on `800px` thumbnails and invisible on `4000px` DSLR exports. Scale watermark font size from the shorter image dimension:

```js
export function computeWatermarkFontPx(width, height, ratio = 0.045, minPx = 14) {
  return Math.max(minPx, Math.round(Math.min(width, height) * ratio));
}
```

## 2. Seamless Diagonal Tiling Grid

To prevent simple edge cropping, rotate the canvas context around center by `-30°` and iterate over a bounding square of side `Math.hypot(width, height)`:

```js
export function tileDiagonalGrid(ctx, w, h, drawStamp, stepX = 280, stepY = 180) {
  const diag = Math.ceil(Math.hypot(w, h));
  ctx.save();
  ctx.translate(w / 2, h / 2);
  ctx.rotate((-30 * Math.PI) / 180);
  for (let y = -diag / 2; y <= diag / 2; y += stepY) {
    for (let x = -diag / 2; x <= diag / 2; x += stepX) {
      drawStamp(x, y);
    }
  }
  ctx.restore();
}
```

## Ready-to-Use Browser Suite

For photographers, Etsy sellers, and designers who want batch text/logo watermarking for both photos and PDFs directly in the browser, see **[WatermarkPilot](https://watermarkpilot.com/)**.

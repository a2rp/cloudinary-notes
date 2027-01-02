# Chapter 025 - Create Responsive Image Breakpoints

## What a responsive image does

A responsive image gives the browser choices at different display widths. A phone may need a 400-pixel image, while a wide desktop card may need a 1000-pixel image. Sending the same very large file to every device wastes download time and data.

A breakpoint is a width threshold at which a layout changes. Image candidates are related but are not always identical to CSS breakpoints. A browser uses the element's rendered width, device pixel ratio, and the `sizes` hint to select an appropriate source.

## Create a set of width candidates

For a content image, a project could generate candidates at 320, 640, 960, and 1280 pixels. These are examples. Choose a small set based on the actual layouts and avoid generating dozens of nearly identical variants.

```js
import { limitFit } from "@cloudinary/url-gen/actions/resize";

const candidateWidths = [320, 640, 960, 1280];

function imageAddressAtWidth(cloudinary, publicId, width) {
  return cloudinary
    .image(publicId)
    .resize(limitFit().width(width))
    .toURL();
}
```

The same original can produce each candidate. A limit-fit mode avoids enlarging a source smaller than the requested width.

## Build a `srcset`

The `w` descriptor tells the browser the intrinsic width of each candidate. The `sizes` attribute estimates how wide the image will appear in the layout.

```js
function buildSrcSet(cloudinary, publicId, widths) {
  return widths
    .map((width) => `${imageAddressAtWidth(cloudinary, publicId, width)} ${width}w`)
    .join(", ");
}

const srcSet = buildSrcSet(cloudinary, "articles/garden/cover", candidateWidths);
```

A plain HTML example:

```html
<img
  src="generated-640-pixel-image"
  srcset="generated-320-pixel-image 320w, generated-640-pixel-image 640w, generated-960-pixel-image 960w, generated-1280-pixel-image 1280w"
  sizes="(max-width: 700px) 100vw, 700px"
  width="700"
  height="470"
  alt="Garden beds arranged in rows"
>
```

The source in `src` is a fallback. The browser uses `srcset` and `sizes` when supported.

## Understand `sizes`

If an image fills the viewport on small screens but stays inside a 700-pixel article column on larger screens, this is a useful estimate:

```html
sizes="(max-width: 700px) 100vw, 700px"
```

It means the image is expected to use the viewport width up to 700 pixels and a maximum of 700 pixels above that. If your design has a sidebar or grid, describe the actual rendered width rather than copying this example.

## Account for high-density screens

A device with a high pixel ratio may need more image pixels than its CSS width. The browser can use the width candidates and pixel ratio to select a larger version. Do not automatically multiply every candidate by a large constant. Measure the visual quality and transfer size.

## Responsive breakpoints versus art direction

`srcset` with width candidates provides different resolutions of the same composition. Art direction uses different crops or compositions for different screen sizes. For example, a wide desktop hero may use a landscape image, while a narrow mobile hero may use a portrait crop. The HTML `picture` element can provide different sources when the composition needs to change.

## Exercise 1: Pick useful candidates

A content image is usually displayed between 360 and 900 CSS pixels wide. Choose a small set of candidate widths.

### Example answer

Use 400, 640, and 960 pixels. The 400 candidate suits narrow screens, 640 covers medium layouts, and 960 covers the widest expected image. Test with actual device widths and adjust as needed.

## Exercise 2: Explain `sizes`

Why is `sizes="100vw"` inaccurate for an image displayed in a centered column that never exceeds 720 pixels?

### Answer

It tells the browser the image will be as wide as the viewport, even when the actual element is capped at 720 pixels. The browser may download a larger candidate than necessary. Describe the column limit in `sizes`.

## Exercise 3: Choose responsive strategy

A hero image needs a different subject crop on phones and desktops. Is changing only the candidate width enough?

### Answer

No. Width candidates preserve a composition. For a different crop or composition, provide art-directed sources for the relevant layout sizes.

## Coding challenge: create image source candidates

Write a helper that validates widths, generates a fallback source and a width-descriptor source set, and returns a suitable `sizes` hint.

### Solution

```js
function createResponsiveImage(cloudinary, publicId, widths, sizes) {
  if (!publicId || !Array.isArray(widths) || widths.length === 0) {
    throw new Error("A public ID and at least one width are required");
  }

  const validWidths = [...new Set(widths)]
    .filter((width) => Number.isInteger(width) && width > 0)
    .sort((a, b) => a - b);

  if (validWidths.length === 0) {
    throw new Error("Provide positive integer widths");
  }

  const src = imageAddressAtWidth(cloudinary, publicId, validWidths[1] ?? validWidths[0]);
  const srcSet = validWidths
    .map((width) => `${imageAddressAtWidth(cloudinary, publicId, width)} ${width}w`)
    .join(", ");

  return { src, srcSet, sizes };
}

const responsive = createResponsiveImage(
  cloudinary,
  "articles/garden/cover",
  [320, 640, 960],
  "(max-width: 700px) 100vw, 700px",
);
```

The helper removes duplicate and invalid widths. Its caller still needs to choose the correct `sizes` value and provide meaningful alternative text and dimensions.

## Key takeaways

- Responsive image candidates help match downloaded pixels to displayed size.
- `srcset` describes candidate widths and `sizes` estimates rendered width.
- Keep candidate sets small and based on real layouts.
- Use art direction when the composition itself changes.
- Browser selection depends on layout and device, so test at multiple widths.

## References

- [Cloudinary responsive images](https://cloudinary.com/documentation/responsive_images)

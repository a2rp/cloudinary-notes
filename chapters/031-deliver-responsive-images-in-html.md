# Chapter 031 - Deliver Responsive Images in HTML

## Let the browser choose an image candidate

A responsive image lets a browser choose from several versions based on the layout and device. The `srcset` attribute lists candidates. The `sizes` attribute describes the expected rendered width. The browser can then request a candidate that fits the current view.

The image candidates can be generated from one Cloudinary original. Chapter 025 showed how to create width candidates; this chapter focuses on using them correctly in HTML.

## Use `srcset` and `sizes`

```html
<img
  src="generated-640-pixel-image"
  srcset="generated-320-pixel-image 320w, generated-640-pixel-image 640w, generated-960-pixel-image 960w, generated-1280-pixel-image 1280w"
  sizes="(max-width: 700px) 100vw, 700px"
  width="700"
  height="470"
  alt="Garden beds arranged in rows"
  loading="lazy"
  decoding="async"
>
```

The candidate addresses above are placeholders, not reference links. Replace them with addresses created by your SDK or server. The width and height should match the source ratio or the intended display box.

## Use `<picture>` for art direction

Sometimes a mobile layout needs a different crop, not just a smaller version. The `picture` element can provide a portrait crop on a narrow viewport and a landscape crop on a wide one.

```html
<picture>
  <source
    media="(max-width: 600px)"
    srcset="generated-portrait-crop"
  >
  <source
    media="(min-width: 601px)"
    srcset="generated-landscape-crop"
  >
  <img
    src="generated-fallback-image"
    width="1200"
    height="700"
    alt="Hiker standing beside a mountain lake"
  >
</picture>
```

The fallback `img` is required and carries the alternative text. Use `<picture>` for a meaningful composition change. Use `srcset` alone when only resolution changes.

## Loading behavior

- Use `loading="lazy"` for images below the initial visible area.
- Avoid lazy-loading the main hero image if it is likely to be the largest visible content.
- `decoding="async"` can let the browser decode an image without blocking other work.
- A high-priority hero may use `fetchpriority="high"` when appropriate.

Do not mark every image as high priority. Too many high-priority requests compete with each other.

## Provide dimensions and alt text

Width and height help the browser reserve layout space before download, reducing page movement. Alternative text should communicate the image's useful content. For a decorative image, use an empty alt value so it does not add redundant speech.

A product example:

```html
<img
  src="generated-product-thumbnail"
  width="360"
  height="270"
  alt="Blue canvas backpack, front view"
  loading="lazy"
>
```

If the product name is already in the adjacent heading, the alt text can describe only meaningful visual details instead of repeating the full heading.

## Check that `sizes` matches CSS

If the image uses a grid with two columns on tablets and four columns on desktops, its actual width may be much smaller than the viewport. A `sizes` value that always claims `100vw` can make the browser download too large a candidate.

```html
sizes="(max-width: 640px) 100vw, (max-width: 1000px) 50vw, 25vw"
```

This is only an example. Calculate the value from your layout's real content width, gaps, and columns.

## Exercise 1: Pick a loading strategy

1. A hero image at the top of the page.
2. A review avatar far below the first screen.
3. A decorative texture that conveys no information.

### Answer

1. Load normally and consider high priority if it is important to the initial view.
2. Lazy-load it.
3. Use an empty alt value. Lazy-load it if it is below the initial viewport.

## Exercise 2: Correct the `sizes` hint

A product grid has four equal columns on a wide desktop and one column on a narrow phone. Why might `sizes="100vw"` be wasteful on desktop?

### Answer

Each card occupies only about one quarter of the content width, so a full viewport candidate is likely much larger than needed. Describe the one-column and four-column layout in the sizes hint, including the container's maximum width if applicable.

## Exercise 3: Choose `srcset` or `<picture>`

A landscape image is simply displayed at different sizes on desktop and mobile. The same landscape subject remains appropriate. Which element is simpler?

### Answer

Use `srcset` and `sizes`, because only resolution needs to change. Use `<picture>` when the crop or composition should change.

## Coding challenge: create an accessible image element description

Write a helper that returns the attributes for a lazy product-card image with a descriptive alt value and responsive source data.

### Solution

```js
function productImageAttributes({ src, srcSet, alt, width, height }) {
  if (!src || !srcSet || !Number.isInteger(width) || !Number.isInteger(height)) {
    throw new Error("Image sources and integer dimensions are required");
  }

  return {
    src,
    srcSet,
    sizes: "(max-width: 700px) 100vw, 33vw",
    alt: alt || "",
    width,
    height,
    loading: "lazy",
    decoding: "async",
  };
}
```

The caller should pass useful alt text based on the image's purpose. The fallback to an empty string is suitable only for decorative or redundant imagery, not as an excuse to omit descriptions from meaningful images.

## Key takeaways

- `srcset` and `sizes` help browsers choose an efficient image candidate.
- Use `<picture>` when the composition changes across layouts.
- Reserve layout space with dimensions and provide appropriate alt text.
- Lazy-load below-the-fold media, not automatically every image.
- Keep loading priority limited to the content that matters immediately.

## References

- [Cloudinary responsive HTML images](https://cloudinary.com/documentation/responsive_html)

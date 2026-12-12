# Chapter 027 - Apply Effects, Borders, and Backgrounds

## Add a visual treatment at delivery time

A transformation can do more than resize an image. It can add a border, round corners, adjust color, blur details, or place a background behind transparent content. The source remains available so the application can request a different treatment later.

Apply only effects that serve the design. A small border can make a thumbnail readable on a similar background. A blurred image may be useful as a decorative backdrop, but blur can make important information inaccessible.

## Add a border

A border transformation can create a visible edge around an asset. A conceptual transformation string might include a border color and thickness:

```js
const bordered = cloudinary
  .image("products/ceramic-cup/main")
  .addTransformation("bo_4px_solid_rgb:dddddd");

const address = bordered.toURL();
```

Transformation syntax can encode colors and special characters. Use an SDK action where available, and test the generated result for the installed SDK version.

## Round image corners

```js
const rounded = cloudinary
  .image("profiles/team/member-4")
  .addTransformation("r_24");
```

A CSS `border-radius` can also round the displayed element without creating a new transformed derivative. Prefer CSS for a purely layout-level effect, and use a media transformation when the rounded result itself is required as the delivered asset.

## Adjust color and blur

```js
const grayscale = cloudinary
  .image("articles/history/cover")
  .addTransformation("e_grayscale");

const softBackdrop = cloudinary
  .image("events/summer/banner")
  .addTransformation("e_blur:600");
```

The blur strength and effect names are examples of transformation syntax. Use the currently supported values for your account and inspect the result before using it in the interface. Never blur text or controls that a person needs to read or operate.

## Add a background to transparent artwork

A transparent logo can be placed on a solid background when the destination format or layout needs one. Choose a background color that meets contrast requirements and does not alter the intended brand colors.

```js
const logoOnLight = cloudinary
  .image("brand/mark")
  .addTransformation("b_rgb:ffffff");
```

If the delivered file format does not support transparency, a background may be necessary. If the page already supplies a CSS background, avoid generating an unnecessary transformed version.

## Chain effects with resizing

```js
const cardPreview = cloudinary
  .image("events/summer/banner")
  .addTransformation("c_fill,w_480,h_320,g_auto")
  .addTransformation("r_16")
  .addTransformation("e_brightness:5");
```

The order matters. Crop first to choose the visible content, then round corners or adjust appearance. A stronger brightness or blur can make the result poor, so keep values modest and test real images.

## Keep effects intentional and accessible

- Maintain enough contrast between the image and surrounding text.
- Do not use color alone to communicate status.
- Provide a separate text label for meaningful information in an image.
- Make sure decorative effects do not hide important content.
- Respect reduced-motion and contrast settings in the page design.
- Use CSS for effects that do not need to change the delivered media.

## Exercise 1: Choose media transformation or CSS

1. A card needs a 12-pixel corner radius as part of the component design.
2. A downloadable thumbnail must itself have permanently rounded corners.
3. A transparent logo is shown against the page's existing solid background.

### Answer

1. CSS is usually simpler because the radius belongs to the component display.
2. A media transformation can create the rounded file if the output itself needs those pixels.
3. Use the existing CSS background. A media background transformation is unnecessary unless the asset must be flattened.

## Exercise 2: Review the backdrop

A developer uses a very strong blur behind white text but provides no overlay or background contrast. What should be checked?

### Answer

Check contrast over the entire image area and ensure the text remains readable for different source images. Use a consistent overlay or solid background, verify the text contrast, and do not depend on blur alone.

## Exercise 3: Sequence the chain

You need a square crop with rounded corners and a subtle grayscale effect. Give a reasonable order.

### Answer

First crop to the square dimensions, then round the corners, then apply the grayscale effect. The exact result should be tested because chain behavior and effects can interact.

## Coding challenge: permit only known visual styles

Create a helper that maps a small style name to a known transformation. Do not accept an arbitrary transformation string from the user.

### Solution

```js
const visualStyles = {
  standard: [],
  soft: ["r_16"],
  monochrome: ["e_grayscale"],
};

function buildStyledImage(cloudinary, publicId, styleName) {
  const steps = visualStyles[styleName];
  if (!steps) throw new Error("Unknown image style");

  const image = cloudinary.image(publicId);
  for (const step of steps) {
    image.addTransformation(step);
  }
  return image.toURL();
}
```

The application exposes three known styles rather than letting an untrusted visitor request any effect. A real project can use SDK action builders for the allowed effects.

## Key takeaways

- Effects can be applied at delivery without replacing the original.
- Borders, backgrounds, rounding, color effects, and blur should support the design.
- Use CSS when an effect belongs only to a page element.
- Order transformation steps deliberately and test them with representative assets.
- Keep contrast and content readability in mind.

## References

- [Cloudinary image transformations](https://cloudinary.com/documentation/image_transformations)

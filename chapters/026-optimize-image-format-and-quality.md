# Chapter 026 - Optimize Image Format and Quality

## Why format and quality matter

An image that looks sharp but takes too long to download can make a page feel slow. A compressed image that looks visibly damaged also creates a poor experience. Format and quality choices balance visual appearance with bytes transferred.

Cloudinary can select a delivery format and quality automatically. Automatic format selection can choose a suitable encoding based on browser support and account configuration. Automatic quality selects a compression level intended to reduce file size while keeping acceptable visual quality.

## Request automatic format and quality

The JavaScript URL-generation SDK provides convenience methods for format and quality:

```js
const optimizedImage = cloudinary
  .image("articles/garden/cover")
  .format("auto")
  .quality("auto");

const address = optimizedImage.toURL();
```

Automatic delivery may produce different formats for different clients. The browser does not need the original file extension to remain the delivered format.

## Request a specific format when needed

A project may have a requirement for a particular format, such as a PNG where transparency must remain. You can choose an explicit format:

```js
const transparentLogo = cloudinary
  .image("brand/mark")
  .format("png");
```

A JPEG generally does not preserve transparency. Use an appropriate format for the content and test browser support if you target specialized formats.

## Understand quality settings

- **Automatic quality**: Lets the service choose a balance based on the image and delivery context.
- **Explicit quality**: Gives a predictable compression setting when the product has a known requirement.
- **Lossless or near-lossless choice**: Can be important for logos, diagrams, or assets that need precise pixel fidelity.

A lower quality value usually means more compression and a smaller file, but the visual result depends on the source. Photos, screenshots, text-heavy diagrams, and gradients react differently. Always inspect representative assets.

## Combine optimization with dimensions

Resizing to the rendered area usually saves more bytes than sending a huge original and only shrinking it with CSS. Combine a size appropriate to the layout with format and quality selection.

```js
import { fill } from "@cloudinary/url-gen/actions/resize";

const productCard = cloudinary
  .image("products/desk-lamp/main")
  .resize(fill().width(360).height(270))
  .format("auto")
  .quality("auto");
```

A 360 by 270 card does not need a 4000-pixel original delivered to every screen. Select sizes based on responsive layout and device pixel needs.

## Test size and appearance

For a representative group of images, compare:

1. The original and optimized dimensions.
2. The generated file size.
3. Text clarity and edge quality.
4. Transparency and color gradients.
5. How the image looks on a narrow screen and a large display.

Do not optimize only one photograph. A logo or a screenshot may require different settings from a product photo.

## Exercise 1: Choose format behavior

1. Product photos with no transparency and visitors using different browsers.
2. A logo with a transparent background that must remain sharp.
3. A screenshot containing small text.

### Answer

1. Automatic format and quality are a useful starting point.
2. Use a format that preserves transparency and inspect the result.
3. Test automatic and explicit settings carefully because compression can make small text blurry. A higher quality or lossless option may be appropriate.

## Exercise 2: Find the wasted bytes

A 500-pixel card downloads a 3000-pixel image, and CSS displays it at 500 pixels. What should change?

### Answer

Generate a suitable transformed candidate near the rendered size, with enough pixels for the device's display density. Add automatic format and quality as a starting optimization, then inspect the result.

## Exercise 3: Is automatic always best?

A transparent brand logo becomes visually incorrect after an optimization change. What should you check?

### Answer

Check the chosen output format and transparency support, quality settings, and whether the transformation altered colors or dimensions. Use an explicit format or quality when a documented visual requirement needs it.

## Coding challenge: build an optimized card image

Create a helper that builds a fill-cropped card image, requests automatic format and quality, and returns its generated address.

### Solution

```js
import { fill } from "@cloudinary/url-gen/actions/resize";

function optimizedCardAddress(cloudinary, publicId) {
  if (!publicId) throw new Error("A public ID is required");

  return cloudinary
    .image(publicId)
    .resize(fill().width(360).height(270))
    .format("auto")
    .quality("auto")
    .toURL();
}

const address = optimizedCardAddress(cloudinary, "products/mug/main");
```

The dimensions match a 4:3 card. If a different page has a different layout, create a separate known preset rather than using the card transformation everywhere.

## Key takeaways

- Smaller appropriate images can improve transfer time.
- Automatic format and quality are useful defaults, not a substitute for visual review.
- Preserve transparency and text clarity when choosing output format and compression.
- Combine size, crop, format, and quality based on the actual component.
- Measure both file size and appearance across representative media.

## References

- [Cloudinary image optimization](https://cloudinary.com/documentation/image_optimization)

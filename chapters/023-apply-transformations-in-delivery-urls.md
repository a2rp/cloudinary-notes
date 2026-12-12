# Chapter 023 - Apply Transformations in Delivery URLs

## What a transformation changes

A transformation is a set of instructions applied when media is delivered. It can change dimensions, crop, format, quality, rotation, color, or composition. The uploaded original can remain unchanged, so the same asset can support several page designs.

A transformation should solve a display need. For a catalog card, that might mean a square crop. For a full-width article image, it might mean proportional resizing without enlargement. Avoid transforming media without understanding the visual result.

## Use transformation actions in the URL SDK

```js
import { Cloudinary } from "@cloudinary/url-gen";
import { fill } from "@cloudinary/url-gen/actions/resize";

const cloudinary = new Cloudinary({
  cloud: { cloudName: "your_cloud_name" },
});

const cardImage = cloudinary
  .image("products/desk-lamp/main")
  .resize(fill().width(360).height(270));

const generatedAddress = cardImage.toURL();
```

The generated address includes the transformation. The SDK allows code completion and reduces manual syntax errors.

## Use a raw transformation string when needed

A transformation string can be useful when a feature is not exposed by the SDK or when translating a known transformation from an existing application.

```js
const image = cloudinary.image("articles/market/cover");
image.addTransformation("c_fill,w_1200,h_630");
const generatedAddress = image.toURL();
```

Keep raw strings centralized and tested. Avoid scattering magic transformation text across many components.

## Chain transformations in order

A chain applies transformations in sequence. The order can change the result.

```js
const squarePortrait = cloudinary
  .image("profiles/user-42/avatar-source")
  .addTransformation("c_fill,w_480,h_480,g_face")
  .addTransformation("r_24");
```

This example first crops a square around a face, then rounds the corners. If an overlay, crop, or effect needs to happen at a particular stage, test the order visually.

## Common transformation goals

- **Fit inside a box**: Preserve the complete image while limiting its dimensions.
- **Fill a box**: Make the image cover the target dimensions, cropping overflow if necessary.
- **Crop a region**: Extract a chosen portion of the source.
- **Adjust quality**: Reduce bytes while keeping visual quality appropriate.
- **Choose a format**: Deliver a format supported by the visitor's browser.
- **Apply an effect**: Change color, blur, brightness, or another visual property.

The next chapters examine cropping, responsive sizes, formats, and visual effects individually.

## Keep transformation choices reusable

```js
const imagePresets = {
  productCard: { width: 360, height: 270, crop: "fill" },
  avatar: { width: 160, height: 160, crop: "fill" },
  articleCover: { width: 1200, height: 630, crop: "fill" },
};

function imageSizeFor(name) {
  const preset = imagePresets[name];
  if (!preset) throw new Error(`Unknown image preset: ${name}`);
  return preset;
}
```

Centralized presets make it easier to update dimensions and review the set of transformations your application requests.

## Avoid careless user-controlled transformations

If visitors can choose arbitrary widths, heights, effects, and overlays, they may generate many unique derivatives or request expensive operations. Prefer a small set of known transformation choices. Use account controls and named transformations where they help restrict or standardize delivery.

## Exercise 1: Choose a transformation goal

1. A landscape photo must fit completely inside a 600 by 400 area.
2. A grid card must cover a fixed 300 by 300 box.
3. A profile image should focus on the person's face.

### Answer

1. Use a proportional fit or limit behavior so the whole image remains visible.
2. Use a fill crop, with an appropriate focal point if important content could be removed.
3. Use a face-aware crop or another explicitly chosen focal point, then test images with different face positions.

## Exercise 2: Explain transformation order

Why should you test a crop followed by an overlay against an overlay followed by a crop?

### Answer

The crop can remove part of the image and may also remove or reposition content relative to the overlay. Chaining order affects which version later actions use, so inspect the actual output.

## Exercise 3: Reduce duplicate transformation strings

Several components use different values for the same product thumbnail. What should the team do?

### Answer

Create one named helper or transformation preset for product thumbnails, then use it consistently. This reduces visual inconsistency and makes later changes easier.

## Coding challenge: build a reusable thumbnail function

Create a helper that accepts a public ID and a known thumbnail preset, then returns a generated delivery address.

### Solution

```js
import { fill } from "@cloudinary/url-gen/actions/resize";

const thumbnailSizes = {
  product: { width: 360, height: 270 },
  avatar: { width: 160, height: 160 },
};

function makeThumbnail(cloudinary, publicId, kind) {
  if (!publicId) throw new Error("A public ID is required");
  const size = thumbnailSizes[kind];
  if (!size) throw new Error("Unknown thumbnail kind");

  return cloudinary
    .image(publicId)
    .resize(fill().width(size.width).height(size.height))
    .toURL();
}

const address = makeThumbnail(cloudinary, "products/mug/main", "product");
```

The caller chooses from a small set of trusted presets. It cannot request an arbitrary transformation for every asset.

## Key takeaways

- Transformations produce delivery variants from an original asset.
- Use a URL SDK when available and keep unavoidable raw strings centralized.
- Transformation chains apply actions in an order that can affect the visual result.
- Prefer reusable presets over scattered magic values.
- Limit arbitrary transformation choices when they can create cost or abuse concerns.

## References

- [Cloudinary image transformations](https://cloudinary.com/documentation/image_transformations)

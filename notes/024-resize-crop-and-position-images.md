# Chapter 024 - Resize, Crop, and Position Images

## Resizing and cropping solve different problems

Resizing changes the output dimensions. Cropping removes parts of an image to match a target shape. A crop is often needed when the target box has a different aspect ratio from the source.

If a source is 1600 by 900, its aspect ratio is 16:9. A 400 by 400 square has a different ratio. A square fill result must remove part of the source, while a fit result can keep the full image and leave unused space around it.

## Common resize and crop modes

- **Scale**: Change dimensions while preserving the full image. Be careful not to enlarge a small source beyond what looks clear.
- **Limit fit**: Reduce an image to fit within limits without enlarging it.
- **Fill**: Fill the requested dimensions while preserving proportions, cropping overflow.
- **Crop**: Extract the requested region from the source.
- **Thumbnail**: Create a small image with a crop and focal point suitable for previews.

Choose the mode based on the layout. A product card may need fill. An article image may need limit fit. A logo usually needs to remain completely visible.

## Make a fixed-size card image

```js
import { fill } from "@cloudinary/url-gen/actions/resize";

const cardImage = cloudinary
  .image("products/desk-lamp/main")
  .resize(fill().width(360).height(270));
```

The output is 4:3. If the source is taller or wider, some edges may be removed. Test a set of images, not only one sample.

## Keep the full image inside a box

```js
import { limitFit } from "@cloudinary/url-gen/actions/resize";

const articleImage = cloudinary
  .image("articles/garden/cover")
  .resize(limitFit().width(1200).height(800));
```

This is useful when the whole subject must remain visible. The rendered box may not be completely filled if the source ratio differs.

## Choose what remains in a crop

A centered crop can cut off a face or product. Gravity controls the focal position. Automatic gravity can choose a likely subject; face gravity can focus a crop on faces when suitable. Review results because automatic choices can be wrong.

```js
const faceThumbnail = cloudinary
  .image("profiles/team/member-4")
  .addTransformation("c_fill,g_face,w_240,h_240");

const subjectThumbnail = cloudinary
  .image("products/ceramic-vase/main")
  .addTransformation("c_fill,g_auto,w_360,h_360");
```

Use manual coordinates or a chosen gravity when the important region is known and automatic detection is not reliable.

## Crop a defined region

A crop can be specified by position and size when an application has known focal coordinates. Keep these values in application data only when users need to choose or adjust the crop.

```js
const cropped = cloudinary
  .image("articles/field-notes/cover")
  .addTransformation("c_crop,x_120,y_80,w_900,h_600");
```

The coordinate system is based on the original asset. If the source changes, the stored crop coordinates may no longer point to the intended subject.

## Match the browser layout

Set HTML width and height attributes or CSS aspect ratio to match the requested transformation. This reserves page space and avoids layout shifts.

```html
<img
  class="product-photo"
  src="generated-delivery-address"
  alt="Blue ceramic vase on a shelf"
  width="360"
  height="270"
  loading="lazy"
>
```

```css
.product-photo {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}
```

Avoid applying a second crop in CSS unless that is intentional. A service crop and a CSS crop together can remove more of the image than expected.

## Exercise 1: Choose fit or fill

1. A logo must remain entirely visible in a 200 by 100 box.
2. A portrait should fill a 240 by 240 avatar circle.
3. A wide article photo should not be enlarged and must keep its entire scene.

### Answer

1. Use a fit or limit-fit behavior so the complete logo remains visible.
2. Use a fill crop with face-aware or manually chosen gravity.
3. Use limit fit, then let the page layout decide how to display any empty area.

## Exercise 2: Calculate a target aspect ratio

An image card is 480 pixels wide and 320 pixels high. What is its aspect ratio? How might you use it?

### Answer

480 divided by 320 is 1.5, or 3:2. A fill crop can create a consistent 3:2 card image from sources with other ratios.

## Exercise 3: Find the double crop

A transformed image is already cropped square, then CSS applies `object-fit: cover` inside a narrow portrait box. What might happen?

### Answer

The browser may crop the square a second time to fill the portrait box, removing additional content. Match the transformation ratio to the intended layout or request a different variant.

## Coding challenge: choose a crop strategy

Write a helper that selects a URL builder action for either a card or a full-view image.

### Solution

```js
import { fill, limitFit } from "@cloudinary/url-gen/actions/resize";

function buildProductImage(cloudinary, publicId, view) {
  const image = cloudinary.image(publicId);

  if (view === "card") {
    return image.resize(fill().width(360).height(270)).toURL();
  }

  if (view === "detail") {
    return image.resize(limitFit().width(1400).height(1000)).toURL();
  }

  throw new Error("Use card or detail view");
}
```

The card crop provides consistent tiles. The detail variant keeps the whole image and limits its maximum dimensions. Choose crop gravity based on the subject and test representative images.

## Key takeaways

- Resizing changes dimensions; cropping removes part of the source.
- Fill creates consistent boxes but may crop content.
- Fit preserves the full composition but may leave unused space.
- Gravity controls the crop's focal point.
- Coordinate transformed dimensions with the HTML and CSS layout.

## References

- [Cloudinary resize and crop](https://cloudinary.com/documentation/image_transformations#resizing_and_cropping)

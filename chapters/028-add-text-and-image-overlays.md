# Chapter 028 - Add Text and Image Overlays

## What an overlay is

An overlay places text or another image on top of a base image. Common uses include a small brand mark, a product label, a caption, or a frame. The base asset remains unchanged unless the transformed result is stored as a new asset.

An overlay needs a content source, a size, a position, and often an offset. Think about how it behaves across image sizes. A watermark that looks balanced on a wide banner may cover too much of a small square thumbnail.

## Add a text overlay

A delivery transformation can create text from a font, size, and content. A conceptual transformation string might look like this:

```js
const saleLabel = cloudinary
  .image("products/desk-lamp/main")
  .addTransformation("l_text:Arial_36_bold:SALE,g_north_east,x_20,y_20,co_white");
```

The text layer is positioned near the upper-right corner with offsets. Real text transformations may require escaping or encoding special characters such as commas, slashes, and spaces. Use an SDK overlay builder where available, or encode content with the service's supported format.

## Overlay a logo image

A logo overlay uses another asset as the content source. Keep the logo in a controlled location and choose a size appropriate to the final image.

```js
const brandedImage = cloudinary
  .image("events/summer/banner")
  .addTransformation("l_brand/mark,w_120,o_70,g_south_east,x_18,y_18");
```

The exact overlay layer syntax depends on the asset identifier and transformation builder. Treat the example as a shape of the transformation: select a logo layer, resize it, adjust opacity, position it, and set an offset.

## Positioning choices

Common placement choices include top, center, and bottom positions, combined with left, center, and right alignment. A small offset keeps content away from an edge. Test the overlay on different source aspect ratios.

```text
g_south_east, x_16, y_16
```

This describes placement near the bottom-right with horizontal and vertical offsets. The exact interpretation can depend on the selected transformation mode.

## Add a background behind text

Text can be difficult to read over a busy photo. Put the label on a contrasting background, or use a semi-transparent plate if supported by the chosen syntax. Keep enough contrast for readability and do not cover the main subject.

A reusable product label could include:

```text
text: "New"
position: north-west
padding: 10 pixels
foreground: white
background: dark blue
```

The code that builds this overlay should use a known label and trusted style values rather than accepting arbitrary transformation instructions from a visitor.

## Use overlays responsibly

- Do not add a watermark that blocks the subject or important details.
- Do not use text overlays as the only place for essential information. Screen readers may not read text embedded in pixels.
- Provide equivalent text in the page or asset description.
- Confirm that the overlay license and brand rules permit the use.
- Check different source ratios and sizes.
- Avoid generating a separate derivative for every arbitrary label if labels can be rendered as accessible HTML.

## Exercise 1: Choose HTML or image overlay

1. A product price changes frequently and must be accessible as text.
2. A fixed logo should be burned into a downloadable preview.
3. A decorative category badge is shown on a page card.

### Answer

1. Render the price as HTML text so it can change and be read by assistive technology.
2. An image overlay may fit if the downloaded image itself must carry the logo.
3. HTML is usually better because it is responsive, accessible, and easy to update. A transformed overlay can be used if the final media file needs the badge.

## Exercise 2: Find the placement problem

A watermark is placed at the center of every product image. What might go wrong?

### Answer

It can cover important product details and reduce the usefulness of the image. Position it in a consistent corner, keep it small, choose an appropriate opacity, and inspect a diverse set of images.

## Exercise 3: Plan a label

A seasonal label should appear on a product card and on a downloadable image. Which parts should be HTML, and which may be transformed?

### Answer

The page card label should usually be HTML so it is accessible and can respond to product state. The downloadable image may use a transformed text overlay if the label must be part of the file itself.

## Coding challenge: allow a safe set of badges

Build a helper that maps a badge state to a predefined overlay transformation. Reject unknown states.

### Solution

```js
const badgeTransformations = {
  new: "l_text:Arial_28_bold:NEW,g_north_west,x_16,y_16,co_white",
  sale: "l_text:Arial_28_bold:SALE,g_north_west,x_16,y_16,co_white",
};

function imageWithBadge(cloudinary, publicId, badge) {
  const transformation = badgeTransformations[badge];
  if (!transformation) throw new Error("Unsupported badge");

  return cloudinary
    .image(publicId)
    .addTransformation(transformation)
    .toURL();
}
```

The state is selected from a fixed map. For user-provided text, do not concatenate arbitrary content into a transformation string. Use the SDK's supported text encoding or display the text as HTML instead.

## Key takeaways

- Overlays combine text or another image with a base asset at delivery time.
- Position, offsets, size, opacity, and contrast all affect the result.
- Use HTML for dynamic, meaningful text whenever possible.
- Validate overlay text and styles rather than accepting arbitrary transformation strings.
- Test overlays across varied image shapes and sizes.

## References

- [Cloudinary overlays](https://cloudinary.com/documentation/layers)

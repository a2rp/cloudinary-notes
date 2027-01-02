# Chapter 022 - Read the Cloudinary Delivery URL Structure

## Break a delivery address into parts

A Cloudinary delivery address has a predictable structure. Understanding the parts helps you debug a wrong image, identify a missing transformation, and distinguish an asset ID from an option.

A simplified path looks like this:

```text
[delivery host] / [cloud name] / [resource type] / [delivery type] / [transformations] / [version] / [public ID].[format]
```

Some parts can be omitted or expressed differently depending on the SDK, asset type, access mode, and account configuration. Use a URL builder when possible.

## The main components

- **Delivery host**: The service host that delivers the media.
- **Cloud name**: The environment containing the asset.
- **Resource type**: Usually image, video, or raw.
- **Delivery type**: For example, upload, private, authenticated, or fetch.
- **Transformation component**: Optional instructions such as width, crop mode, or quality.
- **Version component**: A version value that can distinguish an updated asset and help caching behavior.
- **Public ID**: The stable identifier of the asset.
- **Format**: The file encoding used for the delivered result.

Example path without a real host:

```text
[host]/[cloud]/image/upload/c_fill,w_320,h_320/v12/products/mug/main.jpg
```

Read it from left to right. It identifies a cloud, selects an image in upload delivery mode, fills a 320 by 320 box, includes version 12, and locates the product image.

## Transformation syntax

Many URL transformations use short parameter names. For example, `w_320` means width 320, `h_320` means height 320, and `c_fill` selects a fill crop. Multiple comma-separated values can form one transformation component.

```text
c_fill,w_320,h_320
```

Transformations can be chained as separate components when later operations need to happen after earlier ones:

```text
c_fill,w_320,h_320/e_grayscale
```

The exact transformation string should be generated with a supported SDK or validated against the API rules for the media type.

## Public ID and format

The public ID identifies the asset. The format tells the service which format to deliver or can be selected automatically for browser support. The source file extension is not always the same as the requested delivery format.

For raw assets, the extension may be part of the public ID. Handle raw identifiers according to the upload and delivery method in use. Do not blindly append an extension to every public ID.

## Versions and asset updates

A version component can help distinguish the current asset revision in a cached delivery path. SDK-generated upload responses may include version information. If an asset is overwritten, use the supported versioning or invalidation behavior rather than guessing which cache entries are stale.

For frequently replaced profile images, a stable public ID may be convenient. The application should understand how delivery cache invalidation works for its account and use an updated version or invalidation policy as needed.

## Prefer an SDK over string concatenation

```js
const image = cloudinary
  .image("products/mug/main")
  .resize(fill().width(320).height(320));

const address = image.toURL();
```

An SDK builder handles encoding and transformation formatting. Manual construction can break when a public ID includes reserved characters or when a format or access type needs special handling.

## Exercise 1: Label the path parts

For this path, identify the resource type, delivery type, transformation, and public ID:

```text
[host]/store-test/image/upload/w_640/products/lamp/front.png
```

### Answer

- Resource type: `image`
- Delivery type: `upload`
- Transformation: `w_640`
- Public ID: `products/lamp/front`
- Format: `png`

## Exercise 2: Spot the string-building bug

A developer concatenates a user-provided public ID directly after the transformation component. Why can this fail?

### Answer

The ID may contain reserved characters, separators, or unexpected values that change how the path is parsed. Use an SDK URL builder and validate that the ID belongs to a known application record.

## Exercise 3: Explain versioning

Why might a version component change after an asset is replaced?

### Answer

It can distinguish a newer asset revision and help the browser or CDN request the updated content rather than a previously cached version. Use the version information and invalidation behavior supported by the service.

## Coding challenge: describe a delivery address

Write a function that returns a readable description of a generated delivery request from its known inputs. It does not need to parse a full address.

### Solution

```js
function describeImageRequest({ publicId, width, height, crop }) {
  if (!publicId || !Number.isInteger(width) || !Number.isInteger(height)) {
    throw new Error("Public ID and positive dimensions are required");
  }
  if (width < 1 || height < 1) {
    throw new Error("Dimensions must be positive");
  }

  return {
    resourceType: "image",
    deliveryType: "upload",
    publicId,
    transformation: { crop, width, height },
  };
}

console.log(describeImageRequest({
  publicId: "products/lamp/front",
  width: 640,
  height: 480,
  crop: "limit",
}));
```

This structured object is easier to validate and test than a manually concatenated address. Pass it to a URL builder to generate the final delivery address.

## Key takeaways

- A delivery path contains environment, media, policy, transformation, and asset identity information.
- Transformations can appear together or in an ordered chain.
- Public IDs and file formats are different parts of the address.
- Versioning and invalidation matter when replacing assets.
- Use a URL builder instead of concatenating untrusted strings.

## References

- [Cloudinary delivery URL structure](https://cloudinary.com/documentation/image_transformations#delivery_url_structure)

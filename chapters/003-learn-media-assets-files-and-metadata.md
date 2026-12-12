# Chapter 003 - Learn Media Assets, Files, and Metadata

## A file becomes an asset

A file on a computer is just bytes plus a name and local properties. When an application uploads it, the media service stores it as an asset and can associate it with additional information. The uploaded asset may be an image, video, audio file, document, or another raw file.

A media library often needs more than the file itself. It may need to know who uploaded it, what product it belongs to, whether it is approved, and which small preview to show. Some details come from the file. Other details are supplied by the application.

## File properties and asset metadata

Common file properties include:

- **File name**: The name supplied by the device, such as `photo-17.jpg`.
- **Extension**: The suffix after the final period, such as `.jpg`.
- **MIME type**: A media type sent by a browser or upload client, such as `image/jpeg`.
- **File size**: How many bytes the file uses.
- **Dimensions**: Width and height for an image or video.
- **Duration**: Playback length for audio or video.

Common asset information includes:

- **Public ID**: An application-friendly asset identifier.
- **Resource type**: The broad media family, such as image, video, or raw.
- **Format**: The detected or stored encoding format.
- **Tags**: Searchable labels, such as `seasonal` or `approved`.
- **Context**: Additional descriptive key and value information.
- **Structured metadata**: Values that follow a defined field schema, such as a product SKU or license expiry date.

An extension is not proof of the actual file contents. A file named `picture.jpg` could contain invalid data. For sensitive workflows, do not rely only on the filename or browser-provided MIME type. Apply server-side validation and upload policy.

## Separate descriptive data from identifiers

A public ID should be stable and suitable for locating an asset. A caption is for people. A tag helps group related items. These values serve different purposes.

```js
const assetRecord = {
  publicId: "products/canvas-backpack",
  caption: "Canvas backpack on a wooden bench",
  tags: ["bags", "spring-collection"],
  context: {
    sku: "BAG-204",
    photographer: "studio-team",
  },
};
```

Do not place private customer information in a public caption or tag. Also, avoid changing the public ID every time a caption changes. Descriptions and locations may change independently.

## Metadata should answer useful questions

Before adding metadata, ask what the application needs to search, display, or decide. Examples:

- A store may filter images by product SKU.
- A newsroom may search photos by article identifier.
- A learning app may label illustrations by lesson and language.
- A video library may track whether subtitles are available.

Avoid storing the same information in several places unless there is a clear reason. Duplicate values can drift apart. For example, if product title exists in the application database, the media metadata may only need the product ID.

## Example: validate a selected image before upload

This browser example checks size and the file type reported by the browser. These checks improve feedback but are not a security boundary. A server and upload configuration must also enforce allowed files.

```js
const allowedImageTypes = new Set(["image/jpeg", "image/png", "image/webp"]);
const maxImageBytes = 5 * 1024 * 1024;

function validateSelectedImage(file) {
  if (!file) {
    return "Choose an image file.";
  }

  if (!allowedImageTypes.has(file.type)) {
    return "Choose a JPEG, PNG, or WebP image.";
  }

  if (file.size > maxImageBytes) {
    return "The image must be 5 MB or smaller.";
  }

  return null;
}
```

The limit above is an example for a practice application. Pick limits that fit your product and account configuration.

## Example: create consistent tags

Normalize a label before using it as a tag so that simple differences in spacing do not create duplicate values.

```js
function toTag(label) {
  return label
    .trim()
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-|-$/g, "");
}

console.log(toTag("Spring Collection")); // spring-collection
console.log(toTag("  Team Photos  "));   // team-photos
```

For production use, also decide whether an empty result is allowed and whether the tag must match an approved list.

## Exercise 1: Identify the property type

Classify each item as file property, identifier, or descriptive metadata.

1. Width: 1200 pixels
2. `products/desk-lamp`
3. Tag: `lighting`
4. MIME type: `image/png`
5. Caption: `Lamp on a desk`

### Answer

1. File or asset property.
2. Identifier, specifically a public ID.
3. Descriptive metadata used for grouping.
4. File property reported by the upload client or detected by processing.
5. Human-readable descriptive metadata.

## Exercise 2: Avoid unreliable information

A browser says the selected file is an image and its name ends in `.png`. Is that enough to trust it as a safe PNG? What else should an application do?

### Answer

No. The name and browser-provided MIME type can be wrong. Use server-side validation and a restricted upload policy. Depending on the product, inspect the file content, enforce size and format limits, and reject files that do not match the rules.

## Exercise 3: Design metadata for a product photo

A store has products with stable SKU values. Suggest a public ID, a tag, and one metadata field for a photo of SKU `LAMP-204`.

### Example answer

- Public ID: `products/lamp-204/main`
- Tag: `lighting`
- Metadata field: `sku` with value `LAMP-204`

The exact values depend on the application's naming rules. The SKU makes it possible to connect the asset to product data. Do not expose secret or private user information in searchable public fields.

## Coding challenge: build a safe asset summary

Write a function that keeps only fields needed for a media library and rejects a response without a public ID or a supported resource type.

### Solution

```js
const supportedResourceTypes = new Set(["image", "video", "raw"]);

function toAssetSummary(result) {
  if (!result || typeof result.public_id !== "string" || !result.public_id.trim()) {
    throw new Error("A public ID is required");
  }

  if (!supportedResourceTypes.has(result.resource_type)) {
    throw new Error("The resource type is not supported");
  }

  return {
    publicId: result.public_id,
    resourceType: result.resource_type,
    format: typeof result.format === "string" ? result.format : null,
    width: Number.isFinite(result.width) ? result.width : null,
    height: Number.isFinite(result.height) ? result.height : null,
  };
}

const summary = toAssetSummary({
  public_id: "products/lamp-204/main",
  resource_type: "image",
  format: "jpg",
  width: 1600,
  height: 1200,
  api_secret: "must-not-be-copied",
});

console.log(summary);
```

The function explicitly chooses the fields to keep. Even if an unexpected property is included in the response, it will not be copied into the application's summary.

## Key takeaways

- An uploaded file becomes an asset with identifiers and useful properties.
- File names, extensions, MIME types, and file content are different things.
- Public IDs, captions, tags, context, and structured metadata have separate purposes.
- Store metadata that supports a real search or application decision.
- Client-side checks help users, but server-side rules must protect the application.

## References

- [Cloudinary assets](https://cloudinary.com/documentation/asset_management)

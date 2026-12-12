# Chapter 006 - Understand Environments, Cloud Names, and Public IDs

## An environment separates media and settings

A Cloudinary environment contains assets and configuration for a particular use. A team may keep test media in a development environment and customer-facing assets in production. That separation helps prevent experiments from changing real content.

The cloud name is the environment's identifying name. SDK configuration uses it to direct operations to the correct place. A delivery address also includes the cloud name so the media service can find the right environment.

A useful application setup might have:

```text
Development
  cloud name: practice environment
  assets: sample profile photos and test products
  credentials: development-only credentials

Production
  cloud name: live environment
  assets: approved customer-facing media
  credentials: restricted production credentials
```

Keep the two environments' credentials separate. A developer machine should not accidentally upload practice files into the production environment.

## Public IDs are stable application references

A public ID identifies an asset for management and delivery. Good IDs are predictable enough for developers to understand and stable enough for the application to save in a database.

Examples:

```text
products/blue-backpack/main
profiles/user-42/avatar
articles/2026/summer-market/cover
```

A public ID is not necessarily the same as the uploaded file name. It can be chosen or generated according to your application rules. Decide whether IDs should be reusable, unique, or generated with a random suffix.

## Folder-looking IDs and folders

A slash-separated public ID can look like a folder path. It is useful for grouping and readability, but asset organization settings may distinguish a displayed folder from the ID itself. Avoid writing code that assumes moving an asset is always just renaming a local file path. Use the asset management API appropriate for your account configuration.

A useful convention is:

```text
[content type]/[stable record ID]/[purpose]
```

Examples:

```text
products/sku-204/gallery-1
profiles/user-42/avatar
lessons/lesson-18/diagram
```

Avoid names like `final-final-new.jpg` as identifiers. They encode uncertain status, include a file extension in a value that may be treated separately, and can become misleading after revisions.

## Build an application record around the public ID

Store an asset's public ID and type in your own database. Construct a delivery request when a page needs a particular size.

```js
const imageReference = {
  publicId: "products/sku-204/gallery-1",
  resourceType: "image",
};

function makeDeliveryPath(asset, transformation) {
  return [
    "[delivery host]",
    "[cloud name]",
    asset.resourceType,
    "upload",
    transformation,
    `${asset.publicId}.[format]`,
  ].join("/");
}

console.log(makeDeliveryPath(imageReference, "w_320,c_limit"));
```

This returns a path-shaped string with placeholders, not a complete address. In a real project, use a URL builder or a carefully validated helper so identifiers and transformations are encoded correctly.

## Avoid saving a complete transformed URL as the only reference

A page may need a thumbnail, a card image, and a high-resolution view. If the database stores only one pre-built address, changing image size later may require updating many records. Storing the public ID and resource type lets the application create different delivery variants.

There are cases where an application intentionally stores a complete URL, such as a specific external reference. Make that a deliberate data-model decision and understand how asset renaming or environment changes affect it.

## Exercise 1: Improve public ID names

Rewrite each confusing name using a stable pattern.

1. `IMG_9912-final-new`
2. `johns-photo-please-use`
3. `productphoto2`

### Example answers

1. `articles/article-81/cover` if it is the cover for article 81.
2. `profiles/user-42/avatar` if it belongs to user 42.
3. `products/sku-204/main` if it is the primary image for product SKU 204.

The correct names depend on the application. The important part is choosing a consistent rule tied to stable records.

## Exercise 2: Find the environment mistake

A developer tests an upload preset while the application is configured with production credentials. What could go wrong, and how can the setup be improved?

### Answer

Test files or configuration changes could affect production media. Use separate development credentials and a separate environment. Make the environment explicit in local configuration and deployment settings, and verify it before running destructive operations.

## Exercise 3: Choose what to store

Your product database needs to render a thumbnail and a detail image. Should it store two public IDs or one public ID plus two transformation choices?

### Answer

Usually store one public ID for the original and create two delivery variants with different transformations. Use separate public IDs if the two images are actually different source assets, not just different sizes of the same source.

## Coding challenge: create a validated asset key

Build a function that produces a public ID from a type and stable record ID. Reject empty or malformed segments.

### Solution

```js
function createPublicId(contentType, recordId, purpose = "main") {
  const parts = [contentType, recordId, purpose];
  const validSegment = /^[a-z0-9][a-z0-9-]*$/;

  for (const part of parts) {
    if (typeof part !== "string" || !validSegment.test(part)) {
      throw new Error(`Invalid public ID segment: ${part}`);
    }
  }

  return parts.join("/");
}

console.log(createPublicId("products", "sku-204", "gallery-1"));
// products/sku-204/gallery-1
```

The function permits lowercase letters, numbers, and internal hyphens. Adjust the rule if your application needs other characters, but normalize consistently and test collision behavior.

## Key takeaways

- Keep development and production assets and credentials separate.
- The cloud name identifies an environment.
- Public IDs should follow a stable naming policy.
- Store the source asset reference and create size-specific delivery variants when possible.
- Treat access control separately from identifiers and folder organization.

## References

- [Cloudinary URLs and public IDs](https://cloudinary.com/documentation/image_upload_api_reference#public_id)

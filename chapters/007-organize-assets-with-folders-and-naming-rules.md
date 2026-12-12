# Chapter 007 - Organize Assets with Folders and Naming Rules

## Why organization matters

A media library becomes hard to use when every asset has an unpredictable name. A simple organization policy helps developers find files, connect assets to application records, and apply consistent upload rules.

A policy should answer these questions:

- Which content category does this asset belong to?
- Which application record owns it?
- What purpose does it serve, such as `avatar`, `cover`, or `gallery-1`?
- Can a later upload replace it, or should each upload be unique?
- Which tags or metadata make it searchable?

## Choose a naming pattern

A common public ID pattern is:

```text
[category]/[stable record ID]/[asset role]
```

Examples:

```text
products/sku-204/main
products/sku-204/gallery-1
profiles/user-42/avatar
help/articles-19/diagram
```

Use stable record IDs rather than mutable labels. A product title may change from "Everyday Bag" to "Trail Backpack", but its SKU can remain stable. The application can update the display title without renaming every related asset.

## Decide how replacement works

An avatar is often one asset per user. A new avatar may intentionally replace the old one. A gallery upload may need a unique ID so it does not overwrite a different picture.

```js
function avatarPublicId(userId) {
  return `profiles/${userId}/avatar`;
}

function galleryPublicId(productId, imageNumber) {
  return `products/${productId}/gallery-${imageNumber}`;
}

console.log(avatarPublicId("user-42"));
// profiles/user-42/avatar
console.log(galleryPublicId("sku-204", 2));
// products/sku-204/gallery-2
```

If an ID can be replaced, make the overwrite behavior explicit. An accidental overwrite can change media that other parts of the application expect to remain unchanged. For records that need a revision history, use a versioned ID or the service's supported revision and backup behavior.

## Folders and public IDs

Folders in the console help people browse large libraries. Public IDs are application-facing asset identifiers. Some account configurations treat folder organization and public ID path segments differently. Do not assume that moving an asset in the console changes every identifier or URL in a predictable way. Verify the behavior for the environment and API you use.

A useful practice is to organize by content category first, then by a stable application identifier. Avoid putting personal or confidential information into folder names. Names may be visible to people with access to the environment and could appear in delivery paths.

## Tags and metadata complement folders

Folders help visual browsing, while tags and metadata support search and application behavior.

```js
const uploadDescription = {
  publicId: "products/sku-204/main",
  tags: ["products", "lighting", "approved"],
  context: {
    sku: "sku-204",
    role: "primary-image",
  },
};
```

Choose controlled tag values. For example, use `approved` consistently rather than sometimes using `ready`, `checked`, or `okay`. Metadata fields should have clear names and data types.

## Handle collisions deliberately

A collision happens when two uploads try to use the same public ID. There are three common policies:

1. **Replace**: Use when the ID intentionally represents a single current asset, such as a profile avatar.
2. **Reject**: Use when an existing asset should never be silently replaced, such as an invoice scan.
3. **Generate a unique ID**: Use when every upload is a separate item, such as user-submitted gallery photos.

Do not rely on a random filename alone as your business rule. Save the final returned identifier in your application database and check that it is associated with the intended record.

## Example: create a safe path from known values

```js
function normalizeSegment(value) {
  return String(value)
    .trim()
    .toLowerCase()
    .replace(/[^a-z0-9-]+/g, "-")
    .replace(/^-+|-+$/g, "");
}

function createAssetPublicId(category, recordId, role) {
  const segments = [category, recordId, role].map(normalizeSegment);
  if (segments.some((segment) => segment.length === 0)) {
    throw new Error("Category, record ID, and role are required");
  }
  return segments.join("/");
}

console.log(createAssetPublicId("Product Photos", "SKU 204", "Main Image"));
// product-photos/sku-204/main-image
```

Normalization is convenient, but it can cause two different inputs to become the same value. The application should still detect conflicts and follow its overwrite policy.

## Exercise 1: Select the better identifier

A user changes their display name. Which ID is safer for their avatar: `profiles/alex-smith/avatar` or `profiles/user-42/avatar`? Explain.

### Answer

`profiles/user-42/avatar` is safer because the user ID is stable even if the display name changes. A person's display name is mutable and may not be unique.

## Exercise 2: Choose a collision policy

Choose replace, reject, or unique ID for each item.

1. One current avatar for a user.
2. A set of separate customer-uploaded gallery photos.
3. A signed contract that must not be replaced accidentally.

### Answer

1. Replace, if the application deliberately treats the public ID as the current avatar and retains any required previous revision.
2. Unique ID.
3. Reject, with an explicit correction or new revision process.

## Exercise 3: Improve a folder plan

A team stores everything under `misc/` and distinguishes files only by `new`, `new2`, and `final`. Suggest a better pattern.

### Example answer

Use folders such as `products/sku-204/`, `profiles/user-42/`, and `articles/article-81/`. Give assets meaningful roles like `main`, `avatar`, or `cover`. Store editorial status in controlled metadata instead of encoding it as repeated words in the public ID.

## Coding challenge: create unique gallery IDs

Write a helper that creates IDs for multiple images in one gallery and verifies that the index is a positive integer.

### Solution

```js
function galleryAssetId(recordId, index) {
  if (typeof recordId !== "string" || !/^[a-z0-9-]+$/i.test(recordId)) {
    throw new Error("Record ID must contain letters, numbers, or hyphens");
  }

  if (!Number.isInteger(index) || index < 1) {
    throw new Error("Image index must be a positive integer");
  }

  return `products/${recordId}/gallery-${index}`;
}

console.log(galleryAssetId("sku-204", 1));
// products/sku-204/gallery-1
```

This helper creates predictable IDs for a known collection. If users can add or remove items concurrently, the application should use a collision-resistant identifier or obtain a unique record ID from its database.

## Key takeaways

- Decide naming, organization, metadata, and collision rules before a library grows.
- Use stable internal record identifiers rather than names that can change.
- Treat folders, public IDs, tags, and metadata as related but distinct tools.
- Choose replacement behavior deliberately and save the final returned ID.

## References

- [Cloudinary asset folders](https://cloudinary.com/documentation/folder_modes)

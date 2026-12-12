# Chapter 034 - Use Tags, Context, and Structured Metadata

Metadata is information about an asset. It helps people and applications organize, find, filter, and describe files without changing the image or video itself. Cloudinary supports several ways to attach descriptive information, including tags, contextual key-value data, and structured metadata fields.

These tools solve related but different problems. Pick a clear convention so the team knows where each kind of information belongs.

## 1. Tags are simple labels

Tags are useful when an asset can belong to one or more named groups. Examples include:

```text
summer
homepage
approved
campaign-2026
```

An asset can have multiple tags. Tags work well for broad labels that people use to filter or group assets. Avoid creating many spellings of the same idea, such as `summer-sale`, `summer_sale`, and `summerSale`.

## 2. Context is a small set of descriptive pairs

Context stores key-value pairs that describe an asset. It can hold values such as an alt description, a caption, or an internal note.

```text
alt = Blue ceramic mug on a wooden table
caption = Handmade blue mug
department = home-goods
```

Context is helpful when a value describes the asset but is not a universal field for all assets. Keep values concise and do not place secrets or sensitive personal data in metadata.

## 3. Structured metadata uses defined fields

Structured metadata is best when you need predictable fields with a controlled type or set of allowed values. For example, a media catalog could define:

| Field | Type | Example |
| --- | --- | --- |
| `asset_status` | single choice | `approved` |
| `license_expiry` | date | `2027-01-31` |
| `product_code` | text | `MUG-101` |
| `is_featured` | boolean | `true` |

Set up the field definitions in your account before relying on structured values. Field names and validation rules should remain stable after applications begin using them.

## 4. Decide where a value belongs

Use this guide:

- A simple category or group: use a tag.
- A descriptive caption or alt value: use context or the application's content database, depending on which system owns it.
- A field that needs consistent type and validation: use structured metadata.
- Business data that belongs to a product, user, or article: usually keep it in your application's database and link the asset by ID.

Do not duplicate everything everywhere. Duplicated values become inconsistent when one copy changes and another does not.

## 5. Add tags during upload

An upload can include tags. The Node.js SDK example below runs on the server:

```js
const result = await cloudinary.uploader.upload(filePath, {
  folder: "products",
  public_id: "mug-blue",
  tags: ["catalog", "home-goods", "approved"]
});

console.log(result.public_id, result.tags);
```

Use a controlled set of tags where possible. A user-provided free-text tag can create duplicates, unexpected categories, or private information in your library.

## 6. Add context during upload

Context can also be sent as an upload option. The exact shape depends on the SDK version, so confirm the format supported by the version in your project.

```js
const result = await cloudinary.uploader.upload(filePath, {
  folder: "products",
  public_id: "mug-blue",
  context: {
    alt: "Blue ceramic mug on a wooden table",
    caption: "Handmade blue mug"
  }
});
```

Keep public-facing alt text descriptive and concise. A decorative image may need an empty alt value in the web page even if it has other internal context.

## 7. Update metadata through a server

Metadata changes are administrative operations. Keep them behind a server route and verify the user is allowed to edit the asset.

```js
await cloudinary.api.update("products/mug-blue", {
  resource_type: "image",
  tags: ["catalog", "home-goods", "featured"]
});
```

SDK method signatures and options may vary by version. Review the installed SDK before using this example. Avoid taking a complete metadata object from a client and applying it without validation.

## 8. Plan tag and field conventions

Before a team starts adding metadata, agree on:

1. Lowercase or another consistent case rule.
2. Whether spaces are allowed or words use hyphens.
3. Who may create new tags or structured fields.
4. Which fields are mandatory for each asset category.
5. How old or incorrect values will be cleaned up.

Example tag convention:

```text
Use lowercase and hyphens: campaign-spring, status-approved.
Do not include names, email addresses, or private project details.
Use one canonical tag for each category.
```

## 9. Search with metadata

Tags and structured fields can help narrow a media library search. Exact search syntax depends on the field type and API support, but a basic tag expression may look like:

```js
const result = await cloudinary.search
  .expression("resource_type:image AND tags=featured")
  .max_results(20)
  .execute();
```

Test a query with a small known set of assets before using it in a production admin interface. Confirm that the metadata is consistently populated.

## Exercises with answers

### Exercise 1: Choose the metadata type

You need a short searchable label for images used on a homepage. What is a simple fit?

**Answer:** A tag such as `homepage` is a good fit.

### Exercise 2: Choose a structured field

A library requires every asset to have an approval state chosen from `pending`, `approved`, or `rejected`. Which metadata mechanism fits best?

**Answer:** A structured single-choice field is a good fit because it enforces a controlled set of values.

### Exercise 3: Avoid duplication

Should a product's price be stored only as an asset tag?

**Answer:** No. Price is product business data and belongs in the application database. Tags are not a reliable replacement for typed product records.

### Exercise 4: Improve the tag scheme

An account contains `Home Page`, `homepage`, and `home_page`. What should the team do?

**Answer:** Choose one canonical format such as `homepage`, update existing records to use it, and document a rule for future tags.

## Coding challenge: validate an upload's tags

Write a function that accepts user-selected categories and adds the fixed `uploaded-by-app` tag. Ignore unknown categories and remove duplicates.

### Solution

```js
const allowedTags = new Set(["catalog", "homepage", "campaign-spring"]);

function makeUploadTags(selectedTags) {
  const safeSelected = selectedTags.filter((tag) => allowedTags.has(tag));
  return [...new Set([...safeSelected, "uploaded-by-app"])];
}

console.log(makeUploadTags(["homepage", "unknown", "homepage"]));
// ["homepage", "uploaded-by-app"]
```

In a real server route, first confirm `selectedTags` is an array of strings and check that the current user may upload to the requested category.

## Chapter recap

- Tags are flexible labels, context is descriptive key-value information, and structured metadata uses defined fields.
- Keep private and sensitive data out of asset metadata.
- Establish naming rules and validate values before saving them.
- Keep business data in the application database when that database owns the information.
- Metadata changes belong behind authorized server operations.

## References

- [Cloudinary upload parameters](https://cloudinary.com/documentation/upload_parameters)

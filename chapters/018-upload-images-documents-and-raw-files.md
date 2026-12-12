# Chapter 018 - Upload Images, Documents, and Raw Files

## Match the resource type to the use case

Cloudinary handles image, video, and raw assets through different resource types. Use `image` for images that need image transformations. Use `video` for video and audio workflows. Use `raw` for files such as many documents and archives that are stored for download rather than image transformation.

A PDF can be uploaded as a raw asset. Some applications may render document pages as images, but that is a separate workflow. Do not set every file to `image` just because it contains visible pages.

## Upload an image

```js
const imageResult = await cloudinary.uploader.upload("./files/cover.png", {
  resource_type: "image",
  public_id: "manuals/guide/cover",
  overwrite: false,
  tags: ["manual", "cover"],
});

console.log(imageResult.public_id, imageResult.width, imageResult.height);
```

Images can use cropping, resizing, format selection, quality adjustment, and other image transformations when delivered.

## Upload a raw document

```js
const documentResult = await cloudinary.uploader.upload("./files/guide.pdf", {
  resource_type: "raw",
  public_id: "manuals/guide/document.pdf",
  overwrite: false,
  tags: ["manual", "download"],
});

console.log(documentResult.public_id, documentResult.format);
```

Raw assets generally do not use the same image transformations as image resources. Their access settings and delivery behavior should be chosen carefully, especially when a document is private. Include the extension in the raw public ID where required by the API and SDK behavior used in your project.

## Validate content before upload

A file extension is a useful hint, not proof. A safer server workflow checks:

- The user is allowed to upload this category.
- The file size is within policy.
- The extension and MIME type match an approved list.
- The actual content is valid for the intended file type when risk warrants inspection.
- The destination ID and access policy come from server rules.

```js
const fileRules = {
  image: {
    resourceType: "image",
    extensions: new Set(["jpg", "jpeg", "png", "webp"]),
    maxBytes: 5 * 1024 * 1024,
  },
  document: {
    resourceType: "raw",
    extensions: new Set(["pdf"]),
    maxBytes: 12 * 1024 * 1024,
  },
};
```

These size values are practice examples. Choose limits that match your product and account plan.

## Create a type-aware upload helper

```js
import path from "node:path";

function getExtension(filePath) {
  return path.extname(filePath).slice(1).toLowerCase();
}

async function uploadKnownFile(filePath, category, publicId) {
  const rule = fileRules[category];
  if (!rule) throw new Error("Unsupported upload category");

  const extension = getExtension(filePath);
  if (!rule.extensions.has(extension)) {
    throw new Error(`.${extension} is not allowed for ${category}`);
  }

  if (!publicId || publicId.includes("..")) {
    throw new Error("A safe destination ID is required");
  }

  return cloudinary.uploader.upload(filePath, {
    resource_type: rule.resourceType,
    public_id: publicId,
    overwrite: false,
    tags: [category],
  });
}
```

A production route also needs file-size enforcement and user authorization. Some upload parsers have already placed the file in temporary storage before this helper runs, so clean up temporary files even when validation fails.

## Protect document delivery

Documents may contain invoices, contracts, identity information, or other sensitive content. Decide whether each document is public, private, or authenticated. Enforce user access in your application and configure asset delivery accordingly. Do not assume a hard-to-guess public ID is enough to protect a file.

For public downloadable documents, make the page clearly explain the file type and size. For private documents, avoid exposing a reusable public delivery address in a page that unauthorized users can inspect.

## Exercise 1: Choose the resource type

1. A product photo that needs a square thumbnail.
2. A PDF invoice stored for a verified customer.
3. A WAV voice recording that will be trimmed.
4. A ZIP archive offered as a public download.

### Answer

1. `image`.
2. `raw`, with a restricted access policy.
3. `video`, which is the resource family used for audio workflows.
4. `raw`, with a public delivery policy if it is intended for everyone.

## Exercise 2: Spot a weak validation rule

An upload route allows a file if its name ends with `.pdf`. Why is that insufficient?

### Answer

A filename can be changed and does not prove that the file contains a valid PDF. Check size and permitted metadata, inspect content when appropriate, use service-level restrictions, and handle the file according to the application's risk.

## Exercise 3: Decide what to save

A database needs to show a PDF download button. Which application fields might it save?

### Answer

It can save a stable asset identifier, resource type, display filename, file size, and access or ownership record. Save only what the product needs, and do not store a private URL as a substitute for authorization.

## Coding challenge: choose a safe upload configuration

Create a function that returns the resource type and tags for an image or document. Reject any other category.

### Solution

```js
function getFileUploadOptions(category, publicId) {
  const policies = {
    image: { resource_type: "image", tags: ["user-image"] },
    document: { resource_type: "raw", tags: ["user-document"] },
  };

  const policy = policies[category];
  if (!policy) throw new Error("Category is not allowed");
  if (typeof publicId !== "string" || !publicId.trim()) {
    throw new Error("A public ID is required");
  }

  return {
    ...policy,
    public_id: publicId,
    overwrite: false,
  };
}

console.log(getFileUploadOptions("document", "reports/report-18.pdf"));
```

The caller must still authenticate the user, validate the file, and decide whether its delivery should be restricted.

## Key takeaways

- Select `image`, `video`, or `raw` based on the media workflow.
- Raw documents are not automatically private.
- Extensions and MIME values are not proof of file contents.
- Validate uploads on the server and use access rules appropriate to the information.

## References

- [Cloudinary upload parameters](https://cloudinary.com/documentation/upload_parameters)

# Chapter 002 - Understand Cloudinary and Media Workflows

## What Cloudinary does

A web application often needs to accept and display more media than it can conveniently store in the application's source folder. Cloudinary provides a managed media workflow. An application can send an asset to a Cloudinary environment, keep its identifier and metadata, request transformed versions, and deliver those versions to users.

A photo gallery is a simple example. A person uploads one large photo. The gallery keeps the original and requests a small thumbnail for the grid. When someone opens the photo, the gallery requests a larger version. The application does not need to save both transformed files in its own project.

## Cloudinary is one part of an application

Cloudinary handles media storage, management, transformation, and delivery. Your application is still responsible for user accounts, permissions, business decisions, page behavior, and application data.

```text
Browser interface
  - lets a person select or view media
  - sends a request to the application

Application server
  - checks the signed-in user and application rules
  - protects private credentials
  - records the asset ID in application data

Cloudinary environment
  - receives and stores the asset
  - tracks asset information
  - creates requested transformed versions
  - delivers media to the browser
```

For example, Cloudinary can store a profile picture, but your application decides which account the picture belongs to and whether that account owner may replace it.

## Understand the main objects

### Environment

An environment is the account space in which assets and configuration live. A project may use one environment for development and another for production. This helps keep test media separate from real customer media.

### Asset

An asset is the stored media item. It has properties such as a resource type, format, dimensions, size, public ID, and creation details. Some properties are automatically collected, while others can be supplied by the application.

### Original and derived asset

The **original** is what was uploaded. A **derived asset** is a transformed result, such as a thumbnail. A delivery request can ask for a transformed result while leaving the original unchanged.

Example:

```text
Original:     product-photo.jpg, 2400 by 1800 pixels
Grid result:  square crop, about 300 by 300 pixels
Detail result: resized to fit a 1200 pixel area
```

These examples describe outcomes, not mandatory settings. Choose dimensions based on the design of your own application.

### Public ID

The public ID is an identifier used in asset delivery and management. It can include folder-like segments, such as `products/blue-backpack`. It is not the same as an account secret. Still, do not treat a public ID as an authorization check. If content is private, configure the access controls that match its sensitivity.

### Transformation

A transformation describes how a delivered version should differ from the source. Common changes include resizing, cropping, choosing a format, adjusting quality, or adding an overlay. Transformations can often be combined into a single request.

### Upload configuration

Upload parameters and upload presets control details such as file type, naming, tags, transformations, and access settings. A preset packages reusable defaults so that multiple uploads follow consistent rules.

## The request and response cycle

An application usually follows a cycle like this:

1. A person chooses a file.
2. The application checks the request and upload policy.
3. The file is sent using a suitable upload method.
4. The service stores the asset and returns asset details.
5. The application stores the fields it needs, often the public ID and type.
6. A page builds or receives a delivery address for a required size.
7. A browser requests the media and displays it.

A response may include information like this:

```js
const assetSummary = {
  publicId: "products/blue-backpack",
  resourceType: "image",
  format: "jpg",
  width: 2400,
  height: 1800,
};
```

The application's database does not need every field returned by the upload. Store what your application uses, and avoid copying secrets or unnecessary data.

## Choosing an upload path

- **Server-side upload**: The server sends the file or receives it and then uploads it. This is useful when each upload needs application authorization or custom checks.
- **Signed browser upload**: The server creates a signature, then the browser sends the file using that authorization. The private API secret remains on the server.
- **Unsigned browser upload**: The browser sends the file using a restricted upload preset. This is convenient for simple public uploads, but the preset must have narrow rules.
- **Upload widget**: A ready-made browser interface can handle file selection and upload interaction. The application still needs to control what may be uploaded.

No single path is best for every application. A private customer document has different needs from a public profile avatar.

## A small application design example

Suppose a recipe site lets authors upload a dish photo. The application may store this record:

```js
const recipe = {
  id: "recipe-81",
  title: "Roasted vegetable bowl",
  imagePublicId: "recipes/roasted-vegetable-bowl",
  imageType: "image",
};
```

When the list page needs a thumbnail, it can request a small crop. When the recipe page needs a larger image, it can request a larger transformation. The database record stays small and refers to one original asset.

## What Cloudinary does not decide for you

- Whether a user is allowed to upload.
- Whether a submitted file is appropriate for your product.
- Which user owns an uploaded asset.
- Whether a media item should be public or restricted.
- Which image dimensions suit your page design.
- How long your application keeps a record after an asset is deleted.

Those are application design decisions. A secure workflow combines service configuration with server-side rules.

## Exercise 1: Match the term

Match each item to its meaning.

1. Public ID
2. Transformation
3. Original asset
4. Upload preset

A. Reusable upload defaults and rules
B. The source file sent to the service
C. An instruction for changing a delivered version
D. The identifier used to refer to an asset

### Answer

1-D, 2-C, 3-B, 4-A.

## Exercise 2: Choose what belongs in the database

A product needs its title, Cloudinary asset identifier, and thumbnail dimensions. Which information is useful to save? Should the application save its API secret in the product record?

### Answer

Save the product title and stable asset identifier. Save dimensions only if the application needs them for layout, validation, or display logic. Never save the API secret in a product record. Keep secrets in server-side configuration.

## Exercise 3: Design a development workflow

A team is testing uploads before launch. Name two ways to avoid mixing test media with real customer media.

### Answer

Use a separate development environment or account configuration, and use clearly marked test IDs or folders. Also keep test credentials separate from production credentials.

## Coding challenge: summarize an upload result

Write a function that accepts an upload response and returns only the fields a media library needs. Validate the required identifier and dimensions.

### Solution

```js
function summarizeImageUpload(result) {
  if (!result || typeof result.public_id !== "string") {
    throw new Error("Upload response must include a public ID");
  }

  if (!Number.isFinite(result.width) || !Number.isFinite(result.height)) {
    throw new Error("Upload response must include numeric dimensions");
  }

  return {
    publicId: result.public_id,
    resourceType: result.resource_type ?? "image",
    width: result.width,
    height: result.height,
  };
}

const summary = summarizeImageUpload({
  public_id: "recipes/vegetable-bowl",
  resource_type: "image",
  width: 1600,
  height: 1200,
  api_key: "do-not-store-this-field",
});

console.log(summary);
```

The result contains the asset identifier, resource type, and dimensions. Extra properties such as credentials are ignored because the function returns only an explicit allowlist.

## Key takeaways

- Cloudinary manages media tasks, while your application owns its user and business rules.
- Store an original once and request the versions a page needs.
- An asset has identifiers and metadata that help the application manage it.
- Choose upload methods based on authorization and risk.
- Never rely on a public ID alone to protect sensitive content.

## References

- [Cloudinary documentation](https://cloudinary.com/documentation)

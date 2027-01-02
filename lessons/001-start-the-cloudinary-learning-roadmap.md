# Chapter 001 - Start the Cloudinary Learning Roadmap

## What you will learn

This course shows how a web application can accept media, organize it, create useful versions, and deliver those versions to people. We will practice with images, video, audio, and ordinary files. You do not need to know every feature before beginning. Build one small workflow at a time.

Cloudinary is a media service. Think of it as a place where an application can store an original asset, keep information about that asset, produce transformed versions, and deliver them through URLs. Your application still decides who may upload, what the interface looks like, and how users interact with the media.

## The five-stage media journey

A simple media workflow has five stages:

1. **Upload**: Transfer a file from a computer, browser, or server.
2. **Store**: Keep the original asset and its identifying information in an environment.
3. **Manage**: Search, tag, rename, or remove assets.
4. **Transform**: Produce a resized, cropped, compressed, or reformatted version.
5. **Deliver**: Put a URL in a page or application so a person can view the result.

Imagine a small shop uploading a photo of a blue backpack. The original is uploaded once. The shop may deliver a square thumbnail in a product grid and a wider image on the product detail screen. These are different views of the same source asset.

## A first picture of the pieces

```text
Visitor selects a file
        |
        v
Application checks the request
        |
        v
Cloudinary stores the asset
        |
        +--> asset details: public ID, format, dimensions, tags
        |
        +--> transformed delivery URL for a thumbnail
        |
        +--> transformed delivery URL for a larger view
```

The application and the media service have different responsibilities. A browser can show a file picker, but a secure server should decide which uploads are allowed and should keep private credentials.

## Words used throughout the course

- **Asset**: A stored image, video, audio file, or other media file.
- **Original**: The source asset as uploaded.
- **Public ID**: A unique application-friendly identifier used to address an asset.
- **Delivery URL**: An address that returns an asset to a browser or another client.
- **Transformation**: An instruction to change how an asset is delivered, such as making it 320 pixels wide.
- **Upload preset**: A reusable set of upload rules and defaults.
- **Environment**: A collection of account settings and assets, often used to separate development from production.
- **SDK**: A library that wraps API operations in functions for a programming language.

A file name and a public ID are related ideas, but they are not always identical. A user might upload `Blue Backpack Final 2.jpg`, while the application assigns the cleaner public ID `products/blue-backpack`.

## A small URL example

A delivery URL contains a cloud environment, an asset type, optional transformation instructions, and the asset identifier. The exact URL is covered later. For now, notice the idea:

```text
[delivery host]/[cloud name]/image/upload/[transformation]/[public ID].[format]
```

Read it as: deliver an image from the `demo` environment, transform it to a width of 320, and locate it by its public ID. This is only a shape example. A real application uses its own environment and asset identifier.

## How the course is organized

- Chapters 001-008 introduce the service, assets, accounts, and a Node.js setup.
- Chapters 009-020 teach upload workflows, presets, browser uploads, and credential safety.
- Chapters 021-031 cover delivery URLs, transformations, and responsive images.
- Chapters 032-041 focus on asset management, security, APIs, and application integrations.
- Chapters 042-054 cover video, audio, accessibility, caching, migration, troubleshooting, and operations.
- Chapters 055-057 apply the skills in complete projects.
- Chapters 058-060 provide review, exercises, and a study plan.

You can learn the ideas without implementing every programming language. The code examples use JavaScript and Node.js as a consistent path. When a project uses a different runtime, the same responsibilities still apply: validate input, protect secrets, store useful identifiers, and deliver the right asset.

## Safe practice rules

1. Use sample files that you own or are allowed to use.
2. Never put an API secret into browser JavaScript, a public repository, or a mobile app bundle.
3. For public browser uploads, use a restricted preset or ask your server to create a signed request.
4. Validate file size, allowed types, and application rules on the server.
5. Practice destructive operations such as deleting assets in a test environment.
6. Keep the original asset when you need to produce multiple delivery sizes.

## Exercise 1: Put the stages in order

Put these actions in the correct order: deliver a thumbnail, upload a source photo, create the thumbnail transformation, store the original.

### Answer

1. Upload the source photo.
2. Store the original and its asset details.
3. Create or request the thumbnail transformation.
4. Deliver the thumbnail URL to the page.

The service can generate a transformation when it is first requested, or an application can prepare it earlier. We will study both approaches later.

## Exercise 2: Pick the right responsibility

A visitor chooses a profile photo. Decide which part is responsible for each action: browser interface, application server, or media service.

1. Show a file picker.
2. Enforce that files are below the application's size limit.
3. Store the uploaded image and return an asset identifier.
4. Display a square cropped version.
5. Keep a private API secret hidden from visitors.

### Answer

1. Browser interface.
2. Application server should enforce the business rule. The upload configuration can also impose limits as an additional safeguard.
3. Media service.
4. The application requests a transformed delivery version from the media service, then displays it.
5. Application server. A private secret must never be sent to the browser.

## Exercise 3: Choose useful identifiers

A user uploads `IMG_0032.JPG` for a team page. Suggest a stable public ID and explain why the raw filename may be a poor choice.

### Example answer

Use `team/quarterly-meeting` if the application knows the content and the ID is not already in use. The original filename may be confusing, duplicated, or contain spaces. A readable, stable ID makes it easier for developers to identify the asset. The application should still handle conflicts deliberately.

## Coding challenge: plan an avatar workflow

Write a small JavaScript function that accepts a user ID and an uploaded asset result, then returns the user profile data your application wants to save. The function should not save a secret or the temporary local file name.

### Solution

```js
function buildProfileImageRecord(userId, uploadResult) {
  if (!userId) {
    throw new Error("A user ID is required");
  }

  if (!uploadResult?.public_id || !uploadResult?.secure_url) {
    throw new Error("The upload result is missing an asset ID or URL");
  }

  return {
    userId,
    imagePublicId: uploadResult.public_id,
    imageUrl: uploadResult.secure_url,
  };
}

const uploadResult = {
  public_id: "profiles/user-42/avatar",
  secure_url: "https://res.cloudinary.com/demo/image/upload/profiles/user-42/avatar.jpg",
};

const record = buildProfileImageRecord("user-42", uploadResult);
console.log(record);
```

Expected value:

```js
{
  userId: "user-42",
  imagePublicId: "profiles/user-42/avatar",
  imageUrl: "https://res.cloudinary.com/demo/image/upload/profiles/user-42/avatar.jpg"
}
```

The application stores an identifier and a delivery address that it needs. It does not store a secret in a profile record. In a production design, the application may choose to store only the public ID and build a delivery URL when needed.

## Key takeaways

- Media workflows have upload, storage, management, transformation, and delivery stages.
- A stored original can produce many delivery versions.
- Public IDs help applications refer to assets consistently.
- Browsers handle the interface, servers protect business rules and secrets, and the media service stores and delivers assets.
- Practice with safe sample files and a development environment before changing production data.


## References

- [Cloudinary documentation](https://cloudinary.com/documentation)

# Chapter 010 - Upload Assets with the Upload API

## What the Upload API does

The Upload API receives a file and stores it as an asset in a Cloudinary environment. An upload request includes the file plus optional parameters that control its identifier, resource type, tags, metadata, access, and transformations.

In Node.js, the SDK wraps the HTTP request in an asynchronous function. The server waits for the response and then uses the returned asset details.

## Upload a local image from Node.js

This example assumes Chapter 008's server configuration is available and the local file exists.

```js
import { cloudinary } from "./cloudinaryClient.js";

const result = await cloudinary.uploader.upload("./practice-assets/mug.jpg", {
  resource_type: "image",
  public_id: "practice/mug-front",
  overwrite: false,
  tags: ["practice", "ceramics"],
});

console.log({
  publicId: result.public_id,
  format: result.format,
  width: result.width,
  height: result.height,
});
```

The public ID makes the asset easier to locate. Setting `overwrite: false` expresses that this example should not silently replace an existing asset. Check option names and defaults for the installed SDK version.

## Use automatic resource detection carefully

An SDK can be asked to detect the asset type automatically:

```js
const result = await cloudinary.uploader.upload("./practice-assets/clip.mp4", {
  resource_type: "auto",
  public_id: "practice/clip-one",
});
```

Automatic detection is convenient when an endpoint accepts several file kinds. Your application should still validate which detected types are allowed for that feature. Do not make a user-facing image upload accept arbitrary files just because detection is available.

## Upload from a server request

A server endpoint often receives a file through a multipart form parser. The exact parser configuration depends on your framework. After applying authorization and validation, pass the server-side temporary file path to the SDK:

```js
async function saveProfilePhoto(file, userId) {
  if (!file || file.mimetype !== "image/jpeg") {
    throw new Error("Choose a JPEG profile photo");
  }

  if (file.size > 5 * 1024 * 1024) {
    throw new Error("The photo must be 5 MB or smaller");
  }

  const result = await cloudinary.uploader.upload(file.path, {
    resource_type: "image",
    public_id: `profiles/${userId}/avatar`,
    overwrite: true,
    invalidate: true,
  });

  return {
    publicId: result.public_id,
    format: result.format,
    width: result.width,
    height: result.height,
  };
}
```

This sample assumes `userId` came from authenticated server state, not from a field the visitor can edit. A real application should also validate the file contents, use a safe upload preset or policy, and decide how prior versions are retained.

## Upload a raw document

For a file that should be stored as a raw asset rather than transformed as an image, set the resource type deliberately:

```js
const result = await cloudinary.uploader.upload("./practice-assets/guide.pdf", {
  resource_type: "raw",
  public_id: "practice/guide",
  tags: ["training-material"],
});
```

If the document contains private information, choose a suitable access policy. The example does not by itself make the document private.

## Upload a video

For a video asset, specify the video resource type or use automatic detection when the endpoint is intentionally multi-purpose:

```js
const result = await cloudinary.uploader.upload("./practice-assets/walkthrough.mp4", {
  resource_type: "video",
  public_id: "practice/walkthrough",
  tags: ["training", "walkthrough"],
});

console.log(result.public_id, result.duration);
```

Large video files may require chunked uploading. That workflow is covered later. Do not assume that every account plan has identical size or processing limits.

## Handle errors and clean up

Upload calls can fail because of invalid credentials, a missing file, a file policy, a network issue, or an account limit. Return a useful message without exposing secrets or raw internal details.

```js
async function uploadPracticeImage(filePath) {
  try {
    const result = await cloudinary.uploader.upload(filePath, {
      resource_type: "image",
      folder: "practice",
      overwrite: false,
    });
    return { ok: true, publicId: result.public_id };
  } catch (error) {
    console.error("Image upload failed:", error.message);
    return { ok: false, message: "The image could not be uploaded. Try again." };
  }
}
```

Log enough information for developers to debug, but never print private credentials or sensitive file contents. In server request handlers, also remove temporary files when the request is finished if your file parser does not clean them automatically.

## Exercise 1: Select upload options

You need to upload a training clip, avoid accidental overwrite, and add a searchable tag. What options should you set?

### Answer

Set `resource_type` to `video`, choose a stable `public_id`, set `overwrite` to `false` when the asset must not replace an existing one, and add a tag such as `training`.

## Exercise 2: Find the authorization bug

This code uses `req.body.userId` to construct an avatar ID. Why is that risky?

```js
const id = `profiles/${req.body.userId}/avatar`;
```

### Answer

A visitor can modify request fields and may select another person's user ID. Use the user ID from verified server-side authentication state, then apply the application's authorization rules.

## Exercise 3: Improve the response

A route returns the entire SDK upload response to a browser. Why might that be poor design? What should it return instead?

### Answer

The SDK response may contain fields the browser does not need and can expose internal details. Return an allowlisted object with fields such as the public ID, resource type, dimensions, and an application-generated status.

## Coding challenge: create an image upload helper

Write a server helper that accepts a file path and a trusted user ID, uploads the image to a stable avatar ID, and returns a small summary. Reject missing inputs.

### Solution

```js
async function uploadAvatar(filePath, trustedUserId) {
  if (typeof filePath !== "string" || !filePath.trim()) {
    throw new Error("A file path is required");
  }

  if (typeof trustedUserId !== "string" || !/^[a-z0-9-]+$/i.test(trustedUserId)) {
    throw new Error("A valid authenticated user ID is required");
  }

  const result = await cloudinary.uploader.upload(filePath, {
    resource_type: "image",
    public_id: `profiles/${trustedUserId}/avatar`,
    overwrite: true,
    tags: ["profile-avatar"],
  });

  return {
    publicId: result.public_id,
    resourceType: result.resource_type,
    width: result.width,
    height: result.height,
  };
}
```

The helper takes a trusted user ID, fixes the resource type to image, and returns only fields the profile feature needs. It intentionally does not accept arbitrary upload options from an untrusted request.

## Key takeaways

- Use the Upload API for server-side asset ingestion.
- Set resource type and overwrite behavior deliberately.
- Treat automatic detection as a convenience, not a replacement for validation.
- Return a small allowlisted response to the browser.
- Keep credentials server-side and handle temporary files and errors safely.

## References

- [Cloudinary Node.js upload](https://cloudinary.com/documentation/node_image_and_video_upload)

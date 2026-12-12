# Chapter 057 - Capstone: Build a Secure Media Upload Portal

This capstone shows a basic upload portal that accepts an image from an authenticated user, checks the request, sends the file to Cloudinary from a trusted server, and stores a pending application record. Private assets do not receive a permanent public link in the browser.

The example proxies file bytes through the application server. Direct signed uploads can reduce server bandwidth, but still require the same authentication, policy, and moderation decisions.

## 1. Define the portal rules

This example uses these rules:

- Only signed-in users may upload.
- Only JPEG, PNG, or WebP images are accepted.
- Each file must be at most 5 MB.
- The server chooses the folder and unique public ID.
- The asset uses authenticated delivery.
- The application record remains `pending-review` until moderation or review approves it.
- The API secret stays on the server.

Change these rules to match your product and privacy requirements.

## 2. Install server packages

```bash
npm install express multer cloudinary
```

Use a request-size limit in your server or reverse proxy as well as the file limit in the application.

## 3. Configure the server SDK

```js
import { v2 as cloudinary } from "cloudinary";

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET
});
```

Set these values in the server's protected environment. Do not use a client-exposed variable name or commit real credentials.

## 4. Configure the upload parser

Memory storage is suitable only for small files with strict limits. Larger files should use streaming storage and appropriate backpressure.

```js
import multer from "multer";

const allowedMimeTypes = new Set([
  "image/jpeg",
  "image/png",
  "image/webp"
]);

const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 5 * 1024 * 1024, files: 1 },
  fileFilter(req, file, callback) {
    if (!allowedMimeTypes.has(file.mimetype)) {
      return callback(new Error("Unsupported image type"));
    }
    callback(null, true);
  }
});
```

The MIME type is user-controlled and is not proof of file contents. For stronger validation, inspect file signatures or decode the image with a trusted image library before upload.

## 5. Upload to Cloudinary from the server

Use an authenticated route and a server-generated ID. The user must not choose an arbitrary folder or overwrite another asset.

```js
import crypto from "node:crypto";

function uploadImageBuffer(buffer, userId) {
  return new Promise((resolve, reject) => {
    const publicId = `portal/${userId}/${crypto.randomUUID()}`;
    const stream = cloudinary.uploader.upload_stream(
      {
        resource_type: "image",
        type: "authenticated",
        folder: "secure-uploads",
        public_id: publicId,
        overwrite: false
      },
      (error, result) => {
        if (error) return reject(error);
        resolve(result);
      }
    );

    stream.end(buffer);
  });
}
```

The exact folder and access behavior should be verified for your account's folder mode and delivery configuration. The `authenticated` delivery type requires a supported access flow when the asset is viewed.

## 6. Create the upload route

`requireUser` is an application middleware that verifies the session. Add CSRF protection when using cookie-based sessions and apply rate limits to this endpoint.

```js
app.post(
  "/api/media",
  requireUser,
  upload.single("image"),
  async (req, res, next) => {
    try {
      if (!req.file) {
        return res.status(400).json({ error: "Choose an image to upload" });
      }

      await verifyImageContents(req.file.buffer, req.file.mimetype);

      const asset = await uploadImageBuffer(req.file.buffer, req.user.id);
      const record = await database.media.create({
        ownerId: req.user.id,
        publicId: asset.public_id,
        assetId: asset.asset_id,
        resourceType: asset.resource_type,
        status: "pending-review",
        originalBytes: asset.bytes
      });

      return res.status(201).json({
        id: record.id,
        status: record.status
      });
    } catch (error) {
      next(error);
    }
  }
);
```

Do not return an unrestricted delivery URL for a private asset. If the Cloudinary upload succeeds but the database write fails, log the operation and clean up the orphaned asset or reconcile it with a background job.

## 7. Build a simple browser form

The browser submits the file to your own application endpoint. It does not receive Cloudinary credentials.

```jsx
import { useState } from "react";

function MediaUploadForm() {
  const [message, setMessage] = useState("");
  const [busy, setBusy] = useState(false);

  async function submit(event) {
    event.preventDefault();
    const form = event.currentTarget;
    const file = form.elements.image.files[0];
    if (!file) return setMessage("Choose an image first.");
    if (file.size > 5 * 1024 * 1024) {
      return setMessage("Choose an image smaller than 5 MB.");
    }

    const body = new FormData();
    body.append("image", file);
    setBusy(true);
    setMessage("");

    try {
      const response = await fetch("/api/media", {
        method: "POST",
        body,
        credentials: "same-origin"
      });
      const result = await response.json();
      if (!response.ok) throw new Error(result.error ?? "Upload failed");
      setMessage(`Upload received. Current status: ${result.status}.`);
      form.reset();
    } catch (error) {
      setMessage(error.message);
    } finally {
      setBusy(false);
    }
  }

  return (
    <form onSubmit={submit}>
      <label htmlFor="media-image">Choose an image</label>
      <input
        id="media-image"
        name="image"
        type="file"
        accept="image/jpeg,image/png,image/webp"
        required
      />
      <button type="submit" disabled={busy}>
        {busy ? "Uploading..." : "Upload image"}
      </button>
      <p role="status">{message}</p>
    </form>
  );
}
```

The browser checks size for quick feedback, but the server remains responsible for enforcing the limit. Add a CSRF token header or hidden field if your session setup requires it.

## 8. Keep pending content private

The portal should not show pending assets in a public gallery. Store moderation status and only return records that are approved. Authorized staff can review them through a server endpoint.

```js
const publicMedia = await database.media.findMany({
  where: { status: "approved" }
});
```

For viewing an authenticated asset, the server checks the viewer's permission and creates the approved delivery authorization. Do not rely on hiding the public ID in the React app.

## 9. Add operational safeguards

Before releasing the portal:

1. Add upload rate limits and per-user quotas.
2. Inspect actual file contents, not only the extension or MIME type.
3. Apply moderation when user-generated content requires it.
4. Add CSRF protection for cookie-authenticated forms.
5. Log a safe event record without API secrets or private file data.
6. Handle cleanup if the Cloudinary upload succeeds but the database write fails.
7. Verify that a pending authenticated asset cannot be delivered publicly.

## Exercises with answers

### Exercise 1: Who chooses the public ID?

**Answer:** The trusted server should generate it for this portal. This prevents collisions and stops clients from choosing someone else's ID.

### Exercise 2: Is the browser's `accept` attribute security enforcement?

**Answer:** No. It guides the file picker. The server and upload policy must validate the request independently.

### Exercise 3: Why is the asset pending review?

**Answer:** An upload succeeding does not mean its content is appropriate for public display. Keep it unavailable until moderation or an authorized reviewer approves it.

### Exercise 4: Should the server return the API secret or a permanent public URL?

**Answer:** No. The secret never leaves the server, and a private asset should use an authorized delivery flow rather than an unrestricted permanent public link.

## Coding challenge: enforce ownership before deletion

Write a route helper that only lets the owner request deletion of a media record and marks it for review before the actual asset is destroyed.

### Solution

```js
async function requestMediaDeletion(user, mediaId) {
  const record = await database.media.findById(mediaId);
  if (!record || record.ownerId !== user.id) {
    throw new Error("Media record not found");
  }

  return database.media.update(record.id, {
    status: "pending-deletion",
    deletionRequestedAt: new Date().toISOString()
  });
}
```

A separate authorized worker can verify references, destroy the asset, and mark the record deleted. This avoids immediate irreversible deletion from an unreviewed browser action.

## Chapter recap

- Authenticate users and apply size, type, quota, and rate-limit checks.
- Keep the API secret on the server and generate IDs there.
- Validate file contents beyond the browser's file picker hints.
- Keep assets private and pending until review approves them.
- Design cleanup and deletion as deliberate workflows, not blind client commands.

## References

- [Cloudinary client-side uploading](https://cloudinary.com/documentation/client_side_uploading)

# Chapter 012 - Use Unsigned Uploads Safely

## What unsigned upload means

An unsigned upload does not include a signature created with the API secret. The browser can name an unsigned upload preset and send a file using the allowed public upload flow. This avoids placing the secret in the browser, but it also means the preset must be treated as a public capability.

If a visitor can use the preset, an attacker may try to use it too. The preset should allow only the actions the feature needs. Do not think of the preset name as a password.

## When unsigned upload can fit

It can be suitable for a low-risk public workflow when:

- The accepted asset types are narrow.
- File sizes and other limits are configured.
- The upload is isolated from sensitive assets.
- User-submitted content is reviewed before public display when needed.
- The application has a way to associate legitimate results with its own records.
- Abuse controls, monitoring, and cleanup are planned.

It is usually a poor fit when each upload must be authorized for a particular account, when the file is sensitive, or when the request must contain trusted user-specific parameters. Use a server-authorized signed workflow for those cases.

## Restrict the preset

For a public profile image flow, consider:

- Image-only resource handling.
- An allowlist of practical formats.
- A reasonable maximum size.
- A fixed folder or controlled naming policy.
- A default tag that helps find these assets.
- A moderation or review process before display.
- No option that exposes secrets or permits unrestricted account administration.

The precise controls depend on account features and configuration. Test with a valid image, a disallowed file, and a file above the limit.

## Browser checks are only feedback

A browser can validate size and MIME type before sending a file:

```js
function checkPublicImage(file) {
  const accepted = ["image/jpeg", "image/png", "image/webp"];
  const maxBytes = 4 * 1024 * 1024;

  if (!file) return "Select an image.";
  if (!accepted.includes(file.type)) return "Choose JPEG, PNG, or WebP.";
  if (file.size > maxBytes) return "The file must be no larger than 4 MB.";
  return null;
}
```

This improves the experience but can be bypassed. The preset and server-side application policy must enforce important rules. Do not treat a browser's `file.type` as proof of file contents.

## Verify and associate the result

After an unsigned upload, the browser may receive an asset result. The application should not trust a browser-provided public ID as proof that the uploaded file is allowed or belongs to the current user.

A safer sequence is:

1. The application creates an upload attempt record with a random identifier.
2. The browser uploads using the narrow preset.
3. The browser reports the result to the application.
4. The server checks the result through a trusted mechanism or receives a verified notification.
5. The server associates the verified asset with the attempt and user.
6. The asset becomes visible only after application checks pass.

The exact verification mechanism depends on the integration. The important principle is that privileged application decisions must be made from trusted server-side data.

## Limit abuse and clean up

An unrestricted public upload can consume storage and processing. Consider rate limits, bot protection, account usage monitoring, moderation, expiration or cleanup for rejected uploads, and alerting when usage changes unexpectedly. Keep public submissions separate from private or production collections.

Do not automatically make every uploaded asset visible on a public page. Store an application status such as `pending`, `approved`, or `rejected`, and display only approved records.

## Exercise 1: Rate the risk

A public preset accepts all resource types and has no size limit. A small community page uses it for avatar images. Name three problems.

### Answer

It accepts unnecessary file types, permits oversized uploads, and can be abused to consume account resources. It may also create confusing or unsafe assets in the library. Restrict formats and size, separate submissions, and apply abuse controls.

## Exercise 2: Can the browser decide ownership?

A browser sends `userId: "user-17"` together with an unsigned upload result. Can the server safely attach the asset to that user based only on the request body?

### Answer

No. The browser can change request fields. The server should use the authenticated identity from its own session or token and verify that the uploaded asset belongs to the corresponding upload attempt.

## Exercise 3: Pick a workflow

Choose unsigned or signed for each case and explain briefly.

1. A public event page accepts low-risk photos that require moderator approval.
2. A private medical portal accepts patient records.
3. A signed-in user changes a profile image, and every upload must use that user's account ID.

### Answer

1. A restricted unsigned preset may fit if abuse controls, validation, and review are strong.
2. Use a server-authorized signed flow with strict access controls.
3. Prefer a signed flow so the server can verify the user and issue only the intended parameters.

## Coding challenge: gate public upload results

Create a small function that validates a verified upload event before an asset can enter a pending review queue. It should reject an unexpected type, missing ID, or too-large file.

### Solution

```js
function toPendingImage(event, maxBytes) {
  if (!event || event.resourceType !== "image") {
    throw new Error("Only image uploads are accepted");
  }

  if (typeof event.publicId !== "string" || !event.publicId.trim()) {
    throw new Error("A verified asset ID is required");
  }

  if (!Number.isFinite(event.bytes) || event.bytes <= 0 || event.bytes > maxBytes) {
    throw new Error("The uploaded file is outside the allowed size range");
  }

  return {
    publicId: event.publicId,
    status: "pending-review",
    submittedAt: new Date().toISOString(),
  };
}

const queueItem = toPendingImage(
  { resourceType: "image", publicId: "event/entry-84", bytes: 850_000 },
  4 * 1024 * 1024,
);
```

This function expects trusted, verified event data. It does not prove authenticity by itself. Verification must happen before calling it.

## Key takeaways

- Unsigned presets are public capabilities, not secrets.
- Restrict the preset to a specific upload feature.
- Client checks improve feedback but are not security controls.
- Verify results on the server before associating them with users or showing them publicly.
- Monitor abuse and keep unreviewed submissions separate from approved content.

## References

- [Cloudinary client-side uploading](https://cloudinary.com/documentation/client_side_uploading)

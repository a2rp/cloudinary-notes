# Chapter 020 - Protect Credentials and Validate User Uploads

## Treat uploads as untrusted input

A file upload is input from outside your application. A filename, extension, MIME type, public ID, and metadata value can all be manipulated. A safe upload flow checks who is uploading, which feature they are using, what the file is, and where it will be stored.

Security is a combination of layers:

1. Authenticate the user.
2. Authorize the user for the specific upload purpose.
3. Validate file size and expected type.
4. Use a restricted preset or server-generated signature.
5. Choose resource type, destination, and access policy on the server.
6. Verify the result before connecting it to application data.
7. Monitor usage and clean up rejected or abandoned assets.

## Keep secrets out of client code

The API secret belongs only in a server environment variable or managed secret store. Do not place it in:

- A React component or frontend configuration.
- A browser storage value.
- A mobile application bundle.
- A public repository or issue report.
- A log statement or error response.

Cloud names and API keys are not secrets in the same way, but use them only where the integration requires them. If a secret is exposed, rotate it promptly and investigate any unexpected activity.

## Enforce file rules on the server

A browser may filter the file picker and show a quick message. The server must independently check the rules. Example policy:

```js
const policies = {
  avatar: {
    resourceType: "image",
    maxBytes: 4 * 1024 * 1024,
    extensions: new Set(["jpg", "jpeg", "png", "webp"]),
  },
  supportDocument: {
    resourceType: "raw",
    maxBytes: 12 * 1024 * 1024,
    extensions: new Set(["pdf"]),
  },
};
```

The values are examples. Select limits appropriate to the application, account, and user experience. If the risk is high, inspect file contents using a trusted parser or scanning process instead of trusting the extension alone.

## Create server-controlled upload parameters

Do not pass `req.body` directly to the SDK:

```js
// Unsafe: a visitor may control every upload option.
await cloudinary.uploader.upload(file.path, req.body);
```

Choose fields from a server policy:

```js
function optionsForAvatar(userId) {
  return {
    resource_type: "image",
    public_id: `profiles/${userId}/avatar`,
    upload_preset: "profile-photo-signed",
    overwrite: true,
  };
}
```

`userId` must come from authenticated server state. Make overwrite behavior and access rules explicit.

## Validate identifiers and remote sources

If a public ID includes user-provided text, normalize it and reject path traversal or unexpected characters. If an application imports remote assets, use an allowlist rather than fetching arbitrary user-supplied locations. Both cases prevent users from selecting destinations or sources outside the intended feature.

```js
function validateRecordId(value) {
  if (typeof value !== "string" || !/^[a-z0-9-]{1,64}$/i.test(value)) {
    throw new Error("Invalid record ID");
  }
  return value;
}
```

A regular expression is only one part of security. Confirm the user has access to that record before using its ID.

## Protect sensitive media

Not all assets should be publicly delivered. Contracts, customer support attachments, private recordings, and identity documents need an access design. Use suitable authenticated or private delivery settings and ensure that the application checks the current user's permission before issuing access.

Do not rely on a hard-to-guess ID. Do not expose a private asset's reusable address in a page available to unauthorized people. Plan retention and deletion rules for sensitive files.

## Make errors useful but safe

The user should receive a clear message such as "The selected file is too large." Logs can include a request ID and safe error category. Avoid returning stack traces, API secrets, raw upload signatures, or sensitive filenames to the browser.

```js
function publicUploadError(error) {
  console.error("Upload operation failed", {
    message: error.message,
  });
  return {
    status: 400,
    body: { message: "The file could not be uploaded. Check it and try again." },
  };
}
```

Production logging should be configured so sensitive data is not collected inadvertently.

## Exercise 1: Find the trust boundary

A React page submits `public_id`, `resource_type`, `overwrite`, and `tags`. The server uses all four values unchanged. What is wrong?

### Answer

The browser controls parameters that can affect naming, type, replacement, and search. The server should authenticate the user, validate the request purpose, and construct these values from an allowlisted policy.

## Exercise 2: Pick the stronger check

Which is stronger for an important upload rule?

A. Hide files with an unsupported extension in the browser.

B. Enforce the allowed type and size on the server and in the upload configuration, with browser feedback as an extra convenience.

### Answer

B. Browser checks can be bypassed, so enforcement belongs in trusted server and service configuration.

## Exercise 3: Respond to a leaked secret

A developer accidentally pushes the API secret to a public repository. What are the first safe actions?

### Answer

Rotate or revoke the exposed secret immediately, check account activity for unexpected use, update trusted deployments with the new secret, and remove the exposed value from repository history according to the incident process. Deleting the file in a later commit alone is not enough.

## Coding challenge: validate a profile upload request

Write a helper that requires an authenticated user, checks file metadata, and returns only server-controlled upload options.

### Solution

```js
function profileUploadOptions({ userId, file }) {
  if (!userId || !file) {
    throw new Error("Authentication and a selected file are required");
  }

  const allowedTypes = new Set(["image/jpeg", "image/png", "image/webp"]);
  const maxBytes = 4 * 1024 * 1024;

  if (!allowedTypes.has(file.mimetype)) {
    throw new Error("Choose a supported image format");
  }
  if (!Number.isFinite(file.size) || file.size > maxBytes) {
    throw new Error("The image exceeds the size limit");
  }

  const safeId = validateRecordId(userId);
  return {
    resource_type: "image",
    public_id: `profiles/${safeId}/avatar`,
    upload_preset: "profile-photo-signed",
    overwrite: true,
  };
}
```

This helper assumes `userId` is taken from verified server authentication state. For stronger file validation, inspect the actual content. The service preset should enforce matching restrictions as an additional layer.

## Key takeaways

- Treat files and request fields as untrusted.
- Keep the API secret server-side and rotate it if exposed.
- Build upload parameters from server-controlled policy.
- Protect private assets with access rules and application authorization.
- Return clear user messages without exposing secrets or internal details.

## References

- [Cloudinary security](https://cloudinary.com/documentation/security)

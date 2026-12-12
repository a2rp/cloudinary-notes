# Chapter 049 - Add Moderation and Upload Safety Checks

User uploads can contain unexpected formats, oversized files, private information, or unsafe content. A reliable upload flow checks files before and after they are received, limits what the client may do, and keeps unreviewed content away from public pages.

## 1. Use multiple layers of checks

No single check is enough. A browser can help users choose acceptable files, but requests can be sent without your interface. Server-side authorization and upload policies are essential. Moderation and application review can catch content that format checks cannot.

Useful layers include:

1. Authenticate the user and check upload permission.
2. Set an upload quota and rate limit.
3. Validate size and accepted file categories.
4. Use a restrictive upload preset or signed upload policy.
5. Store files in a controlled folder with unique IDs.
6. Apply malware or content moderation checks when appropriate.
7. Keep assets pending until policy says they can be delivered.

## 2. Validate the file in the browser for feedback

Client-side checks can quickly explain why a selected file is not accepted. They improve usability, but are not a security boundary.

```js
const allowedTypes = new Set(["image/jpeg", "image/png", "image/webp"]);
const maxBytes = 5 * 1024 * 1024;

function validateSelectedFile(file) {
  if (!allowedTypes.has(file.type)) {
    return "Choose a JPG, PNG, or WebP image.";
  }
  if (file.size > maxBytes) {
    return "Choose an image smaller than 5 MB.";
  }
  return null;
}
```

The browser's MIME type can be missing or inaccurate. The server or upload policy must independently restrict the actual accepted types and file sizes.

## 3. Restrict upload presets

Unsigned upload presets can be used directly from a browser, so configure them defensively. Restrict allowed formats, prevent a client from choosing arbitrary public IDs when possible, and apply controlled upload behavior. Anyone who learns an unsigned preset name may be able to use it, so do not consider the name a secret.

An unsigned preset should be limited to what the public upload flow actually needs. Keep administrative settings, moderation policy, and sensitive account operations server-side.

## 4. Validate server-side quotas and ownership

Before returning a signed upload authorization or accepting a proxied upload, check the user, target record, file count, and storage policy.

```js
async function authorizeUpload(user, fileInfo) {
  if (!user) throw new Error("Sign-in required");
  if (!user.canUpload) throw new Error("Upload permission required");
  if (fileInfo.size > 5 * 1024 * 1024) throw new Error("File is too large");
  if (!new Set(["image/jpeg", "image/png", "image/webp"]).has(fileInfo.type)) {
    throw new Error("Unsupported image type");
  }

  const quota = await quotaService.check(user.id);
  if (!quota.allowed) throw new Error("Upload quota reached");
}
```

For direct browser uploads, the server can sign the allowed parameters, but the upload flow still needs to enforce relevant size and format rules. Avoid signing arbitrary folder names or public IDs supplied by the client.

## 5. Use unique IDs and avoid accidental replacement

For user-generated content, generate a unique ID on the server or use safe unique naming options. Do not let one user overwrite another user's asset by choosing a predictable public ID.

```js
const publicId = `ugc/${user.id}/${crypto.randomUUID()}`;
```

Check the user's ownership before replacing or deleting an existing asset. Use separate identifiers and folder policies for different content types when that simplifies review and cleanup.

## 6. Add moderation when content needs review

Moderation checks can use automated services or a human review process. An asset may move through states such as:

```text
received -> pending-review -> approved
                         -> rejected
```

Configure moderation using the supported feature or add-on for your account. Availability and behavior depend on the chosen moderation service and account configuration. Do not assume every moderation check is active by default.

## 7. Do not publish pending content

Keep an uploaded asset out of public lists until the application's review policy approves it. A common approach is to store the asset record as `pending`, then make it visible only after a verified moderation result or an authorized human decision.

```js
await database.media.create({
  ownerId: user.id,
  publicId: uploadResult.public_id,
  resourceType: uploadResult.resource_type,
  status: "pending-review"
});
```

The page that lists public content should filter by the approved state. Hiding a link from the interface alone does not secure an asset with public delivery; choose an appropriate delivery policy for pending content too.

## 8. Treat moderation notifications as untrusted until verified

If a moderation result arrives through a webhook, verify its signature and timestamp before changing the database. Make event processing idempotent, and allow only known moderation states. Chapter 041 covers the webhook workflow.

```js
const allowedStates = new Set(["approved", "rejected", "pending"]);

function normalizeModerationState(value) {
  if (!allowedStates.has(value)) {
    throw new Error("Unknown moderation state");
  }
  return value;
}
```

## 9. Provide a rejection and appeal path

If a file is rejected, tell the user what they can do next without exposing sensitive moderation details or another user's data. Keep an audit record of the decision and make the review process clear to authorized staff.

## 10. Monitor upload behavior

Track accepted and rejected upload counts, file sizes, moderation outcomes, and repeated failures. Alert on unusual spikes. Do not log file contents, credentials, or private URLs unnecessarily.

## Exercises with answers

### Exercise 1: Is a browser MIME check enough?

**Answer:** No. It helps with user feedback but can be bypassed. Enforce file policies through server-side checks and the upload configuration.

### Exercise 2: Is an unsigned preset name secret?

**Answer:** No. It can be discovered from client code or requests. Restrict the preset and plan for public use.

### Exercise 3: When should a moderated asset appear in a public gallery?

**Answer:** Only after the application has verified an approved moderation result or an authorized reviewer has approved it.

### Exercise 4: Why use unique public IDs for user uploads?

**Answer:** Unique IDs reduce collisions and prevent a user from accidentally replacing another user's file by selecting the same predictable ID.

## Coding challenge: approve only known moderation outcomes

Write a function that updates a media record only when the result is `approved` or `rejected`. Any other state should be rejected.

### Solution

```js
async function applyModerationResult(mediaId, result) {
  const state = normalizeModerationState(result);
  if (state !== "approved" && state !== "rejected") {
    throw new Error("A final moderation decision is required");
  }

  return database.media.update(mediaId, {
    status: state,
    moderatedAt: new Date().toISOString()
  });
}
```

Call this only after validating the notification signature or authenticating the staff reviewer. Also ensure the public gallery displays only records with an approved status.

## Chapter recap

- Use layered checks for identity, quotas, formats, file sizes, and content review.
- Browser validation improves feedback but can be bypassed.
- Restrict unsigned presets and never treat their names as secrets.
- Keep pending files out of public lists until policy approves them.
- Verify moderation notifications and audit the final decision.

## References

- [Cloudinary image moderation](https://cloudinary.com/documentation/image_moderation)

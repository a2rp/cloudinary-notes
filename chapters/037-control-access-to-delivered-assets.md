# Chapter 037 - Control Access to Delivered Assets

An asset being stored in a media account and a person being allowed to view it are separate concerns. Access control decides whether a visitor can retrieve a file. Plan delivery permissions based on the content, user experience, and sensitivity of each asset.

## 1. Start with the asset's audience

Ask who should be able to view the file:

- Anyone on the internet, such as a public product photo.
- A signed-in user, such as a private profile document.
- A specific customer or employee, such as an invoice or internal recording.

Public marketing images are different from identity documents or private reports. Classify assets before choosing a delivery method.

## 2. Understand delivery types

Cloudinary supports different delivery types. The `upload` type is commonly used for assets intended for normal public delivery. `private` and `authenticated` delivery are designed for more restricted cases and have different delivery and authorization behaviors. Exact features depend on account configuration and the delivery method used.

Illustrative URL paths may contain a type segment such as:

```text
.../image/upload/...
.../image/private/...
.../image/authenticated/...
```

Do not change a URL's path segment and assume you have implemented access control. Use the supported upload settings and authenticated delivery flow.

## 3. Choose the right control

For each asset category, document:

1. Whether the content can be public.
2. Whether a logged-in user must be checked by your application.
3. How long an access grant should last.
4. Whether the asset may be cached.
5. Whether a user can share or download it.

A private page does not automatically make its embedded file private. If the URL is publicly accessible, a visitor who obtains it may still retrieve the file.

## 4. Keep authorization in your application

For a protected file, the server should check the user's identity and permission before producing an access mechanism or returning file data.

```js
async function requestPrivateDocument(user, documentId) {
  const record = await database.documents.findById(documentId);

  if (!record || record.ownerId !== user.id) {
    throw new Error("Document not found");
  }

  // Continue with the delivery method configured for this asset.
  return createAuthorizedDelivery(record);
}
```

The application check decides whether this user can request the asset. A public ID by itself must not be treated as proof of permission.

## 5. Use signed delivery where appropriate

Some delivery methods can require a signature or an expiring authorization token. Generate these on the server with a secret that never reaches the browser. Use the supported SDK features for the selected delivery type and confirm the expiration behavior.

Conceptual flow:

```text
Browser asks for a protected asset
Server verifies the user's permission
Server creates a time-limited delivery authorization
Browser receives only the authorized delivery result
```

Avoid manually building signatures. Signing rules must match the service's exact canonicalization and parameter requirements.

## 6. Think about caching and sharing

Access control and caching interact. A long-lived cache can keep content available after a permission changes. A copied URL may be shared, and a user can save a file after receiving it. Choose cache and expiration behavior according to the risk of the content.

For sensitive assets:

- Use short-lived authorization when suitable.
- Avoid returning permanent public links.
- Revoke or rotate access according to the account's supported controls.
- Do not assume that removing a link erases downloaded copies.

## 7. Protect API secrets and administrative tools

API secrets belong only in a trusted server environment. Do not include them in JavaScript bundles, mobile app source, HTML, or public repositories. Use narrow server endpoints instead of proxying arbitrary Admin API operations.

Bad pattern:

```js
// Never expose this in browser code.
const apiSecret = "account-secret";
```

Better pattern:

```js
const apiSecret = process.env.CLOUDINARY_API_SECRET;
```

The environment variable must be set in the server deployment, not exposed as a client-side variable.

## 8. Avoid leaking protected URLs

Protected delivery URLs can leak through logs, analytics, browser history, referrer data, screenshots, or support tickets. Limit access to logs, scrub sensitive query values where applicable, and do not include protected URLs in public error messages.

If the content is highly sensitive, consult the organization's security and retention requirements before using a third-party media delivery flow. A delivery rule is only one part of a complete data-protection design.

## Exercises with answers

### Exercise 1: Is a login-only page enough?

The webpage checks that the user is signed in, but it embeds a permanent public file URL. Is the file protected?

**Answer:** Not necessarily. Anyone who obtains the public URL may retrieve the file. The asset delivery itself must use an appropriate access control design.

### Exercise 2: Where should a signing secret live?

**Answer:** In a server-side secret store or protected server environment variable. It must never be sent to a browser or committed to a public repository.

### Exercise 3: What can happen after a user downloads a file?

**Answer:** The user can retain or share that copy. Revoking future access cannot erase copies already downloaded.

### Exercise 4: What should happen before creating a protected link?

**Answer:** The server should authenticate the user, check that the user is allowed to view the particular asset, and then create the configured delivery authorization.

## Coding challenge: authorize before delivery

Write a route handler that checks document ownership before creating an authorized delivery value. The delivery helper is assumed to be server-side and configured for the account.

### Solution

```js
async function getDocumentDelivery(req, res) {
  const document = await database.documents.findById(req.params.id);

  if (!document || document.ownerId !== req.user.id) {
    return res.status(404).json({ error: "Document not found" });
  }

  const delivery = await createAuthorizedDelivery({
    publicId: document.publicId,
    resourceType: document.resourceType,
    expiresInSeconds: 300
  });

  return res.json({ delivery });
}
```

`createAuthorizedDelivery` represents the SDK-based signing or token flow configured for your asset type. Do not implement it by exposing the API secret or inventing a signature algorithm.

## Chapter recap

- Storage and delivery access are separate decisions.
- Use public delivery only for content intended to be public.
- Check authorization on the server before creating a protected delivery result.
- Keep signing secrets out of client code and public repositories.
- Account for expiration, caching, URL sharing, and downloaded copies.

## References

- [Cloudinary access control](https://cloudinary.com/documentation/control_access_to_media)

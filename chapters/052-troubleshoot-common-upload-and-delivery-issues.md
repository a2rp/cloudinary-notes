# Chapter 052 - Troubleshoot Common Upload and Delivery Issues

When an upload or delivery request fails, change one thing at a time and gather the facts first. A good troubleshooting process checks credentials, request parameters, asset identity, transformations, and cache behavior in a consistent order.

## 1. Start with a short diagnostic record

Record these details without exposing secrets:

- Operation: upload, search, transformation, or delivery.
- Cloud name or environment label.
- Resource type and delivery type.
- Public ID and transformation profile.
- SDK or CLI version.
- HTTP status and safe error message.
- Request ID or timestamp if available.

Do not copy API secrets, signed URLs, private files, or personal data into public issue reports.

## 2. Authentication errors

Common causes include a misspelled cloud name, mismatched API key and secret, missing environment variables, or credentials loaded for the wrong environment.

Check the configuration without printing the secret:

```js
const configured = {
  hasCloudName: Boolean(process.env.CLOUDINARY_CLOUD_NAME),
  hasApiKey: Boolean(process.env.CLOUDINARY_API_KEY),
  hasApiSecret: Boolean(process.env.CLOUDINARY_API_SECRET)
};

console.log(configured);
```

If configuration exists but authentication still fails, compare the credential pair in the account settings and verify that the process is reading the expected environment.

## 3. Invalid signature

An invalid signature can mean that the wrong secret was used or the signed parameter set does not match the request. Compare the timestamp and every signed field exactly. Ensure values are not changed after signing.

For browser uploads, generate a fresh signature on the server after the user chooses an allowed operation. Do not generate the signature and then let the browser change its folder, public ID, or other signed values.

## 4. Upload rejected or unsupported file

Check:

1. The chosen resource type is correct.
2. The file format is supported for upload.
3. The preset allows the format.
4. The file size is within policy.
5. The file is a valid file rather than only having a renamed extension.

Do not rely only on the filename extension. Validate file type and size through the upload policy and server-side checks.

## 5. CORS error in a browser

A browser may block a direct upload if the origin or request is not allowed by the account's cross-origin configuration. CORS errors are enforced by the browser and may obscure the response details.

Check the configured origin, request method, and required headers. Keep an allowlist of application origins. Do not solve a CORS problem by making API secrets public or disabling security controls.

## 6. Asset not found

For a not-found response, verify:

- The public ID spelling and case.
- The resource type: image, video, or raw.
- The delivery type: upload, private, or authenticated as appropriate.
- The correct product environment.
- Whether the asset was renamed or deleted.

For audio files, remember that Cloudinary uses the video resource type. A correct public ID with the wrong resource type can still fail.

## 7. Transformation error

Break a complex transformation into smaller pieces. Test a basic asset URL first, then add resize, crop, format, and effects one at a time. Check whether the asset is the expected type and whether the chosen transformation applies to it.

If strict transformation settings are enabled, the requested transformation may not be allowed. Add the intended transformation to the permitted configuration or use an already-approved profile.

## 8. Old media after an overwrite

An old file may be served from a CDN or browser cache. Confirm the upload response has a new version, update the generated delivery URL, and request invalidation if the workflow requires it. Wait for invalidation to propagate and test in a fresh browser session.

Do not guess a version number or add random query parameters as a cache workaround.

## 9. Video or audio will not play

Check:

- The format and codec are supported by the target browser.
- The video asset uses the correct resource type.
- The generated URL is for progressive delivery or an adaptive manifest as intended.
- The player has the module required for HLS or DASH.
- The asset has finished processing.
- Captions and poster paths are valid.

Test a simple progressive file first. Then add streaming or transformations after basic playback works.

## 10. Admin API search returns no results

Confirm that the asset exists in the selected product environment, that the search expression matches the actual metadata, and that the desired fields are included. Test one known asset with a direct lookup, then simplify the expression and add filters back gradually.

## 11. Large uploads fail or time out

Check network stability, chunk settings, file size limits, and server timeout configuration. Use the SDK's supported large-file upload method. Save upload progress if the application needs to resume. Do not retry a large upload repeatedly without tracking whether a previous attempt succeeded.

## 12. Use a troubleshooting decision tree

```text
Did the API request reach Cloudinary?
  No: check network, CORS, endpoint, and request construction.
  Yes: inspect the status and safe error details.

Is authentication valid?
  No: check cloud name, API key, API secret, and signature fields.
  Yes: check resource type, public ID, preset, and asset state.

Does the source asset work without transformations?
  No: check identity and delivery permissions.
  Yes: add transformations one at a time and inspect restrictions.
```

## Exercises with answers

### Exercise 1: What should be logged after a failed request?

**Answer:** Record operation type, safe error details, status, environment label, public ID when appropriate, and request ID. Never log the API secret.

### Exercise 2: A video returns not found, but the public ID is correct. What should you check?

**Answer:** Confirm the resource type is `video`, verify delivery type and product environment, and check whether the asset was renamed or removed.

### Exercise 3: How should you debug a complex transform?

**Answer:** Confirm the original asset works, then add one transformation at a time until the failure appears.

### Exercise 4: A browser reports CORS. Should you expose the API secret to fix it?

**Answer:** No. Fix the origin and request configuration or route the operation through a trusted server.

## Coding challenge: classify an upload failure

Write a helper that returns a user-friendly message for a few known status codes and a generic message for everything else.

### Solution

```js
function uploadErrorMessage(error) {
  switch (error.http_code) {
    case 400:
      return "Check the file and upload options, then try again.";
    case 401:
      return "The upload could not be authorized.";
    case 404:
      return "The requested asset or environment was not found.";
    case 429:
      return "Too many requests. Wait briefly and try again.";
    default:
      return "The upload failed. Please try again later.";
  }
}
```

The server log should retain safe diagnostic details for developers, while the browser receives a short message that does not expose credentials or private internals.

## Chapter recap

- Record safe diagnostic details before changing code.
- Check credentials and signed fields without logging secrets.
- Verify resource type, delivery type, public ID, and account environment.
- Simplify transformations and search expressions to isolate failures.
- Separate CDN/browser cache issues from upload failures.

## References

- [Cloudinary troubleshooting](https://cloudinary.com/documentation/troubleshooting)

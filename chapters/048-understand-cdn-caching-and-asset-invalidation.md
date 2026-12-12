# Chapter 048 - Understand CDN Caching and Asset Invalidation

A content delivery network, or CDN, keeps copies of media closer to viewers so pages can load faster. Caching improves delivery performance, but it means that an updated file may not appear everywhere immediately. Versioned URLs and invalidation are two ways to manage updates.

## 1. What happens when a viewer requests an asset?

At a high level:

```text
Browser requests a delivery URL
Nearby CDN checks for a cached response
If available and fresh, the CDN returns it
Otherwise, the CDN requests the asset and may cache the result
```

The browser can also keep its own copy. A proxy, another CDN, or a search service may keep copies outside Cloudinary's CDN as well.

## 2. Why an overwrite may show the old file

Suppose an application uploads a new photograph using the same public ID. The stored asset changes, but the old delivery URL may still point to a cached response. A visitor can continue seeing the previous file until the cached response expires or is invalidated.

This is not necessarily an upload failure. Check the upload result, generated version, exact URL, and cache layers separately.

## 3. Use asset versions in delivery URLs

An upload response includes a version value. Including the current version in a URL gives the new asset a different URL from an older cached version.

```js
const uploadResult = await cloudinary.uploader.upload(filePath, {
  public_id: "products/mug-blue",
  overwrite: true
});

const currentVersion = uploadResult.version;
console.log(currentVersion);
```

Use an SDK URL builder or the current response data to generate the delivery URL. Do not guess a future version number. A made-up version can cause inefficient caching behavior or a missing asset.

## 4. Request invalidation when replacing an asset

The Upload API supports invalidation for applicable operations. Invalidation asks the CDN to remove cached copies so a later request can retrieve the current stored asset.

```js
const result = await cloudinary.uploader.upload(filePath, {
  public_id: "products/mug-blue",
  overwrite: true,
  invalidate: true
});
```

Propagation is not instant. It can take from a few seconds to a few minutes, and user browsers or external systems may still have their own copies. For immediate application freshness, update the URL to the new version.

## 5. Versioning and invalidation work together

Versioning gives the application a new URL to request. Invalidation helps clear cached copies of older URLs. Use the actual version returned by the service and request invalidation when a replacement workflow needs old links to stop returning stale Cloudinary CDN content.

Do not use a version in the URL that is higher than the asset's actual version. Generate URLs from the upload response or stored current asset record.

## 6. Handle deletion and rename

Deleting or renaming an asset does not guarantee that every previously requested URL disappears immediately. Cached responses may remain available for a period. Use supported invalidation options for the relevant Upload API operation when appropriate, and understand the behavior for the account's delivery type.

Invalidation is not a way to erase a file already downloaded by a visitor. It also may not invalidate every special signed URL or custom CDN setup by default.

## 7. Know what invalidation cannot control

Invalidation affects supported CDN caches. It does not remove:

- A file already downloaded to a device.
- A screenshot or copy saved elsewhere.
- A response cached by a browser outside the service's control.
- Copies held by independent proxies or third-party systems.

For sensitive information, do not rely on a cache purge as the only access-control measure. Choose a suitable private delivery design before publishing.

## 8. Debug stale media step by step

When an old image appears:

1. Confirm the upload succeeded and the version changed.
2. Check that the application uses the newest generated URL.
3. Compare the URL's public ID, resource type, delivery type, and transformation.
4. Request invalidation if the workflow requires it.
5. Wait for the invalidation to propagate.
6. Test with a fresh browser session to rule out a local browser cache.

If the file is still stale, compare the exact URL and response headers. Two URLs that differ by transformation or delivery type may be separate cached resources.

## 9. Avoid cache-busting with random query strings

Appending arbitrary query parameters is not a reliable media-version strategy. Use the supported version value or another documented cache-control design. A random parameter can create unnecessary distinct cache entries and complicate operations.

## Exercises with answers

### Exercise 1: Why might an old image still appear?

**Answer:** A CDN or browser may still have a cached response for the old URL, even if the stored asset has already been replaced.

### Exercise 2: What version should a new delivery URL use?

**Answer:** Use the actual current version returned by the upload or asset details. Do not invent a version number.

### Exercise 3: Is invalidation immediate everywhere?

**Answer:** No. CDN invalidation takes time to propagate and cannot control browser or external copies.

### Exercise 4: Does invalidation erase a downloaded copy?

**Answer:** No. A downloaded file or screenshot is outside the CDN's control.

## Coding challenge: replace an image and return the new URL data

Write a server-side function that overwrites a known product image, requests invalidation, and returns the actual version and public ID from the upload response.

### Solution

```js
async function replaceProductImage(filePath, publicId) {
  const result = await cloudinary.uploader.upload(filePath, {
    public_id: publicId,
    resource_type: "image",
    overwrite: true,
    invalidate: true
  });

  return {
    publicId: result.public_id,
    version: result.version,
    secureUrl: result.secure_url
  };
}
```

Save the returned current version in the application record and generate delivery URLs from it. Keep this operation on the server and authorize the person requesting the replacement.

## Chapter recap

- CDNs and browsers cache media to improve speed.
- An overwritten file may not immediately appear at an old URL.
- Use the current version from an upload response to generate a fresh URL.
- Request invalidation when old CDN copies need to be cleared, but allow time for propagation.
- Invalidation cannot erase copies already downloaded or held outside the CDN.

## References

- [Cloudinary CDN and caching](https://cloudinary.com/documentation/invalidate_cached_media_assets_on_the_cdn)

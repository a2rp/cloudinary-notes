# Chapter 033 - Search Assets with the Admin API

When a media library contains only a few files, a person can browse it by hand. As it grows, an application may need to find assets by folder, public ID, type, date, or other metadata. The Cloudinary Admin API provides server-side operations for inspecting and listing assets.

The Admin API is different from a delivery URL. A delivery URL displays an asset. An Admin API call asks the service to manage or describe assets. Keep such calls on a trusted server because they use credentials that must not be exposed to browsers.

## 1. Search versus list

Use a resource lookup when you already know an asset's public ID. Use a listing or search operation when you want to discover matching assets.

Examples:

- Look up `products/mug-blue` when your database already has that ID.
- List recent images in a known folder when building an admin screen.
- Search metadata such as tags when users need to filter a library.

Do not download every asset and filter it in your application. Ask the API for only the fields and results your screen needs.

## 2. Configure server-side credentials

This Node.js setup reads account credentials from environment variables. Keep the secret in a server environment and out of source control.

```js
import { v2 as cloudinary } from "cloudinary";

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET
});
```

If a browser needs to display search results, have it call your application endpoint. The server authenticates the user, checks permission, makes the Admin API request, and returns a limited response.

## 3. List assets by a known prefix

The resource listing API can retrieve assets whose public IDs begin with a given prefix. The precise options depend on SDK version, so check the installed SDK when wiring an example into a project.

```js
const result = await cloudinary.api.resources({
  resource_type: "image",
  type: "upload",
  prefix: "products/",
  max_results: 25
});

const summaries = result.resources.map((asset) => ({
  publicId: asset.public_id,
  format: asset.format,
  width: asset.width,
  height: asset.height,
  bytes: asset.bytes
}));

console.log(summaries);
```

`max_results` limits how many records come back in one response. A small limit keeps admin screens responsive and prepares you to handle pagination.

## 4. Search with an expression

Search supports structured expressions, such as selecting images with a tag or assets in a folder. This example searches for uploaded images with the `summer` tag:

```js
const result = await cloudinary.search
  .expression("resource_type:image AND tags=summer")
  .sort_by("created_at", "desc")
  .max_results(20)
  .execute();

console.log(result.resources.map((asset) => asset.public_id));
```

Search syntax and supported fields can depend on API capabilities and account configuration. Start with a narrow query, inspect its results, and add filters one at a time.

Example query ideas:

```text
resource_type:image AND folder=products
resource_type:video AND tags=training
resource_type:image AND format=png
```

Treat these as expression examples to adapt and verify in your environment. Folder naming and structured metadata may require different filters depending on how the library is organized.

## 5. Return only what the screen needs

An Admin API result may contain many fields. A user-facing admin page often needs only a compact summary. Mapping fields also prevents accidentally returning internal information.

```js
function toAssetCard(asset) {
  return {
    publicId: asset.public_id,
    resourceType: asset.resource_type,
    format: asset.format,
    bytes: asset.bytes,
    width: asset.width ?? null,
    height: asset.height ?? null,
    secureUrl: asset.secure_url
  };
}
```

Only return a delivery URL when the requester is allowed to view the asset. Do not include account secrets or unrestricted raw API responses in public endpoints.

## 6. Validate user-supplied filters

Never concatenate untrusted text directly into a search expression. Instead, map known user choices to fixed expressions or validate each part against an allowlist.

```js
const allowedCategories = new Set(["products", "profiles", "articles"]);

function buildFolderExpression(category) {
  if (!allowedCategories.has(category)) {
    throw new Error("Unsupported category");
  }

  return `resource_type:image AND folder=${category}`;
}
```

For a more complex search form, keep the allowed filter names and values explicit. Do not let clients submit arbitrary search syntax or administrative options.

## 7. Search results need pagination

A search response may include a cursor for the next page. Fetch more results only when the user asks to continue. Avoid building an endpoint that recursively fetches an entire large library in one request.

```js
const firstPage = await cloudinary.search
  .expression("resource_type:image AND tags=summer")
  .max_results(20)
  .execute();

console.log(firstPage.resources.length);
console.log(firstPage.next_cursor ?? "No more results");
```

The next page should use the returned cursor through the SDK's supported pagination option. Keep the cursor in server-side state or validate it before accepting it from a client. Chapter 040 explores pagination and rate limits further.

## 8. Handle API limits and failures

Admin requests are not free or unlimited. Use small pages, avoid duplicate searches, and cache results briefly when your screen can tolerate slightly old data. Handle failures with a clear message and a retry path rather than repeatedly retrying in a tight loop.

```js
async function searchImages(expression) {
  try {
    return await cloudinary.search
      .expression(expression)
      .max_results(20)
      .execute();
  } catch (error) {
    console.error("Asset search failed", error.message);
    throw new Error("Could not load the media library right now");
  }
}
```

Log enough information to debug the request, but avoid logging secrets or private asset URLs in public logs.

## Exercises with answers

### Exercise 1: Choose the operation

Your application has the exact public ID for a profile image. Should it use a search or a direct resource lookup?

**Answer:** Use a direct resource lookup because the identifier is already known.

### Exercise 2: Limit the result size

An admin page shows a grid of 20 cards. Why should its first request not download 10,000 assets?

**Answer:** A small page reduces response size and latency, limits unnecessary API use, and allows the interface to paginate as a person browses.

### Exercise 3: Secure the search endpoint

Can a browser call the Admin API directly using the account API secret?

**Answer:** No. The secret would be exposed to every user who can inspect browser code or network traffic. Call the Admin API from a trusted server after checking the user's permissions.

### Exercise 4: Fix unsafe expression building

Why is this risky: `expression = "tags=" + request.query.tag`?

**Answer:** The client controls the value and may alter the search expression. Validate tags against known values or use a safe mapping from user choices to allowed expressions.

## Coding challenge: build a safe product image search

Create a server-side function that returns at most 12 product images with a required `products` category. Return only ID, format, dimensions, and delivery URL.

### Solution

```js
async function findProductImages() {
  const result = await cloudinary.search
    .expression("resource_type:image AND folder=products")
    .sort_by("created_at", "desc")
    .max_results(12)
    .execute();

  return result.resources.map((asset) => ({
    publicId: asset.public_id,
    format: asset.format,
    width: asset.width ?? null,
    height: asset.height ?? null,
    secureUrl: asset.secure_url
  }));
}
```

Expose this function only through a server endpoint protected for authorized staff. Add pagination if the screen needs to browse beyond the first 12 results.

## Chapter recap

- Direct lookup is for a known public ID; listing and search help discover assets.
- Keep Admin API calls and credentials on the server.
- Request small pages and return only the fields required by the interface.
- Validate filters instead of trusting arbitrary client search expressions.
- Plan for pagination, API limits, and clear failure behavior.

## References

- [Cloudinary Admin API search](https://cloudinary.com/documentation/admin_api#search)

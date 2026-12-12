# Chapter 040 - Use Admin API Pagination and Rate Limits

An account may contain thousands or millions of assets. Returning them all in one API response is slow, expensive, and hard to use. Pagination divides results into smaller pages. Rate limits help protect the service and encourage applications to make efficient requests.

## 1. Request only a page

Choose a page size appropriate for the interface. A gallery might show 20 or 50 cards at a time. A background process can use larger batches if supported and needed.

```js
const firstPage = await cloudinary.search
  .expression("resource_type:image AND folder=products")
  .sort_by("created_at", "desc")
  .max_results(25)
  .execute();

console.log(firstPage.resources.length);
console.log(firstPage.next_cursor);
```

The API may return fewer records than requested, especially on the final page. Use the cursor the API returns to ask for more.

## 2. Use a cursor for the next page

A cursor identifies where the next query should continue. The exact SDK method can vary by operation and SDK version. For search, a next request commonly passes the cursor returned by the previous result.

```js
const nextPage = await cloudinary.search
  .expression("resource_type:image AND folder=products")
  .sort_by("created_at", "desc")
  .max_results(25)
  .next_cursor(firstPage.next_cursor)
  .execute();
```

Do not invent a cursor or calculate one from an asset ID. Treat it as an opaque value supplied by the API.

## 3. Design a page response for your application

Return just the information the interface requires, together with a cursor when more results exist.

```js
function toPageResponse(result) {
  return {
    items: result.resources.map((asset) => ({
      publicId: asset.public_id,
      format: asset.format,
      width: asset.width ?? null,
      height: asset.height ?? null,
      secureUrl: asset.secure_url
    })),
    nextCursor: result.next_cursor ?? null
  };
}
```

The frontend can request the next page when the user selects “Load more.” Avoid automatically fetching every page on initial load.

## 4. Keep pagination queries consistent

Every page request should use the same expression and sort order. If a user changes the filter, discard the old cursor and begin a new search. A cursor from one expression should not be reused with a different query.

Example client state:

```js
const searchState = {
  expression: "resource_type:image AND folder=products",
  nextCursor: null,
  items: []
};
```

When `expression` changes, clear both `items` and `nextCursor` before fetching again.

## 5. Understand rate limits

Rate limits constrain how many API operations can be made over a period. Limits can differ by API, account, and current service behavior. Respect response headers or SDK error details when available, and do not assume that a limit is unlimited because a small test succeeded.

Efficient behavior includes:

- Request only the fields and records required.
- Avoid repeated identical searches during one page view.
- Cache non-sensitive catalog results briefly when freshness permits.
- Use backoff when the service asks you to slow down.
- Use a background job for large inventory tasks instead of blocking a browser request.

## 6. Retry carefully

Some failures are temporary, such as a network timeout or rate-limit response. Retry with a delay that grows after each failure, and add a maximum attempt count. Do not retry invalid credentials or malformed queries endlessly.

```js
function delay(milliseconds) {
  return new Promise((resolve) => setTimeout(resolve, milliseconds));
}

async function withBackoff(operation, maxAttempts = 4) {
  for (let attempt = 0; attempt < maxAttempts; attempt += 1) {
    try {
      return await operation();
    } catch (error) {
      const lastAttempt = attempt === maxAttempts - 1;
      if (lastAttempt || !isTemporaryError(error)) throw error;

      const waitMs = 250 * 2 ** attempt;
      await delay(waitMs);
    }
  }
}
```

`isTemporaryError` should inspect the SDK's error shape and response status. Respect a supplied retry delay when available. Add random jitter in a busy distributed system so many workers do not retry at exactly the same moment.

## 7. Make background jobs resumable

For a long inventory task, save progress after each page. If the process stops, it can resume instead of starting from the beginning.

```js
await jobStore.save({
  jobId,
  expression,
  nextCursor: result.next_cursor ?? null,
  processedCount: previousCount + result.resources.length
});
```

Use idempotent processing so replaying one page does not create duplicate records or destructive actions.

## 8. Protect cursors and search inputs

Treat a cursor from the browser as untrusted input. Validate that the user may access the search, bind cursor state to the original query where practical, and never let the client change arbitrary Admin API options. Cursors are not authorization tokens.

## Exercises with answers

### Exercise 1: What should happen when a filter changes?

**Answer:** Start a new query and clear the previous results and cursor. Do not continue paging the old query with the new filter.

### Exercise 2: Is a cursor a secret permission token?

**Answer:** No. It is a pagination value, not proof that a user is authorized to browse assets.

### Exercise 3: Why avoid fetching all results initially?

**Answer:** It increases response size and waiting time, wastes API calls for results the person may never view, and can exceed limits.

### Exercise 4: Which errors should retry?

**Answer:** Retry only failures that are likely temporary, such as a network issue or rate-limit response, with bounded exponential backoff. Do not endlessly retry invalid credentials or invalid query syntax.

## Coding challenge: fetch one safe page

Create a function that accepts a cursor if provided, requests at most 20 product images, and returns only public ID and format plus the next cursor.

### Solution

```js
async function getProductImagePage(cursor) {
  let query = cloudinary.search
    .expression("resource_type:image AND folder=products")
    .sort_by("created_at", "desc")
    .max_results(20);

  if (cursor) {
    query = query.next_cursor(cursor);
  }

  const result = await query.execute();

  return {
    items: result.resources.map((asset) => ({
      publicId: asset.public_id,
      format: asset.format
    })),
    nextCursor: result.next_cursor ?? null
  };
}
```

Call this function from an authenticated server route, validate the caller's permission, and confirm the pagination method against the installed SDK version.

## Chapter recap

- Use small pages and opaque API cursors for large result sets.
- Keep the query and sort order consistent between pages.
- Reset pagination when filters change.
- Respect rate limits, use bounded backoff, and make long jobs resumable.
- A cursor does not grant permission to access an asset library.

## References

- [Cloudinary Admin API](https://cloudinary.com/documentation/admin_api)

# Chapter 017 - Fetch Remote Assets and Migrate by URL

## Two ways to use a remote image

An application can work with a remote media address in two different ways:

- **Fetch for delivery**: Request that Cloudinary fetch an eligible remote asset when a delivery URL is requested. This can be useful for a remote image that does not need to become a managed uploaded asset.
- **Upload from a remote address**: Send a remote file address to the Upload API. Cloudinary retrieves and stores the file as an asset in your environment, after which you can manage and transform it like other uploaded assets.

These choices have different caching, ownership, and migration behavior. Fetch delivery does not necessarily mean the asset is stored as a regular managed upload in your library. Uploading from a remote address creates a managed asset with an identifier.

## Fetch a remote image for delivery

A fetch delivery request contains the remote source and transformation instructions. The source must be accessible to the service and allowed by the environment's fetch configuration. Use fetch delivery only for trusted sources and suitable public media.

Conceptual path:

```text
[cloud name] / image / fetch / [transformation] / [encoded remote source]
```

A remote address may contain reserved characters, so do not concatenate arbitrary user input into a delivery path. Use the SDK or supported URL builder to encode it correctly.

## Upload an asset from a remote source

The server-side SDK can upload from a remote source address:

```js
const result = await cloudinary.uploader.upload(
  "[approved remote asset address]",
  {
    resource_type: "image",
    public_id: "imports/catalog/item-81",
    overwrite: false,
    tags: ["imported", "catalog"],
  },
);

console.log(result.public_id, result.width, result.height);
```

Use a server-controlled destination and validate the source. A browser should not be allowed to submit any address and cause the server to fetch it without rules.

## Why arbitrary remote fetches are risky

A server that fetches arbitrary user-supplied addresses can be abused to access internal services, private network addresses, or unexpectedly large content. It can also be used to import malicious or copyrighted material. Before fetching, apply an allowlist and a safe scheme, check redirects where your architecture permits, set size and time limits, and record the source and result. Use a trusted migration list when moving existing content.

Cloudinary fetch delivery has its own source and account configuration rules. Do not assume it can fetch every address, and do not use it as a proxy for private internal services.

## Prefer an allowlist

```js
const allowedHosts = new Set(["images.example.test", "media.example.test"]);

function validateRemoteImageAddress(input) {
  let parsed;
  try {
    parsed = new URL(input);
  } catch {
    throw new Error("Enter a valid remote address");
  }

  if (parsed.protocol !== "https:") {
    throw new Error("Only secure remote addresses are allowed");
  }

  if (!allowedHosts.has(parsed.hostname.toLowerCase())) {
    throw new Error("This remote host is not approved");
  }

  if (parsed.username || parsed.password) {
    throw new Error("Addresses containing credentials are not allowed");
  }

  return parsed.toString();
}
```

The `.test` host names are placeholders for a practice allowlist. In a real project, substitute domains that your application controls. Also consider whether redirect targets are validated by the fetching component.

## Plan a remote migration

A migration from a legacy media library should be repeatable:

1. Export a list of source addresses and related record IDs.
2. Validate that each source belongs to an expected domain.
3. Create a migration job record with pending status.
4. Upload a small batch and inspect returned asset details.
5. Save each successful public ID next to the original application record.
6. Retry only failed items and make duplicate handling explicit.
7. Compare counts and sample content before switching the application.
8. Keep a rollback plan until the new delivery path is verified.

Do not launch a one-time migration that loses track of partial failures. Keep a result for every source item.

## Exercise 1: Pick fetch or upload

Choose the better approach for each requirement.

1. Display a public partner logo that remains hosted by the partner and does not need management in your account.
2. Migrate thousands of product photos so your team can retag, rename, and transform them.

### Answer

1. Fetch delivery may fit, if the source is allowed and stable.
2. Upload from remote addresses is more suitable because the assets become managed assets in your environment.

## Exercise 2: Find the server risk

A web form accepts any remote address and passes it to a server upload method. Name two protections.

### Answer

Use a strict host allowlist and accept only secure schemes. Also limit size and processing time, validate redirects where possible, require authorization, and record the imported source.

## Exercise 3: Handle a partial migration

A batch of 100 source files uploads 92 successfully and 8 fail. What should the migration record do?

### Answer

Store a result for every source item, including success or a safe error state. Retry the 8 failures after fixing their cause, without creating duplicate assets for the 92 successful items. Verify the final mapping before switching the application.

## Coding challenge: migrate one approved source

Create a helper that validates a remote image address, uploads it with a deterministic ID, and returns a small asset summary.

### Solution

```js
async function importRemoteImage(source, recordId, cloudinary) {
  const safeSource = validateRemoteImageAddress(source);
  if (!/^[a-z0-9-]+$/i.test(recordId)) {
    throw new Error("A valid record ID is required");
  }

  const result = await cloudinary.uploader.upload(safeSource, {
    resource_type: "image",
    public_id: `imports/catalog/${recordId}`,
    overwrite: false,
    tags: ["migration", "catalog"],
  });

  return {
    publicId: result.public_id,
    resourceType: result.resource_type,
    width: result.width,
    height: result.height,
  };
}
```

`validateRemoteImageAddress` must use a host allowlist controlled by your application. A deterministic ID and `overwrite: false` make unexpected collisions visible instead of silently replacing an existing asset.

## Key takeaways

- Fetch delivery and upload-from-remote create different asset workflows.
- Use trusted sources and encode remote addresses with a supported builder.
- Never let a server fetch arbitrary user-supplied locations without safeguards.
- Track every migration item so retries do not lose or duplicate successful work.

## References

- [Cloudinary fetch remote images](https://cloudinary.com/documentation/fetch_remote_images)

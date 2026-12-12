# Chapter 050 - Plan a Media Library Migration

Moving a media library means more than copying files. A reliable migration preserves the relationship between files and application records, tracks failures, validates results, and switches delivery without surprising users.

## 1. Inventory the source library

Before transferring files, collect what you know about the existing media:

- Source path or address.
- File type, size, and dimensions or duration.
- Current application record and owner.
- Existing caption, tags, or metadata.
- Public or private access requirements.
- Whether the file is still used.

An inventory can reveal duplicate files, unsupported formats, missing records, and unusually large assets before they cause problems during the migration.

## 2. Define a mapping plan

Decide how each old file becomes a Cloudinary asset. A mapping table makes the migration reversible and helps the application switch identifiers safely.

| Source field | Cloudinary or application field |
| --- | --- |
| old file key | `sourceKey` in migration map |
| source path | upload input or secure remote URL |
| old database ID | internal media record ID |
| chosen identifier | Cloudinary `public_id` |
| file category | `resource_type` |
| access policy | delivery type and app authorization |

Use a stable ID scheme. Do not derive public IDs from untrusted path fragments without validation. Avoid placing secrets or personal information in IDs.

## 3. Preserve a source-to-target map

Keep a migration record for every file:

```js
{
  sourceKey: "legacy/products/mug-101.jpg",
  publicId: "products/mug-101",
  resourceType: "image",
  status: "complete",
  migratedAt: "2026-12-09T12:00:00.000Z"
}
```

Store this map in a durable database or export file, not only in memory. If a job stops halfway, the map lets it resume without re-uploading completed items.

## 4. Choose an upload path

For files available on a server, upload from a local path or stream. For files available at stable public addresses, the server can ask Cloudinary to fetch the address. For private source storage, use a secure server-to-server flow that grants only the required access.

Do not make a private source publicly readable just to simplify migration. Do not send a source storage credential to a browser.

## 5. Run a small pilot first

Choose a sample that includes common formats, large files, nested paths, and special access rules. Migrate the pilot and verify:

1. Every file is present.
2. Public IDs follow the mapping policy.
3. Formats, dimensions, and durations are correct.
4. Required metadata has been copied.
5. Delivery URLs work for the intended audience.
6. Private items remain protected.

Fix the migration script and conventions before moving the full library.

## 6. Build a resumable batch job

Process files in small batches. Record success or failure for each item. Add a retry policy for temporary errors and avoid retrying permanent failures forever.

```js
async function migrateOne(item) {
  const saved = await migrationStore.find(item.sourceKey);
  if (saved?.status === "complete") return saved;

  await migrationStore.upsert({
    sourceKey: item.sourceKey,
    status: "in-progress"
  });

  try {
    const result = await cloudinary.uploader.upload(item.sourceUrl, {
      resource_type: item.resourceType,
      public_id: item.publicId,
      overwrite: false
    });

    return await migrationStore.upsert({
      sourceKey: item.sourceKey,
      publicId: result.public_id,
      resourceType: result.resource_type,
      status: "complete"
    });
  } catch (error) {
    await migrationStore.upsert({
      sourceKey: item.sourceKey,
      status: "failed",
      errorCode: error.http_code ?? "unknown"
    });
    throw error;
  }
}
```

In a real job, catch errors around each item so one failed upload does not stop the entire batch. Keep logs useful but avoid storing private source URLs or credentials in plaintext logs.

## 7. Verify files after transfer

Do not consider a request successful until the returned asset details match expectations. Compare file type, bytes, dimensions or duration, and metadata. For high-value content, use checksums if available from the source and target workflows.

Sample validation:

```js
function validateImageUpload(result, expected) {
  if (result.resource_type !== "image") return false;
  if (result.public_id !== expected.publicId) return false;
  if (!result.secure_url) return false;
  return true;
}
```

This is a basic identity check, not a complete content comparison. Use stronger checks for critical documents or regulated data.

## 8. Switch traffic in stages

Avoid changing every application URL before the new library is verified. A controlled release can:

1. Update a small internal test group.
2. Compare old and new delivery behavior.
3. Switch one content category or percentage of traffic.
4. Monitor errors and user reports.
5. Keep the old files available until rollback is no longer needed.

After the migration is stable, update the application's media records to use the new IDs or delivery builder.

## 9. Clean up only after acceptance

Do not delete the source library as soon as the upload job finishes. Wait until validation, application checks, and stakeholder acceptance are complete. Follow retention policies and make a clear decision about the source originals.

## Exercises with answers

### Exercise 1: Why keep a source-to-target map?

**Answer:** It connects old records to new IDs, supports verification, and lets the job resume without duplicating completed uploads.

### Exercise 2: What belongs in a pilot?

**Answer:** Representative formats, large files, nested names, metadata, and different access rules, so the migration process is tested against real variations.

### Exercise 3: Should the source be deleted after the first upload pass?

**Answer:** No. Verify the new assets and application behavior first, then follow a planned retention and cleanup policy.

### Exercise 4: What should a retry policy do?

**Answer:** Retry temporary failures with a limit and delay, record permanent failures for review, and resume completed work without duplicating it.

## Coding challenge: summarize migration outcomes

Given a list of migration records, return counts for complete, failed, and pending files.

### Solution

```js
function summarizeMigration(records) {
  return records.reduce((summary, record) => {
    if (record.status === "complete") summary.complete += 1;
    else if (record.status === "failed") summary.failed += 1;
    else summary.pending += 1;
    return summary;
  }, { complete: 0, failed: 0, pending: 0 });
}

const summary = summarizeMigration([
  { status: "complete" },
  { status: "failed" },
  { status: "in-progress" }
]);

console.log(summary);
// { complete: 1, failed: 1, pending: 1 }
```

Use the summary in an admin report and retain the underlying item records so failed uploads can be investigated individually.

## Chapter recap

- Inventory and map the source library before copying files.
- Pilot the migration and preserve a durable source-to-target map.
- Make batch jobs resumable, observable, and safe to retry.
- Validate asset details and access rules after upload.
- Switch traffic gradually and retain source files until acceptance.

## References

- [Cloudinary migration guide](https://cloudinary.com/documentation/migrate_to_cloudinary)

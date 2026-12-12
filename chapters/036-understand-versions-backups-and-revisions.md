# Chapter 036 - Understand Versions, Backups, and Revisions

Media files change. A designer may replace an image, a video may be reprocessed, or someone may delete the wrong asset. Versions, backups, and revisions help teams reason about change and recovery, but they are not interchangeable and their availability depends on account configuration.

## 1. Understand the different terms

- **Delivery version:** A value that can appear in an asset's delivery URL and help distinguish a stored version for caching.
- **Asset replacement:** Uploading or overwriting content at an identifier, depending on upload options and account behavior.
- **Backup:** A retained copy that may allow an asset to be restored after replacement or deletion, when backup is enabled and available.
- **Revision or history entry:** A record of changes or a prior state exposed by a console or API workflow, depending on account capabilities.

A version number in a URL is not automatically a complete backup. A URL version cannot restore a file unless the underlying original or retained copy is still available.

## 2. Why URLs contain versions

An uploaded asset response can include a version value. When a file changes, a new version can produce a different delivery URL. This helps browsers and CDNs distinguish current content from a previously cached response.

Simplified example:

```text
.../image/upload/v1700000000/products/mug.jpg
```

The number is part of delivery addressing. Do not treat it as a revision database or assume that changing the number retrieves an old file. Generate the URL using the current asset details and supported SDK or URL builder.

## 3. Avoid accidental overwrites

When uploading with an existing public ID, understand whether the operation will overwrite, reject, or create a different asset. Configure overwrite behavior deliberately and test it before production use.

Safer strategies include:

1. Use unique IDs for immutable uploads.
2. Require an explicit replacement action for existing IDs.
3. Save application metadata about who replaced an asset and when.
4. Enable and verify backup or revision options needed by the project.
5. Test restoration in a non-production environment.

Example of a generated unique ID:

```js
const publicId = `uploads/${crypto.randomUUID()}`;
```

This reduces accidental collisions but does not replace an explicit lifecycle policy.

## 4. Check backup settings and retention

Before relying on backups, confirm that backup behavior is enabled for the relevant asset types and understand the retention policy for your account. Settings may vary by account, product configuration, or plan. Check the current console and account configuration rather than assuming every upload has a restorable copy forever.

Write down:

- Which assets are backed up.
- How long copies are retained.
- Who can restore them.
- Whether a restore uses the original public ID or creates a new one.
- How restored content is synchronized with your application database.

## 5. Plan a restoration workflow

A safe restore usually starts with identifying the correct asset and the desired prior state. Then restore through the supported console or administrative API workflow, verify the returned asset, and update your application only after the recovery is confirmed.

Example recovery checklist:

```text
1. Confirm the asset ID and resource type.
2. Identify the correct backup or revision by date and owner.
3. Restore in a test environment when possible.
4. Verify file format, dimensions, and delivery behavior.
5. Update the application record if the identifier changed.
6. Record the recovery event.
```

The exact restore steps depend on account features. Do not invent a URL by editing a version number and assume this restores a prior file.

## 6. Maintain your own important history

For critical business assets, keep an application-level audit record. It can record a stable internal asset ID, public ID, upload time, owner, replacement action, and status. Store file hashes or copies only when your retention and privacy policies allow it.

```js
const event = {
  mediaId: "media-9001",
  action: "replace",
  actorId: "staff-42",
  previousPublicId: "products/mug-blue",
  occurredAt: new Date().toISOString()
};
```

An audit entry is not a file backup. If you need to recover bytes, verify that a real copy is retained in a supported backup system.

## 7. Test disaster recovery

A backup policy is only useful if the team can restore from it. Schedule a small recovery drill:

1. Pick a non-critical test asset.
2. Record its current identifier and details.
3. Use the supported process to restore a previous state.
4. Verify the restored file and its delivery permissions.
5. Record how long the process took and what was confusing.

Do not test destructive recovery procedures on a production asset without a safe plan.

## Exercises with answers

### Exercise 1: Does a URL version equal a backup?

**Answer:** No. A delivery version helps identify a delivery resource for caching. A restorable prior file requires a retained copy or supported revision feature.

### Exercise 2: What should you verify before relying on backup?

**Answer:** Confirm that backups are enabled for the needed assets, learn the retention policy, determine who can restore, and test the restore process.

### Exercise 3: What should happen after a restore changes the public ID?

**Answer:** Verify the restored asset, update the relevant application record to the actual returned ID, and record the recovery event.

### Exercise 4: Are unique IDs sufficient for recovery?

**Answer:** No. Unique IDs prevent accidental collisions, but they do not create backups or restore overwritten content.

## Coding challenge: record a replacement event

Write a small function that records which user replaced an asset and the previous and new identifiers. Reject missing values before writing the event.

### Solution

```js
async function recordReplacement({ actorId, mediaId, oldPublicId, newPublicId }) {
  if (![actorId, mediaId, oldPublicId, newPublicId].every(Boolean)) {
    throw new Error("All replacement details are required");
  }

  return auditLog.write({
    action: "asset.replace",
    actorId,
    mediaId,
    oldPublicId,
    newPublicId,
    occurredAt: new Date().toISOString()
  });
}
```

This function creates an audit record, not a backup. The media system must separately retain a restorable copy if recovery is required.

## Chapter recap

- A delivery URL version is not the same as a restorable backup.
- Overwrite behavior should be understood and configured intentionally.
- Backup features and retention depend on account configuration.
- Verify restore procedures and keep application records synchronized.
- Audit logs describe operations; they do not preserve the original file bytes.

## References

- [Cloudinary backup and versioning](https://cloudinary.com/documentation/backup_and_versioning)

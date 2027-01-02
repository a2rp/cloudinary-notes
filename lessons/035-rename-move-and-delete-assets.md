# Chapter 035 - Rename, Move, and Delete Assets

Asset changes can affect both the media library and the application that uses the asset. A rename may change how the asset is addressed. A move may reorganize it. A deletion can break pages, messages, or records that still refer to it. Make these changes through an authorized server workflow and update related application data deliberately.

## 1. Know the difference between changing a label and changing an ID

A folder is useful for organizing a media library. A public ID is the identifier used by your application and delivery logic. Some operations can change the public ID while others change only how an asset is grouped. Decide which one you intend to change before calling an API.

Before changing an asset, record:

- Current public ID and resource type.
- New public ID or target organization.
- Whether the application database stores the old identifier.
- Whether existing links, caches, or saved messages need to keep working.
- Whether the signed-in staff member is allowed to perform the operation.

## 2. Rename an asset

The Node.js SDK provides an upload API rename operation. Run it on a server with credentials configured. Check your installed SDK version for the exact options available.

```js
const result = await cloudinary.uploader.rename(
  "products/mug-blue-temp",
  "products/mug-blue",
  { resource_type: "image" }
);

console.log(result.public_id);
```

The result should be checked before you update your own database. Handle a conflict if the destination ID already exists, and do not assume a rename succeeded just because the request was sent.

## 3. Keep your database synchronized

If your application stores the public ID, a successful rename means the stored value must also be updated. A simple service function can perform the operations in order:

```js
async function renameProductImage(mediaRecord, newPublicId) {
  const result = await cloudinary.uploader.rename(
    mediaRecord.publicId,
    newPublicId,
    { resource_type: mediaRecord.resourceType }
  );

  await database.media.update(mediaRecord.id, {
    publicId: result.public_id
  });

  return result;
}
```

This example shows the sequence, but a database and a media service do not share one transaction. If the rename succeeds and the database update fails, keep an operation log or provide a repair process. For high-value systems, use a pending state and a retryable job.

## 4. Move and organize carefully

People often use “move” to mean either changing a folder or changing the public ID path. These may have different effects. The Admin API supports folder-related operations for library organization, while a public-ID rename changes the identifier. Test the exact operation in a non-production environment before moving a large collection.

Do not update a public ID in your database merely because an asset appears under a different folder in the console. Verify the actual identifier returned by the operation.

## 5. Delete only after checking references

Deletion is often irreversible from the application's point of view. Before deleting, check whether the asset is used by a product, article, profile, or message. Consider a soft-delete state in your own database first.

```js
const result = await cloudinary.uploader.destroy("products/mug-blue", {
  resource_type: "image",
  invalidate: true
});

console.log(result.result);
```

`invalidate` requests cache invalidation for supported delivery paths. Invalidation may take time and does not erase copies already downloaded by other people. Verify behavior and options in your account and SDK version.

## 6. Build a guarded delete flow

A safe server endpoint should validate input, check authorization, and confirm the asset belongs to the relevant user or business record. It should not accept an arbitrary public ID from any unauthenticated client.

```js
async function deleteOwnedImage(user, mediaRecord) {
  if (mediaRecord.ownerId !== user.id) {
    throw new Error("Not authorized to delete this asset");
  }

  const result = await cloudinary.uploader.destroy(mediaRecord.publicId, {
    resource_type: mediaRecord.resourceType,
    invalidate: true
  });

  if (result.result === "ok" || result.result === "not found") {
    await database.media.update(mediaRecord.id, { status: "deleted" });
  }

  return result.result;
}
```

The exact response values can depend on the API operation. Confirm them for your SDK and handle unexpected responses without marking the local record deleted.

## 7. Use soft deletion when appropriate

Soft deletion marks a record as unavailable in your application without immediately removing the underlying asset. It can help with recovery, accidental actions, and audit trails.

```js
await database.media.update(mediaId, {
  status: "pending-deletion",
  deletionRequestedAt: new Date().toISOString()
});
```

A background job or administrator can later delete the asset after a retention period and after checking references. A soft-delete policy must have an owner and a clear cleanup schedule to avoid indefinite storage growth.

## 8. Keep an audit trail

For management operations, record who initiated the change, what asset was affected, the operation, and whether it succeeded. Do not log API secrets or unnecessarily expose private delivery URLs.

```js
await auditLog.write({
  actorId: user.id,
  action: "asset.rename",
  mediaId: mediaRecord.id,
  oldPublicId: mediaRecord.publicId,
  newPublicId,
  status: "completed"
});
```

## Exercises with answers

### Exercise 1: What should change after a rename?

An asset is renamed from `articles/draft-cover` to `articles/final-cover`. The application database stores the old public ID. What must happen?

**Answer:** After confirming the rename succeeded, update the database record to the returned new public ID. Have a repair path for the case where the remote operation succeeds but the database update fails.

### Exercise 2: Is moving a folder the same as renaming an asset?

**Answer:** Not necessarily. A folder organization change and a public-ID change may be different operations. Check the operation result and verify the identifier used for delivery.

### Exercise 3: Should a delete endpoint accept any ID?

**Answer:** No. Authenticate the user, verify authorization and ownership, and ensure the asset is actually associated with the record the user may manage.

### Exercise 4: What does cache invalidation guarantee?

**Answer:** It requests that supported cached delivery copies be refreshed or removed. It does not guarantee that every downloaded or independently copied version disappears immediately.

## Coding challenge: safe rename with consistency check

Write a function that renames an image, verifies the API returned the expected new ID, then updates the application record. If verification fails, do not update the database.

### Solution

```js
async function renameMediaRecord(record, newPublicId) {
  if (!newPublicId || newPublicId === record.publicId) {
    throw new Error("Choose a different public ID");
  }

  const result = await cloudinary.uploader.rename(
    record.publicId,
    newPublicId,
    { resource_type: record.resourceType }
  );

  if (result.public_id !== newPublicId) {
    throw new Error("The asset was not renamed to the expected ID");
  }

  await database.media.update(record.id, {
    publicId: result.public_id,
    status: "active"
  });

  return result;
}
```

Before exposing this function, check that the caller can edit the record. In a production system, record the operation and provide a way to reconcile partial failures.

## Chapter recap

- A folder organization change and a public-ID change are not necessarily the same operation.
- Update application records only after verifying the remote operation succeeded.
- Check references and authorization before deleting assets.
- Use soft deletion and audit logging when recovery or traceability matters.
- Cache invalidation has limits and cannot remove copies already downloaded elsewhere.

## References

- [Cloudinary Admin API](https://cloudinary.com/documentation/admin_api)

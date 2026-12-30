# Chapter 032 - Manage Assets and Understand Public IDs

An asset is a file stored in your Cloudinary account. It may be an image, video, audio file, or another supported file. Managing assets means knowing how to identify them, inspect their details, organize them, and connect them safely to records in your own application.

This chapter focuses on everyday asset management. Later chapters cover searching, tags, moving, deletion, access controls, and backups in more detail.

## 1. What information belongs to an asset?

An uploaded asset has several useful attributes:

| Attribute | Meaning | Example |
| --- | --- | --- |
| `public_id` | Stable identifier used to address the asset | `products/blue-mug` |
| `resource_type` | Broad file family | `image`, `video`, or `raw` |
| `format` | Stored file format | `jpg`, `png`, `mp4`, or `pdf` |
| `secure_url` | HTTPS delivery address returned by an upload | A generated delivery address |
| `bytes` | Stored file size in bytes | `248310` |
| `width`, `height` | Pixel dimensions for visual media | `1200` by `800` |
| `created_at` | Time the asset was created | An ISO timestamp |
| `version` | Version value used in a delivery address | `1700000000` |
| `folder` | Folder grouping shown in the console | `products` |

The exact fields depend on the asset type and the options used during upload. A PDF will not have the same useful image dimensions as a photograph.

### Example: read an upload result

An upload response might look like this simplified object:

```js
{
  public_id: "products/blue-mug",
  resource_type: "image",
  format: "jpg",
  bytes: 248310,
  width: 1200,
  height: 800,
  secure_url: "https://res.cloudinary.com/demo/image/upload/v1700000000/products/blue-mug.jpg"
}
```

The `secure_url` is useful for immediate delivery, while `public_id` and `resource_type` are usually better values to save in an application database. A delivery URL can change when delivery choices change; an identifier is more useful for generating a new URL later.

## 2. Public ID is an identifier, not a permission

The name `public_id` can be confusing. It identifies an asset in the media library and is part of how an asset is addressed. It does not itself mean that every asset must be publicly accessible. Access also depends on the asset's delivery type, account configuration, and delivery rules. Private and authenticated delivery are discussed later.

Treat identifiers as data, not as passwords. Never rely on an unpredictable-looking public ID as the only protection for private content.

## 3. Choose useful, stable public IDs

Good IDs are readable, consistent, and meaningful to the application. They should avoid embedding information that may change often.

Examples:

```text
products/mug-blue
profiles/user-4821/avatar
articles/summer-garden/cover
events/2026/community-meetup/banner
```

Less useful examples:

```text
IMG_8392
final-final-new
Alice-Smith-private-email-address
```

Avoid putting sensitive personal data, email addresses, phone numbers, or secrets into an identifier. Also avoid using a user's display name as the only key because that name may change or may not be unique.

## 4. Distinguish folders from identifiers

Folders help organize assets for people browsing the media library. A slash in a public ID can also make an ID look like it belongs in a folder path. These concepts can be related, but they are not always identical in how an account's media library is organized. Keep the distinction clear in your app:

- Use folders to make the library easier for a team to browse.
- Use a stable public ID to refer to an asset in application data.
- Use tags or structured metadata when you need flexible search categories.

For example, an asset could be grouped under a `campaigns` folder while its public ID is `spring-launch/header`. Choose the exact organization model for your account and team, and avoid assuming folder operations always rewrite an ID.

## 5. Save asset references in your application

For a catalog item, keep the asset reference beside the item record. Save the resource type as well, particularly if the same feature may use images, videos, or raw files.

```js
const product = {
  id: "mug-101",
  name: "Blue mug",
  cloudinaryAsset: {
    publicId: "products/mug-blue",
    resourceType: "image",
    format: "jpg"
  }
};
```

When the page needs a display URL, generate it from the saved identifier and the desired transformation. Avoid using a URL as the only database identity.

## 6. Inspect an asset with a server-side SDK

Administrative operations belong on a trusted server. The following Node.js example asks for one asset's details. Install and configure the SDK in your server project first. Keep the API secret in a server-only environment variable.

```js
import { v2 as cloudinary } from "cloudinary";

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET
});

const asset = await cloudinary.api.resource("products/mug-blue", {
  resource_type: "image"
});

console.log({
  publicId: asset.public_id,
  format: asset.format,
  width: asset.width,
  height: asset.height,
  bytes: asset.bytes
});
```

Do not put the API secret in browser code. The browser should call your own application endpoint, and the server should validate the user's permission before looking up or changing assets.

## 7. Handle errors and absent assets

An asset may not exist, the identifier may be mistyped, or the API request may fail. Convert those outcomes into safe application behavior instead of assuming every lookup succeeds.

```js
async function findImage(publicId) {
  try {
    return await cloudinary.api.resource(publicId, {
      resource_type: "image"
    });
  } catch (error) {
    if (error.http_code === 404) {
      return null;
    }

    throw error;
  }
}
```

The precise error object can vary by SDK version. Check the installed SDK's behavior and handle network errors and permission errors separately from a genuine not-found result.

## 8. Keep an application record in sync

An asset can be renamed or deleted in the media library while your application still stores its old identifier. Plan how your application learns about these changes. For a small project, an admin workflow can update the database in the same operation. For a larger project, store an internal asset record and use controlled server routes for changes.

Example internal record:

```js
const mediaRecord = {
  id: "media-9001",
  ownerId: "user-4821",
  publicId: "profiles/user-4821/avatar",
  resourceType: "image",
  status: "active"
};
```

The internal `id` belongs to your application. The `publicId` connects that record to the media asset. This separation makes it easier to change delivery settings without changing every business record.

## 9. Practical management checklist

Before an asset becomes part of an application feature, check that:

1. The file has the expected resource type and format.
2. Its public ID follows your naming rules and contains no secrets.
3. The application saves the identifier it will need later.
4. Upload and admin credentials remain on the server.
5. The user is authorized before your server returns or changes asset details.
6. Missing, deleted, or inaccessible assets have a sensible fallback.

## Exercises with answers

### Exercise 1: Pick the best identifier

Choose the better ID for a profile avatar: `Maya-Gupta-2026-final` or `profiles/user-4821/avatar`.

**Answer:** `profiles/user-4821/avatar` is usually better. It is based on a stable internal user ID rather than a display name or a year that may change. Ensure that internal IDs are not sensitive secrets.

### Exercise 2: What should the database save?

An upload returns `public_id`, `resource_type`, and `secure_url`. Which values should a product record store so it can generate a new delivery URL later?

**Answer:** Store at least `public_id` and `resource_type`. Store the URL only if the application has a specific reason to preserve the exact URL that was returned. A URL alone is less flexible for generating different transformations.

### Exercise 3: Is a public ID a password?

An engineer says, "The URL is hard to guess, so we do not need access control." Is that a safe rule?

**Answer:** No. An identifier is not a permission check. Use the appropriate authenticated or private delivery design and enforce application authorization.

### Exercise 4: Fix this identifier

Rewrite `customers/jane@example.com/passport-scan` as a safer ID.

**Answer:** Use a non-sensitive internal key such as `customer-documents/customer-804/passport-scan`. Also restrict delivery access because removing personal information from an ID does not make the document public-safe.

## Coding challenge: list an asset's safe summary

Write a server-side function that looks up one image by public ID and returns only the fields needed by an admin screen. If the asset is missing, return `null`.

### Solution

```js
async function getAdminAssetSummary(publicId) {
  if (typeof publicId !== "string" || publicId.trim() === "") {
    throw new Error("A public ID is required");
  }

  try {
    const asset = await cloudinary.api.resource(publicId, {
      resource_type: "image"
    });

    return {
      publicId: asset.public_id,
      format: asset.format,
      width: asset.width,
      height: asset.height,
      bytes: asset.bytes
    };
  } catch (error) {
    if (error.http_code === 404) {
      return null;
    }

    throw error;
  }
}
```

Call this function only from a trusted server route after checking that the signed-in user has permission to view the asset summary.

## Chapter recap

- Asset details include identifiers, file information, dimensions, timestamps, and delivery data.
- A `public_id` identifies an asset; it does not grant or deny access by itself.
- Save stable asset identifiers in application data and generate delivery URLs as needed.
- Keep secrets and administrative operations on a trusted server.
- Design for renamed, deleted, missing, and inaccessible assets.

## References

- [Cloudinary asset management](https://cloudinary.com/documentation/asset_management)

# Chapter 011 - Configure Upload Presets

## What an upload preset is

An upload preset is a named collection of upload defaults. Instead of repeating the same options in every upload call, a project can define settings once and refer to the preset by name. A preset can help standardize naming, allowed formats, tags, access behavior, and transformations.

Think of it as a reusable policy profile:

```text
profile-photo preset
  resource family: image
  permitted formats: selected image formats
  maximum size: application limit
  default tags: profile-photo
  access policy: chosen for the product
```

The exact settings available depend on the environment and account. A preset is not a substitute for application authorization. A visitor must not be able to upload assets just because a preset exists.

## Signed and unsigned presets

A signed upload is authorized with a server-generated signature. The API secret remains on the server. A browser can request a signature for a specific operation and then upload using the allowed parameters.

An unsigned upload uses a preset that can be named by client code without a server signature. Because the browser is public, an unsigned preset must be restricted. Only enable the settings needed for that upload flow, such as allowed formats and size limits. Do not make a broad preset available for arbitrary public uploads.

Use an unsigned preset only when the account configuration and product risk make it appropriate. For user-generated content, signed uploads are often a better choice when each upload must be tied to a signed-in user or checked against application rules.

## Create a preset in the console

A typical setup process is:

1. Open the settings area for the correct environment.
2. Find upload presets.
3. Create a preset with a clear purpose-based name.
4. Choose whether the preset requires a signature.
5. Set allowed formats, size limits, naming rules, and access behavior.
6. Add only necessary tags, metadata, and transformations.
7. Save the preset and test it with a harmless sample file.
8. Confirm that disallowed files and oversized files are rejected.

Name presets by their job, such as `profile-photo` or `support-attachment`, rather than `preset1` or `test-final`. Keep development and production presets separate where their rules differ.

## Use a preset from Node.js

A server-side upload can refer to a preset while also passing operation-specific values:

```js
const result = await cloudinary.uploader.upload(filePath, {
  upload_preset: "profile-photo",
  resource_type: "image",
  public_id: `profiles/${trustedUserId}/avatar`,
  overwrite: true,
});
```

Do not pass arbitrary request body fields directly into the upload call. The application should choose approved options and validate any variable values.

## Use a restricted unsigned preset in a browser

A browser upload may refer to an unsigned preset. The preset name is not a secret, so safety must come from narrow preset rules and application controls. Example client intent:

```js
const formData = new FormData();
formData.append("file", selectedFile);
formData.append("upload_preset", "public-feedback-images");

// Send formData using the supported upload request for your environment.
```

This snippet only shows the fields conceptually. A production flow needs an upload endpoint, error handling, progress, and verification of the result. Never add the API secret to the form data.

## What to put in a preset

Useful preset settings can include:

- Allowed file formats and file-size boundaries.
- A naming rule or folder destination.
- Default tags for later search.
- Access restrictions for private assets.
- Incoming transformations to standardize stored files.
- Eager transformations for common delivery variants.
- A notification target for asynchronous work.

Use the smallest policy that satisfies the feature. For example, a profile-photo preset should not accept arbitrary raw files if the product only needs images.

## Exercise 1: Choose preset settings

A public event page accepts visitor photos. List four restrictions or defaults to consider.

### Example answer

- Allow only image formats the page can display.
- Set a maximum file size and reasonable dimension limit.
- Add a default tag such as `event-submission`.
- Apply a moderation or review status before public display.

Other valid answers include a controlled folder, a naming policy, metadata fields, or a restricted access type. Server-side authorization and abuse protection may still be required.

## Exercise 2: Find the unsafe preset

Preset A accepts JPEG and PNG, limits size, and writes to a dedicated folder. Preset B accepts every supported resource type with no limits. Which is safer for a public avatar form?

### Answer

Preset A is safer because it has narrow rules aligned with the feature. Preset B accepts more than the avatar workflow needs and creates unnecessary storage and abuse risk.

## Exercise 3: Choose signed or unsigned

A banking application accepts identity documents linked to a signed-in account. Should it use a broad unsigned preset or a signed server-authorized flow?

### Answer

Use a server-authorized signed flow with strict access controls. The server should verify the user and decide which upload parameters are permitted. A broad unsigned preset would not provide enough application-specific control for sensitive documents.

## Coding challenge: build allowed upload parameters

Create a server helper that maps an approved upload purpose to a preset and fixed options. Reject unknown purposes.

### Solution

```js
const uploadPolicies = {
  avatar: {
    preset: "profile-photo",
    resourceType: "image",
    tag: "profile-avatar",
  },
  attachment: {
    preset: "support-attachment",
    resourceType: "raw",
    tag: "support-ticket",
  },
};

function getUploadOptions(purpose, trustedRecordId) {
  const policy = uploadPolicies[purpose];
  if (!policy) {
    throw new Error("Upload purpose is not allowed");
  }

  if (typeof trustedRecordId !== "string" || !/^[a-z0-9-]+$/i.test(trustedRecordId)) {
    throw new Error("A valid server-verified record ID is required");
  }

  return {
    upload_preset: policy.preset,
    resource_type: policy.resourceType,
    public_id: `${purpose}/${trustedRecordId}`,
    tags: [policy.tag],
    overwrite: false,
  };
}
```

The helper chooses from a fixed allowlist. It does not let the browser choose a preset, resource type, or arbitrary public ID.

## Key takeaways

- Presets centralize reusable upload defaults and restrictions.
- Unsigned presets are visible to client code, so constrain them carefully.
- Signed flows let a server authorize a specific upload without revealing the secret.
- Configure rules for the actual feature, test both accepted and rejected files, and keep environments separate.

## References

- [Cloudinary upload presets](https://cloudinary.com/documentation/upload_presets)

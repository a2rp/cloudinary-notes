# Chapter 004 - Understand Resource Types and Delivery Types

## Two different questions

Cloudinary uses two concepts that are easy to mix up:

- **Resource type** asks what broad kind of asset is being handled.
- **Delivery type** asks how the asset is stored or made available for delivery.

A photo uploaded with public access can be described by the pair `image` and `upload`. A private PDF might use `raw` as its resource type and a restricted delivery type. The exact choices depend on the API operation and the account configuration.

## Resource types

The common resource types are:

- **image**: Images such as JPEG, PNG, GIF, and WebP.
- **video**: Video assets and audio assets handled through video features.
- **raw**: Other files, such as many documents and archives, that do not use image or video transformations.
- **auto**: An upload choice that asks the upload endpoint or SDK to detect an appropriate resource type.

Do not assume an extension alone determines the resource type safely. The application should set or validate the expected type according to its feature.

Audio files are commonly handled using the video resource type because video operations also support audio-specific delivery and transformation features. A PDF is generally a raw asset unless the application is deliberately processing its pages as images.

## Delivery types

A delivery type describes the delivery behavior. Common choices include:

- **upload**: The standard delivery type for assets intended for ordinary delivery under the account's upload configuration.
- **private**: A restricted delivery pattern that requires the appropriate access mechanism for original delivery.
- **authenticated**: A restricted pattern that requires authenticated delivery behavior.
- **fetch**: A delivery pattern that retrieves eligible media from a remote location and serves it through the media service.

These terms describe different policies. Choosing a restricted delivery type is not a replacement for user authorization in your application. Your server still needs to check whether the current user is allowed to access the asset and then issue or construct the correct delivery request.

## Why both values appear in API calls

A URL or API call may need both a resource type and a delivery type so the service knows which asset family and delivery policy to use.

Conceptual path:

```text
[cloud environment] / [resource type] / [delivery type] / [transformations] / [asset ID]
```

Examples:

```text
image / upload       -> public product photo
video / upload       -> public promotional clip
raw / authenticated  -> restricted report document
```

These are conceptual segments, not complete addresses. Some SDK methods choose defaults, but it is important to understand what the defaults mean.

## Example: classify media by application feature

```js
function getExpectedResourceType(feature) {
  const typesByFeature = {
    productPhoto: "image",
    marketingClip: "video",
    customerReport: "raw",
    voiceNote: "video",
  };

  const resourceType = typesByFeature[feature];
  if (!resourceType) {
    throw new Error(`Unsupported media feature: ${feature}`);
  }

  return resourceType;
}

console.log(getExpectedResourceType("productPhoto")); // image
console.log(getExpectedResourceType("voiceNote"));    // video
```

This mapping expresses application intent. The server can compare the expected type with the upload result before it saves the asset reference.

## Example: choose a delivery policy

```js
function chooseDeliveryType({ isSensitive, mustBePublic }) {
  if (isSensitive) {
    return "authenticated";
  }

  if (mustBePublic) {
    return "upload";
  }

  return "private";
}

console.log(chooseDeliveryType({ isSensitive: true, mustBePublic: false }));
// authenticated
```

This is only a simple policy illustration. A real application should define access rules clearly and configure the service consistently with those rules.

## Exercise 1: Identify the concept

Is each value a resource type or a delivery type?

1. `video`
2. `authenticated`
3. `raw`
4. `fetch`
5. `image`

### Answer

1. Resource type.
2. Delivery type.
3. Resource type.
4. Delivery type.
5. Resource type.

## Exercise 2: Pick the resource type

Choose a likely resource type for each file in the described workflow.

1. A JPEG portrait.
2. A podcast recording that will be trimmed and delivered as audio.
3. A spreadsheet that is stored for download.
4. An upload endpoint that intentionally accepts different supported media kinds.

### Answer

1. `image`.
2. `video`, because audio features are handled through the video resource family.
3. `raw`.
4. `auto`, followed by application validation of the detected result.

## Exercise 3: Correct the mistaken assumption

A developer says, "The file is a PDF, so it must be private." What is wrong with this statement?

### Answer

The file's format and its delivery policy are separate decisions. A PDF is generally a raw resource type, but it can be public or restricted depending on the product's access requirements. The application should choose a delivery type based on sensitivity and enforce authorization.

## Coding challenge: validate an upload result

Create a function that checks whether an upload result matches the resource type expected for a feature. Return a simple record for the database.

### Solution

```js
const featureTypes = {
  productPhoto: "image",
  trainingVideo: "video",
  privateExport: "raw",
};

function makeMediaRecord(feature, uploadResult) {
  const expectedType = featureTypes[feature];

  if (!expectedType) {
    throw new Error("Unknown media feature");
  }

  if (uploadResult?.resource_type !== expectedType) {
    throw new Error(`Expected a ${expectedType} asset`);
  }

  if (typeof uploadResult.public_id !== "string" || !uploadResult.public_id) {
    throw new Error("The upload result must include a public ID");
  }

  return {
    feature,
    publicId: uploadResult.public_id,
    resourceType: expectedType,
  };
}

const media = makeMediaRecord("productPhoto", {
  public_id: "products/mug/front",
  resource_type: "image",
});

console.log(media);
```

If an image endpoint unexpectedly returns a raw asset, the function rejects it instead of silently saving an inconsistent record.

## Key takeaways

- Resource type and delivery type answer different questions.
- Images, video and audio, and raw files may use different processing paths.
- Public or restricted delivery should be chosen from access needs, not file extension.
- Validate the returned resource type before saving the asset reference.

## References

- [Cloudinary asset types](https://cloudinary.com/documentation/upload_parameters#resource_type)

# Chapter 030 - Prepare Incoming and Eager Transformations

## Two moments to transform an asset

An upload workflow can transform media before it is stored or prepare derived versions after upload. These choices solve different problems.

- **Incoming transformation** changes the asset as part of upload, before the resulting asset is stored. Use it when the stored version itself must be normalized, such as limiting uploaded image dimensions.
- **Eager transformation** creates one or more derived versions in addition to the stored original. Use it when common variants should already be ready before the first visitor requests them.

A third option is on-demand delivery transformation. The first request can generate a derivative, and later requests can use the cached result. It is simple, but the first visitor may wait for processing.

## Compare the strategies

| Strategy | When it runs | Keeps an unchanged original? | Useful for |
| --- | --- | --- | --- |
| Incoming | During upload, before storing | Not as the stored transformed result unless a separate workflow preserves it | Enforcing a maximum resolution or normalized stored version |
| Eager | During or after upload | Yes, the original is kept alongside derived versions | Preparing known thumbnails or slow video renditions |
| On-demand | When a delivery request first needs it | Yes | Flexible variants that are not always used |

Choose incoming transformation carefully. If you need the original for future crops, preserve it and create derivatives instead of replacing it with a normalized version.

## Apply an incoming transformation

This upload example limits an incoming image to a maximum size while preserving its proportions:

```js
const result = await cloudinary.uploader.upload("./uploads/large-photo.jpg", {
  resource_type: "image",
  public_id: "submissions/photo-204",
  transformation: {
    width: 2000,
    height: 1200,
    crop: "limit",
  },
});
```

Use incoming transformations to enforce a storage policy, not to create browser-specific formats. Automatic format selection depends on the requesting browser and belongs in delivery behavior, not in an incoming transformation.

## Eagerly create common versions

```js
const result = await cloudinary.uploader.upload("./uploads/product.jpg", {
  resource_type: "image",
  public_id: "products/sku-204/main",
  eager: [
    { width: 360, height: 270, crop: "fill" },
    { width: 1200, height: 900, crop: "limit" },
  ],
});

console.log(result.public_id, result.eager);
```

The original is stored and the requested derivatives are prepared. Eager processing is useful for variants that are known and frequently requested.

## Run eager generation asynchronously

For a long video transformation, waiting for every derived version inside the upload request can make the interaction slow. Eager generation can run asynchronously, with a notification sent when the derivative work finishes.

```js
const result = await cloudinary.uploader.upload("./uploads/workshop.mp4", {
  resource_type: "video",
  public_id: "workshops/session-4/recording",
  eager: [
    { width: 640, height: 360, crop: "fill", format: "mp4" },
  ],
  eager_async: true,
  eager_notification_url: process.env.CLOUDINARY_EAGER_WEBHOOK_URL,
});
```

The upload response can arrive before the derived version is ready. Keep a processing status in application data and update it after a verified notification or status check. The notification address must point to a server endpoint you control and must be handled securely.

## Avoid duplicate work

If an upload preset already defines eager or incoming transformations, passing similar values again may cause duplicate work or conflicting settings. Keep the rules in one place when possible and document whether the preset or the code owns each transformation.

Eager transformations consume processing and storage resources. Generate the versions your application actually needs instead of every possible width and effect.

## Exercise 1: Choose a strategy

1. Uploaded user images must never exceed a storage dimension limit.
2. Every product needs a 360 by 270 thumbnail ready for its first page view.
3. A one-off editorial image may need a rarely used crop.

### Answer

1. Incoming transformation, if the normalized result is the version you intend to store. Preserve the original separately if future editing is required.
2. Eager transformation, because the common thumbnail should be ready before first delivery.
3. On-demand transformation, because preparing a rarely used derivative in advance may not be worthwhile.

## Exercise 2: Understand the original

A team needs to create new crops from the full-size original later. Should it replace the stored original with an incoming crop?

### Answer

Usually not. Keep the original unchanged and create derived versions with eager or on-demand transformations. If normalization is required, preserve the original in a separate safe workflow.

## Exercise 3: Model asynchronous processing

The upload succeeds but the video rendition is not ready. What status should the application show, and when should it mark the media ready?

### Answer

Show an uploaded or processing state. Mark it ready only after receiving and verifying a success notification or confirming the rendition through a trusted status check.

## Coding challenge: choose eager or incoming options

Create a helper that gives product images a stored dimension cap and prepares two delivery variants. Do not combine automatic format selection with incoming transformation.

### Solution

```js
function productUploadOptions(publicId) {
  if (!publicId) throw new Error("A public ID is required");

  return {
    resource_type: "image",
    public_id: publicId,
    transformation: {
      width: 2400,
      height: 1800,
      crop: "limit",
    },
    eager: [
      { width: 360, height: 270, crop: "fill" },
      { width: 1200, height: 900, crop: "limit" },
    ],
    overwrite: false,
  };
}
```

The incoming limit controls the stored dimensions. Eager transformations create common delivery versions in addition to that stored asset. Confirm the intended result with sample images before applying the policy broadly.

## Key takeaways

- Incoming transforms modify the stored result before saving.
- Eager transforms prepare derived versions while preserving the original.
- On-demand transforms are flexible but may need processing on their first request.
- Asynchronous eager work needs a processing state and a verified completion signal.
- Limit eager versions to variants your application will use.

## References

- [Cloudinary upload transformations](https://cloudinary.com/documentation/eager_and_incoming_transformations)

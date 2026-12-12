# Chapter 016 - Upload Large Files in Chunks

## Why chunk large uploads

A large file may take a long time to transfer. If one large request fails near the end, the client may need to start over. Chunked upload divides a file into smaller pieces and sends them in sequence. This can improve reliability for large videos and other large assets.

Chunking does not remove account limits or make an unsupported file valid. Check the current limits for the account and the upload method. Validate file size and type before starting.

## Choose a chunk size

A chunk size is the amount of data sent in each request. Smaller chunks may make retries smaller but require more requests. Larger chunks reduce request count but each retry sends more data. Use a sensible value supported by the SDK and adjust based on network and service requirements.

```text
File: 120 MB
Chunk size: 20 MB
Approximate upload requests: 6
```

This is a rough illustration. Actual byte sizes, protocol overhead, and service behavior can change the exact request count.

## Upload a large video from Node.js

The Node SDK provides a large-upload method in versions that support it. Check the installed SDK API and select the correct resource type explicitly.

```js
import { cloudinary } from "./cloudinaryClient.js";

const result = await cloudinary.uploader.upload_large(
  "./practice-assets/course-intro.mp4",
  {
    resource_type: "video",
    public_id: "training/course-intro",
    chunk_size: 20 * 1024 * 1024,
    overwrite: false,
    tags: ["training", "intro"],
  },
);

console.log({
  publicId: result.public_id,
  duration: result.duration,
  format: result.format,
});
```

For an audio file, use the resource type appropriate for audio processing in the SDK. A raw document may use a different upload method and delivery path.

## Make large uploads observable

A long-running upload should provide useful status to the user:

- Selected file name and size.
- Uploading state.
- Actual progress if the chosen API exposes progress events.
- A cancel action if supported.
- A clear failure reason and retry option.

Do not display a fake progress bar that increments based on a timer. A progress event can show transfer percentage, but server-side processing can continue after bytes are sent.

## Handle interruptions and retry policy

Before retrying, consider whether the service accepted the previous request. A network timeout can leave the browser uncertain. The application should use a stable upload attempt ID and decide whether a retry replaces the same asset or creates a distinct one. Save the final successful public ID only after validating the result.

For workflows with very large files, consider a server-side job record:

```js
const job = {
  id: "upload-job-728",
  status: "uploading",
  sourceName: "course-intro.mp4",
  attempt: 1,
  publicId: null,
};
```

Update the job when the upload starts, succeeds, or fails. Avoid exposing internal file paths or credentials in user-visible status.

## Exercise 1: Estimate the chunks

A practice upload is 90 MB and uses a 15 MB chunk size. About how many data chunks are needed, ignoring protocol overhead?

### Answer

About 6 chunks, because 90 divided by 15 is 6.

## Exercise 2: Choose the right method

A 300 KB avatar fails occasionally on a slow network. Should the application automatically switch to a large chunked video upload method?

### Answer

No. Chunking is intended for large assets and may add unnecessary complexity for a small image. First handle normal retries and network errors. Use the upload method appropriate for the asset size and SDK.

## Exercise 3: Improve the UI message

The upload bytes reached 100 percent, but the server has not returned a result. What should the UI say?

### Answer

Say that the file transfer is complete and processing is still underway, or show a neutral processing state. Do not claim the asset is saved until a successful result is received.

## Coding challenge: choose an upload method

Write a helper that chooses a normal or large upload method based on a configurable size threshold and always passes resource type and naming options.

### Solution

```js
async function uploadVideoFile(filePath, sizeBytes, publicId, cloudinary) {
  const options = {
    resource_type: "video",
    public_id: publicId,
    overwrite: false,
  };
  const largeThreshold = 100 * 1024 * 1024;

  if (!Number.isFinite(sizeBytes) || sizeBytes <= 0) {
    throw new Error("A valid file size is required");
  }

  if (sizeBytes > largeThreshold) {
    return cloudinary.uploader.upload_large(filePath, {
      ...options,
      chunk_size: 20 * 1024 * 1024,
    });
  }

  return cloudinary.uploader.upload(filePath, options);
}
```

The threshold and chunk size are examples. Confirm the account's limits and the installed SDK's behavior before using them. The helper also requires the caller to validate the file type and authorized public ID.

## Key takeaways

- Chunking splits large transfers into smaller requests.
- Select the upload method and resource type explicitly.
- Show truthful progress and distinguish transfer from processing.
- Design retry and duplicate behavior before large uploads fail in production.

## References

- [Cloudinary upload API reference](https://cloudinary.com/documentation/image_upload_api_reference#chunked_asset_upload)

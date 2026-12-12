# Chapter 019 - Upload Videos and Audio Assets

## Video assets need a different workflow

Videos can be much larger than images and take longer to process. A video workflow should plan for file size, duration, upload progress, transformation processing, access control, and playback experience.

Use the video resource type for video assets. Audio files such as MP3 or WAV commonly use the video resource family because it supports audio transformations and delivery. Set the type explicitly when the application knows what it is uploading.

## Upload a small video

```js
const result = await cloudinary.uploader.upload("./media/lesson-intro.mp4", {
  resource_type: "video",
  public_id: "lessons/lesson-12/intro",
  overwrite: false,
  tags: ["lesson", "intro"],
});

console.log({
  publicId: result.public_id,
  durationSeconds: result.duration,
  width: result.width,
  height: result.height,
  format: result.format,
});
```

The upload response can contain useful technical information. Store only the fields the application needs, such as the public ID, duration, and dimensions.

## Upload a larger video in chunks

For a large video, use the SDK's large-upload method and set the resource type to `video`:

```js
const result = await cloudinary.uploader.upload_large(
  "./media/workshop-recording.mp4",
  {
    resource_type: "video",
    public_id: "workshops/session-04/recording",
    chunk_size: 20 * 1024 * 1024,
    overwrite: false,
  },
);
```

The chunk size is an example. Confirm current file size and processing limits for the account and SDK version. If an upload is asynchronous or takes a long time to transform, track it as a job and report the final status separately from transfer progress.

## Upload audio

```js
const result = await cloudinary.uploader.upload("./media/lesson-audio.mp3", {
  resource_type: "video",
  public_id: "lessons/lesson-12/audio",
  overwrite: false,
  tags: ["lesson-audio"],
});

console.log(result.public_id, result.duration, result.format);
```

A voice recording may contain private information. Choose a restricted delivery policy if needed, and make sure the application checks access before providing playback.

## Design the media record

```js
const lessonMedia = {
  lessonId: "lesson-12",
  videoPublicId: "lessons/lesson-12/intro",
  audioPublicId: "lessons/lesson-12/audio",
  durationSeconds: 84.5,
  status: "processing",
};
```

A `processing` status is useful when upload succeeded but a required derived version is not ready. Update the status when the service finishes, often through a notification or a later check.

## Upload and playback are separate

Uploading a video does not automatically create a good playback experience. Playback may require transcoding, a suitable format, adaptive streaming, captions, controls, and layout. Later chapters cover transformations and video delivery. For now, keep the original asset reference and verify that the result is available before showing a player.

## Handle privacy and consent

Before accepting audio or video from a person, explain what will be recorded and how it will be used. Restrict access to private recordings, remove assets when retention rules require it, and avoid placing sensitive recordings in a public folder by default.

## Exercise 1: Choose the resource type

1. A short MP4 tutorial.
2. A long MP3 interview.
3. A ZIP archive of editing project files.

### Answer

1. `video`.
2. `video`, because audio workflows use the video resource family.
3. `raw`.

## Exercise 2: Identify the misleading progress message

The browser has transferred all bytes, but the video is still being processed. Should the interface show "Ready to play"?

### Answer

No. It should distinguish upload transfer from processing and playback readiness. Show a processing state until the required asset is available.

## Exercise 3: Choose an upload method

A 600 MB workshop recording is sent from a server. What should the developer consider?

### Answer

Use the large or chunked upload method supported by the SDK, set the video resource type explicitly, choose a suitable chunk size, check account limits, track progress and processing state, and design retries so duplicate assets are not created.

## Coding challenge: validate and upload a lesson video

Write a helper that takes a temporary file path, trusted lesson ID, and size. Reject invalid input and select a large upload for files above the chosen threshold.

### Solution

```js
async function uploadLessonVideo({ filePath, lessonId, sizeBytes }, cloudinary) {
  if (!filePath || !/^[a-z0-9-]+$/i.test(lessonId)) {
    throw new Error("A file and valid lesson ID are required");
  }
  if (!Number.isFinite(sizeBytes) || sizeBytes <= 0) {
    throw new Error("A valid file size is required");
  }

  const options = {
    resource_type: "video",
    public_id: `lessons/${lessonId}/recording`,
    overwrite: false,
  };
  const threshold = 100 * 1024 * 1024;

  if (sizeBytes > threshold) {
    return cloudinary.uploader.upload_large(filePath, {
      ...options,
      chunk_size: 20 * 1024 * 1024,
    });
  }

  return cloudinary.uploader.upload(filePath, options);
}
```

The threshold and chunk size are examples. Add authorization, file type checks, application limits, and cleanup of temporary files in the route that calls this helper.

## Key takeaways

- Use the video resource type for video and audio workflows.
- Large videos benefit from a chunked upload method where supported.
- Upload completion and processing readiness are separate states.
- Store a stable asset ID and only the useful technical metadata.
- Choose privacy rules before collecting personal recordings.

## References

- [Cloudinary video upload](https://cloudinary.com/documentation/video_upload)

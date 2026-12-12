# Chapter 044 - Transform Videos for Different Screens

One video file may be viewed on a phone, a laptop, or a large display. Video transformations can adjust dimensions, crop, format, and quality for delivery. A transformed video is still a video file. Adaptive streaming, which selects among multiple quality levels while playback continues, is covered in the next chapter.

## 1. Decide what the video needs to do

Before building a transformation, answer:

- Should the whole frame remain visible, or may the edges be cropped?
- What aspect ratio does the display area use?
- Is the video portrait, landscape, or square?
- What output format can the target player use?
- Is this a preview, a short clip, or the main playback file?

Do not stretch a video to fit. Stretching changes the proportions of people and objects. Use a crop, pad, or fit strategy that suits the content.

## 2. Create a video asset builder

The JavaScript URL generator can build a delivery URL for a video public ID.

```js
import { Cloudinary } from "@cloudinary/url-gen";

const cloudinary = new Cloudinary({
  cloud: { cloudName: "demo" }
});

const clip = cloudinary.video("training/intro-clip");
console.log(clip.toURL());
```

Use the exact public ID returned by the upload. Video resource identifiers and delivery type must match the stored asset.

## 3. Resize while preserving the frame

For a complete clip preview, fit the video inside a target box while preserving its aspect ratio. For a full-bleed design, a fill crop may be appropriate, but it can cut off content.

```js
import { fit } from "@cloudinary/url-gen/actions/resize";

const fittedClip = cloudinary
  .video("training/intro-clip")
  .resize(fit().width(960).height(540));

const fittedUrl = fittedClip.toURL();
```

When the source aspect ratio does not match the requested box, fit preserves the whole video and may leave unused space. Use CSS to control the surrounding layout.

## 4. Fill a fixed player area

For a thumbnail or short preview that must fill a fixed box, use a crop transformation. Important action and qualifier names should be imported from the URL generator.

```js
import { fill } from "@cloudinary/url-gen/actions/resize";
import { autoGravity } from "@cloudinary/url-gen/qualifiers/gravity";

const preview = cloudinary
  .video("training/intro-clip")
  .resize(fill().width(640).height(360).gravity(autoGravity()));

const previewUrl = preview.toURL();
```

Automatic gravity can select a focal region, but review the output. A crop that works for one scene may cut off a speaker or important action in another scene.

## 5. Use automatic delivery choices

Where supported by your delivery setup and player, automatic quality and format can reduce the need to pick one fixed output for every audience.

```js
import { auto } from "@cloudinary/url-gen/qualifiers/quality";

const optimizedPreview = cloudinary
  .video("training/intro-clip")
  .resize(fit().width(960).height(540))
  .quality(auto());

const optimizedUrl = optimizedPreview.toURL();
```

Automatic choices do not guarantee an ideal result for every source. Compare visual quality and loading behavior with representative videos and devices.

## 6. Create separate landscape and portrait variants

If an interface uses different shapes, define named variants so the component can choose intentionally.

```js
function videoVariant(publicId, layout) {
  const video = cloudinary.video(publicId);

  if (layout === "portrait") {
    return video.resize(fill().width(360).height(640).gravity(autoGravity())).toURL();
  }

  if (layout === "landscape") {
    return video.resize(fit().width(960).height(540)).toURL();
  }

  throw new Error("Unsupported video layout");
}
```

An application should validate that `publicId` refers to an allowed asset. A caller should choose from known layout names rather than supplying a raw transformation string.

## 7. Use a transformed video in HTML

For a simple MP4 delivery URL, a standard video element can provide playback controls:

```html
<video controls width="640" height="360" preload="metadata">
  <source src="TRANSFORMED_MP4_DELIVERY_URL" type="video/mp4">
  Your browser does not support this video.
</video>
```

Replace the placeholder with a URL generated for the video. Use `preload="metadata"` when the page should learn basic video details without downloading the full clip immediately. Choose `preload="none"` for many off-screen videos.

## 8. Choose poster images and accessibility text

A poster gives viewers a visual preview before playback. A video should also have a meaningful title and, when appropriate, captions or a transcript. The media transformation does not create accessibility information by itself.

```html
<video controls poster="VIDEO_POSTER_URL" width="640" height="360">
  <source src="VIDEO_DELIVERY_URL" type="video/mp4">
  <track kind="captions" src="captions.vtt" srclang="en" label="English">
</video>
```

Provide accurate captions for spoken content and ensure the controls are usable by keyboard and assistive technology.

## 9. Know when a single transformed file is not enough

A single output URL represents one delivered video variant. It does not necessarily adapt quality during playback. For long videos or variable network conditions, use an adaptive streaming workflow and a compatible player. That workflow is covered in Chapter 045.

## Exercises with answers

### Exercise 1: Fit or fill?

You must show the full frame of an instructional video inside a fixed box. Which crop behavior is more appropriate?

**Answer:** Fit, because it preserves the full frame. It may leave unused space, which CSS can handle.

### Exercise 2: When can a fill crop be useful?

**Answer:** A preview or background clip that must cover a fixed rectangle can use fill, provided cropping does not remove important content.

### Exercise 3: Does automatic quality guarantee perfect playback?

**Answer:** No. Test the output with real video examples and target devices. Adaptive streaming may be needed for long videos and changing networks.

### Exercise 4: What helps a viewer before playback?

**Answer:** A clear poster image, useful title, playback controls, and captions when speech is present.

## Coding challenge: generate two safe display variants

Write a function that creates either a 320 by 180 card preview or a 720 by 1280 vertical preview. Reject any other layout.

### Solution

```js
import { fill } from "@cloudinary/url-gen/actions/resize";
import { autoGravity } from "@cloudinary/url-gen/qualifiers/gravity";

function createVideoPreview(publicId, layout) {
  const sizes = {
    card: { width: 320, height: 180 },
    vertical: { width: 720, height: 1280 }
  };

  const size = sizes[layout];
  if (!size) throw new Error("Unsupported preview layout");

  return cloudinary
    .video(publicId)
    .resize(fill().width(size.width).height(size.height).gravity(autoGravity()))
    .toURL();
}
```

Review the crop for each clip and use an alternative transformation when automatic focal selection is not suitable.

## Chapter recap

- Video transformations can resize, crop, and optimize a delivered file.
- Fit preserves the frame; fill covers a box and may crop content.
- Use named layout choices and validate media IDs.
- Add posters, controls, and captions for a usable video interface.
- A transformed file is not the same as adaptive bitrate streaming.

## References

- [Cloudinary video transformations](https://cloudinary.com/documentation/video_transformation)

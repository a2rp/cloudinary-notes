# Chapter 045 - Deliver Video with Streaming and a Player

A transformed MP4 is a single video file. Adaptive bitrate streaming uses a manifest and several representations, allowing a compatible player to switch quality as the viewer's connection changes. Cloudinary can produce HLS or MPEG-DASH delivery from a source video and the Cloudinary Video Player can play these streams across supported browsers.

## 1. Progressive delivery and adaptive streaming

**Progressive delivery** sends one file that can begin playing before the full file is downloaded. This is often a good choice for short clips.

**Adaptive bitrate streaming** divides playback into segments and offers multiple quality levels. The player can select a suitable representation as bandwidth or device capacity changes. This is useful for longer videos and variable connections.

Streaming adds a manifest request and processing. For a short clip, a progressive file may start sooner and be simpler.

## 2. Understand HLS and DASH

HLS and MPEG-DASH are streaming protocols. They use a manifest that describes the available media segments and representations. The player reads the manifest and requests the needed pieces during playback.

Not every browser natively plays every streaming protocol. A compatible player can provide playback support where native support is missing.

## 3. Install the video player

For a JavaScript project using a package manager:

```bash
npm install cloudinary-video-player
```

Import the player and its CSS:

```js
import cloudinary from "cloudinary-video-player";
import "cloudinary-video-player/player.min.css";
```

When using HLS or DASH with a module build, include the adaptive streaming module. DASH also needs its DASH module.

```js
import "cloudinary-video-player/adaptive-streaming";
// Import only when using DASH:
// import "cloudinary-video-player/dash";
```

Check the installed package version and its module paths before adding imports to a project.

## 4. Add a video element

Give the player a stable ID and an accessible title. Add a poster to show an image before playback.

```html
<video
  id="lesson-player"
  controls
  playsinline
  width="960"
  height="540"
  poster="LESSON_POSTER_URL"
  aria-label="Lesson: Cloudinary upload basics">
</video>
```

Do not autoplay audio unexpectedly. Captions and keyboard-accessible controls matter for learners using assistive technology.

## 5. Initialize progressive playback

The default player source behavior uses automatic format selection for progressive playback. This is often appropriate for a short clip.

```js
const player = await cloudinary.player("lesson-player", {
  cloudName: "demo",
  controls: true,
  muted: false,
  loop: false
});

player.source("training/intro-clip");
```

The `cloudinary.player()` method is asynchronous in the current lightweight package entry point. Wait for it before calling methods on the returned player.

## 6. Enable HLS adaptive playback

To use HLS, set the player source type to HLS. Automatic streaming profile selection can choose appropriate representations from the original video.

```js
const hlsPlayer = await cloudinary.player("lesson-player", {
  cloudName: "demo",
  controls: true,
  sourceTypes: ["hls"]
});

hlsPlayer.source("training/intro-clip");
```

The player generates a delivery request for an HLS manifest and automatic streaming profile. The first request may trigger processing. For DASH, processing can be asynchronous, so a request may temporarily indicate that processing is still underway.

## 7. Use a manual streaming profile when needed

An account can use a predefined or custom streaming profile. Profiles specify output levels and can provide more control over resolution and bitrate. Choose a profile based on the source and audience. Avoid generating unnecessary high-resolution levels for a low-resolution source.

Before using a custom profile:

1. Decide the target resolutions and bitrates.
2. Confirm the output is suitable for the source.
3. Request generation before the viewer needs it when first-play delay matters.
4. Deliver the exact profile and transformation combination used during generation.

Automatic selection is simpler for a first implementation. Use custom profiles when testing shows that a specific policy is needed.

## 8. Prepare streams ahead of playback

On-demand processing can reduce unnecessary work when only a small share of uploaded videos are watched. If a video must be ready immediately, request an eager transformation during upload or process it in a background job, then notify the application when processing completes.

Do not block the user interface while creating every possible video format. Save the job state and show a clear processing status.

## 9. Responsive player behavior

The player can adapt to the available screen size. Responsive width breakpoints are useful for progressive video delivery. Do not enable progressive breakpoints for HLS or DASH adaptive sources, because the streaming protocol is already managing representation selection and the combination can prevent playback.

Use CSS for the player container:

```css
.video-frame {
  width: min(100%, 960px);
  aspect-ratio: 16 / 9;
  margin-inline: auto;
}

.video-frame video {
  display: block;
  width: 100%;
  height: 100%;
}
```

## 10. Include captions and chapters

Captions help people who are Deaf or hard of hearing, and they are useful in noisy or quiet environments. Add a transcript or chapter markers when the player and workflow support them.

```html
<track
  kind="captions"
  src="captions/lesson-en.vtt"
  srclang="en"
  label="English"
  default>
```

Keep caption files synchronized with the video version. A replaced video may require updated captions.

## Exercises with answers

### Exercise 1: Which delivery type fits a short teaser?

**Answer:** Progressive delivery is often suitable for a short teaser because it is simpler and can start quickly without a manifest round trip.

### Exercise 2: Which delivery type fits a long course lesson on mobile networks?

**Answer:** Adaptive streaming is a strong option because the player can select a quality that fits the current network and device.

### Exercise 3: Does every browser natively play HLS and DASH?

**Answer:** No. Browser support differs, so a compatible player is useful for consistent playback.

### Exercise 4: Should progressive width breakpoints be enabled for HLS?

**Answer:** No. HLS or DASH adaptive playback already selects a representation. Do not combine progressive breakpoints with adaptive sources.

## Coding challenge: initialize an HLS lesson player

Create an asynchronous function that initializes a player for the `demo` cloud, enables controls, sets HLS as the source type, and loads `training/intro-clip`.

### Solution

```js
async function startLessonPlayer() {
  const player = await cloudinary.player("lesson-player", {
    cloudName: "demo",
    controls: true,
    sourceTypes: ["hls"]
  });

  player.source("training/intro-clip");
  return player;
}
```

Load the adaptive streaming module in a modular installation. Test the asset, player, captions, and network behavior in the browsers your audience uses.

## Chapter recap

- Progressive delivery sends one file; adaptive streaming can switch between representations.
- HLS and DASH need a compatible player across browsers.
- Short clips often work well with progressive delivery; long videos may benefit from adaptive streaming.
- Prepare streams ahead of playback when startup delay is unacceptable.
- Add captions and avoid mixing progressive breakpoints with HLS or DASH sources.

## References

- [Cloudinary video player](https://cloudinary.com/documentation/video_player)

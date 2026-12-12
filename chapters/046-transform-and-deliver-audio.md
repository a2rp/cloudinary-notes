# Chapter 046 - Transform and Deliver Audio

Cloudinary can store and deliver audio files, convert supported audio formats, trim clips, adjust audio settings, and create waveform images. Audio assets use the `video` resource type in Cloudinary because they share the media processing pipeline with video.

## 1. Upload audio as a video resource

When uploading an audio file with the SDK, specify the video resource type or use automatic type detection when the upload workflow supports it.

```js
const result = await cloudinary.uploader.upload("./episode.wav", {
  resource_type: "video",
  folder: "podcasts",
  public_id: "episode-01"
});

console.log(result.public_id, result.resource_type, result.format);
```

Remember this rule when requesting an asset with the Admin API or generating a delivery URL. An MP3 is not handled as a `raw` file simply because it contains no video frames.

## 2. Play audio in a browser

A standard HTML audio element can play a supported delivery URL:

```html
<audio controls preload="metadata">
  <source src="AUDIO_DELIVERY_URL" type="audio/mpeg">
  Your browser does not support audio playback.
</audio>
```

Provide a clear title or surrounding text so listeners know what will play. Use captions or a transcript when the recording includes spoken information.

## 3. Use the Cloudinary Video Player for audio

The Cloudinary Video Player can also play audio-only assets. Configure its source type as audio and pass the public ID.

```js
const player = await cloudinary.player("podcast-player", {
  cloudName: "demo",
  sourceTypes: ["audio"],
  controls: true
});

player.source("podcasts/episode-01");
```

The asset still uses the `video` resource type in Cloudinary. The player can provide a consistent interface, while an HTML audio element is often enough for a simple podcast player.

## 4. Convert an audio format

The delivery format can be selected in the generated URL when the format is supported. For example, a source WAV can be delivered as MP3.

```js
const mp3Url = cloudinary.url("podcasts/episode-01", {
  resource_type: "video",
  format: "mp3"
});
```

Test converted output for sound quality, duration, and correct MIME type. Not every upload format is available for every delivery format.

## 5. Trim an audio clip

Time-based video transformations also apply to audio. This example starts at 30 seconds and delivers a 15-second segment.

```js
const previewUrl = cloudinary.url("podcasts/episode-01", {
  resource_type: "video",
  format: "mp3",
  start_offset: 30,
  duration: 15
});
```

If the source is shorter than the requested range, the output may be shorter than expected. Validate the source duration and check the generated result.

## 6. Adjust volume and audio properties

Audio transformations can adjust volume, codec, and sampling frequency. Use them to meet an actual delivery requirement rather than changing sound blindly.

Illustrative Node URL builder example:

```js
const normalizedVolume = cloudinary.url("podcasts/episode-01", {
  resource_type: "video",
  format: "mp3",
  effect: "volume:80"
});
```

The volume effect can be configured using supported percentage or decibel values. Exact option names may vary by SDK. Listen to test output on headphones and speakers, and avoid clipping or unintentionally changing the speaker's level.

## 7. Optimize audio cautiously

For audio-only MP3 delivery, automatic quality can reduce file size while aiming to preserve sound quality. It does not replace listening tests, and not every source or format has the same behavior.

```js
const optimizedMp3Url = cloudinary.url("podcasts/episode-01", {
  resource_type: "video",
  format: "mp3",
  quality: "auto"
});
```

Compare file size and sound quality before using the transformation for a large catalog.

## 8. Generate a waveform image

A waveform is a visual representation of sound amplitude over time. It can help people navigate a recording, but it is not a transcript and does not describe the spoken content.

```js
const waveformUrl = cloudinary.url("podcasts/episode-01", {
  resource_type: "video",
  format: "png",
  flags: "waveform"
});
```

Review the waveform dimensions and styling for your player. Provide a text-based playback control and transcript so information is not available only as an image.

## 9. Audio versus video transformations

Audio supports transformations that affect time, sound, or file properties, such as trimming and volume. Visual operations such as resizing, cropping, gravity, and image overlays do not apply to audio-only files.

If a transformation does not make sense for a sound-only source, do not assume it will create a meaningful result.

## Exercises with answers

### Exercise 1: Which resource type should an MP3 use?

**Answer:** Use the `video` resource type for Cloudinary API operations, even though the file is audio-only.

### Exercise 2: Does a waveform provide a transcript?

**Answer:** No. A waveform depicts sound amplitude. Spoken words need captions or a transcript.

### Exercise 3: Which transformations apply to audio?

**Answer:** Time, sound, and file-property operations such as trimming, format conversion, bitrate, and volume can apply. Visual resizing and cropping do not apply.

### Exercise 4: What should be checked after conversion?

**Answer:** Listen to the output, verify duration and format, and compare file size and sound quality.

## Coding challenge: create a 20-second podcast preview

Generate an MP3 delivery URL for the audio asset `podcasts/episode-01`, starting at 45 seconds and lasting 20 seconds.

### Solution

```js
function podcastPreviewUrl(publicId) {
  return cloudinary.url(publicId, {
    resource_type: "video",
    format: "mp3",
    start_offset: 45,
    duration: 20
  });
}

const previewUrl = podcastPreviewUrl("podcasts/episode-01");
```

Check that the original recording is at least 65 seconds long. For a real podcast page, include controls, a descriptive title, and a transcript or captions when relevant.

## Chapter recap

- Audio files use Cloudinary's `video` resource type.
- Audio can be played with an HTML audio element or the Cloudinary Video Player.
- Supported conversions, trimming, volume settings, and waveform generation can help build an audio experience.
- Validate the output format and listen to transformed audio.
- A waveform is not a substitute for accessible text or captions.

## References

- [Cloudinary audio transformations](https://cloudinary.com/documentation/audio_transformations)

# Chapter 047 - Add Accessible and Search-Friendly Media

Media makes a page easier to understand, but only when people and search systems can identify its purpose. Accessible media includes meaningful alternative text, captions, transcripts, controls, and sensible loading behavior. Search-friendly media also uses descriptive page context and accurate metadata.

## 1. Write useful alternative text

Alternative text describes the meaning or purpose of an image in its page context. It should be concise and useful, not a keyword list.

Examples:

```html
<img src="PRODUCT_IMAGE_URL" alt="Blue ceramic mug with a white handle">
```

If an image only adds decoration and has no informational purpose, use an empty alt value:

```html
<img src="DECORATIVE_SWIRL_URL" alt="">
```

Do not repeat nearby text unnecessarily. For a linked image, describe where the link goes or what action it performs when that meaning is not already clear.

## 2. Keep text out of images when possible

Important headings, labels, and instructions should generally be real page text rather than baked into an image. Real text can resize, translate, be selected, and be read by assistive technology. If an image contains meaningful text, make that information available nearby.

## 3. Add captions and transcripts to video

Captions include spoken words and meaningful sounds. A transcript provides a text version of the audio. Captions support people who cannot hear the audio and viewers who watch without sound.

```html
<video controls width="960" height="540" poster="POSTER_IMAGE_URL">
  <source src="VIDEO_URL" type="video/mp4">
  <track
    kind="captions"
    src="captions/lesson-en.vtt"
    srclang="en"
    label="English"
    default>
  Your browser does not support video playback.
</video>
```

Captions should match the correct version of the video. If you replace the video, review and update its caption file.

## 4. Describe audio content in text

Audio controls should have a clear title. Provide a transcript for spoken content when practical. A waveform or cover image can make the player visually useful, but it cannot replace the spoken words in text.

```html
<section aria-labelledby="episode-title">
  <h2 id="episode-title">Episode 1: Getting started</h2>
  <audio controls preload="metadata">
    <source src="AUDIO_URL" type="audio/mpeg">
  </audio>
  <a href="transcripts/episode-1.html">Read the episode transcript</a>
</section>
```

## 5. Choose responsive dimensions and loading behavior

Use responsive images and reserve their dimensions to prevent layout shifts. Lazy-load below-the-fold images. The primary page image should not be delayed unnecessarily.

```html
<img
  src="TRANSFORMED_IMAGE_URL"
  alt="A path through a green forest"
  width="960"
  height="640"
  loading="lazy">
```

Use a transformation that preserves important content. A crop may remove signs, faces, product details, or text.

## 6. Make players operable

Users should be able to pause, seek, control volume, and enable captions using a keyboard and assistive technology. Avoid autoplay with sound. Make focus visible and ensure custom buttons have accessible names.

Test the page without a mouse and with a screen reader when possible. A player may provide built-in controls, but the surrounding page still needs accessible labels and descriptions.

## 7. Use descriptive media context

Search systems learn about media from the page around it, the text alternative, the page title, and relevant structured information. Give each image a descriptive, human-readable context. Avoid stuffing `alt`, captions, or filenames with repeated keywords.

Example:

```html
<figure>
  <img src="ARTICLE_IMAGE_URL" alt="A gardener watering tomato seedlings">
  <figcaption>Tomato seedlings need steady moisture during early growth.</figcaption>
</figure>
```

Public IDs and filenames can help teams organize content, but changing an ID alone does not guarantee better search results.

## 8. Separate descriptive data from private data

Descriptions and captions may be public. Do not store confidential notes, identity details, or access tokens in public metadata. Keep sensitive business records in the application system with appropriate access controls.

## 9. Review before publishing

Use a small checklist for each media page:

1. Does every informative image have accurate alt text?
2. Are decorative images ignored by assistive technology?
3. Do videos include captions and useful titles?
4. Is spoken audio available as a transcript where needed?
5. Do images reserve space and load at suitable sizes?
6. Can every control be used with a keyboard?
7. Does the page explain the media without relying on the image alone?

## Exercises with answers

### Exercise 1: Write alt text

An image on a product page shows a red backpack with two side pockets. Write useful alt text.

**Answer:** `Red backpack with two side pockets` is concise and describes the visible product detail.

### Exercise 2: Decorative divider

A decorative line separates two sections and adds no information. What alt value should its image use?

**Answer:** Use an empty alt value, `alt=""`, so assistive technology can skip it.

### Exercise 3: Are captions and alt text interchangeable?

**Answer:** No. Alt text describes an image. Captions provide synchronized text for video audio, including speech and meaningful sounds.

### Exercise 4: Does a descriptive public ID guarantee search ranking?

**Answer:** No. It can help internal organization, but search visibility depends on many signals, including page content and accessibility text.

## Coding challenge: create an accessible media card

Build a card with a meaningful image description, a title, a caption, and dimensions that reserve layout space.

### Solution

```jsx
function MediaCard({ item }) {
  return (
    <article className="media-card">
      <img
        src={item.imageUrl}
        alt={item.imageAlt}
        width="640"
        height="420"
        loading="lazy"
      />
      <h2>{item.title}</h2>
      <p>{item.caption}</p>
    </article>
  );
}
```

For a decorative image, provide an empty `imageAlt`. For meaningful media, ensure the application content contains an accurate description rather than a generic filename.

## Chapter recap

- Write alternative text based on an image's purpose in context.
- Use captions for video and transcripts for spoken audio.
- Keep controls keyboard-operable and avoid unexpected autoplay.
- Reserve layout space and choose responsive loading behavior.
- Descriptive metadata helps people understand content but does not guarantee search ranking.

## References

- [Cloudinary image SEO](https://cloudinary.com/documentation/seo_friendly_assets)

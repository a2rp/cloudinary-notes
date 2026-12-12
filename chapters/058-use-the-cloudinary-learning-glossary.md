# Chapter 058 - Use the Cloudinary Learning Glossary

This glossary gives short explanations for terms used throughout the notes. Read the terms in order or use the chapter as a quick reminder when working through an example.

## A

**Access control:** Rules that decide who may view or manage an asset.

**Adaptive bitrate streaming:** Video delivery that can switch among quality representations as network or device conditions change.

**Alt text:** A text description that communicates an image's purpose to people who cannot see it.

**API:** A defined way for one program to request data or actions from another program.

**API key:** A credential identifier used with Cloudinary account operations. It is not the same as the confidential API secret.

**API secret:** Confidential credential used by trusted server code for authentication and signatures.

**Asset:** A file stored and managed in a Cloudinary product environment, such as an image, video, or raw file.

**Authenticated delivery:** A restricted delivery mode where access requires an approved authentication mechanism.

## B

**Backup:** A retained copy that may help recover an asset when backup is enabled and the copy is still within retention.

**Bandwidth:** The amount of media data delivered across a network during a period.

**Bitrate:** The amount of encoded audio or video data used per unit of time.

**Browser cache:** Local storage a browser uses to keep previously requested resources for faster repeat visits.

## C

**Cache:** A saved copy of a response that can be reused without retrieving or processing it again.

**Cache invalidation:** A request to remove or refresh supported cached copies.

**Caption:** Synchronized text for video audio, including speech and meaningful sounds.

**CDN:** A content delivery network that serves cached content from locations closer to viewers.

**Cloud name:** The public identifier for a Cloudinary product environment.

**Context:** Key-value information attached to an asset to describe it.

**Crop:** Selecting part of an image or video frame to fit a target size.

**Cursor:** An opaque token returned by a paginated API to request the next batch of results.

## D

**Delivery URL:** An address used by an application to request a stored or transformed asset.

**Derivative:** A generated version of an original asset, often created by a transformation.

**DASH:** MPEG-DASH, an adaptive streaming protocol that uses a manifest and media segments.

## E

**Eager transformation:** A transformation generated during or soon after upload rather than waiting for the first delivery request.

**Environment variable:** A value configured for a process, often used to provide credentials without writing them into source code.

## F

**Format conversion:** Delivering an asset in a different supported file format.

**Folder:** An organizational grouping used to help people browse assets. It may be related to, but is not always identical with, a public-ID path.

## H

**HLS:** HTTP Live Streaming, an adaptive streaming protocol that uses a manifest and media segments.

**Webhook:** An HTTP notification sent to an application's server when a configured event occurs.

## I

**Image transformation:** An operation that changes an image for delivery, such as resizing, cropping, formatting, or adding an effect.

**Invalidation:** See cache invalidation.

## J

**JSON:** A text format for representing structured values such as objects, arrays, strings, numbers, and booleans.

## L

**Lazy loading:** Waiting to load an off-screen image or component until it is likely to be needed.

## M

**Metadata:** Information describing an asset, such as its format, tags, dimensions, or application context.

**Moderation:** A review process that checks content against an application's policy, either automatically or by a person.

## O

**Original:** The uploaded source asset before a delivery transformation is applied.

**Overwrite:** Replacing content associated with an existing asset identifier when the operation allows it.

## P

**Pagination:** Dividing a large result set into smaller pages.

**Preset:** A saved configuration that applies a known set of upload or processing choices.

**Private delivery:** A restricted delivery mode that requires an approved access flow.

**Public ID:** An asset identifier used by Cloudinary APIs and URL generation. It is not a password or proof of access permission.

## R

**Raw asset:** A file that is not handled as an image or video asset type, depending on Cloudinary's type detection and supported formats.

**Raw body:** The original bytes or exact serialized text of an HTTP request before a framework parses or changes it.

**Resource type:** A broad asset family such as `image`, `video`, or `raw`. Audio assets use the video resource type.

**Responsive image:** An image delivered at a size suited to its layout and display conditions.

**Revision:** A recorded prior state or change history entry when supported by account features.

## S

**Secure URL:** An HTTPS delivery address returned for an asset.

**Signature:** A cryptographic value used to authenticate a request or verify a notification. Different signature types have different inputs and purposes.

**Signed upload:** An upload authorized with a server-generated signature. The API secret remains on the server.

**Storage:** The amount of original assets, derivatives, and other retained media occupying the account.

**Structured metadata:** Defined metadata fields with controlled types or values.

## T

**Tag:** A simple label used to group or filter assets.

**Timestamp:** A time value included in requests or events, often used to limit how long a signature is valid.

**Transformation:** A change applied to a media asset during upload processing or delivery.

**Transformation profile:** A named or application-defined set of transformation choices.

## U

**Unsigned upload:** An upload that uses a restricted preset and does not require the browser to receive an API secret. The preset must be configured defensively.

**Upload preset:** A reusable configuration that controls upload behavior.

**Upload Widget:** A user interface for selecting and uploading files, configurable with approved upload settings.

## V

**Version:** A value used in a delivery URL to distinguish a current asset version from older cached output. It is not itself a backup.

**Video player:** A playback interface that handles video controls and may support features such as captions, playlists, or adaptive streaming.

**Viewport:** The visible portion of a page or screen.

## W

**Waveform:** A visual graph representing changes in audio amplitude over time. It is not a transcript.

**WebVTT:** A plain-text format used to provide timed captions or subtitles for media players.

## How to use the glossary

When you meet an unfamiliar term:

1. Identify whether it describes a file, an API operation, an access rule, or a delivery behavior.
2. Read the chapter that uses the term.
3. Follow the example and identify which values are public and which must stay private.
4. Explain the term in your own words before using it in a project.

## Exercises with answers

### Exercise 1: Which value identifies an asset?

Choose among `public_id`, `api_secret`, and `alt`.

**Answer:** `public_id` identifies the asset. The API secret is a confidential credential, and alt text describes the image for users.

### Exercise 2: What is the difference between a version and a backup?

**Answer:** A version distinguishes delivery URLs for asset versions. A backup is a retained copy that can support recovery when available.

### Exercise 3: Which resource type should an audio file use?

**Answer:** `video` is the Cloudinary resource type for audio files.

### Exercise 4: Is a webhook a synchronous API response?

**Answer:** No. A webhook is a separate HTTP notification sent when a configured event occurs.

## Coding challenge: find glossary terms in a sentence

Write a function that returns which terms from a small glossary appear in a sentence, ignoring letter case.

### Solution

```js
function findTerms(sentence, terms) {
  const normalized = sentence.toLowerCase();
  return terms.filter((term) => normalized.includes(term.toLowerCase()));
}

const found = findTerms(
  "A signed upload uses a public ID and a timestamp.",
  ["signed upload", "public ID", "webhook"]
);

console.log(found);
// ["signed upload", "public ID"]
```

For larger text, consider word boundaries so a short term does not accidentally match part of another word.

## Chapter recap

- Assets have identifiers, resource types, metadata, and delivery behavior.
- Access control and transformation control solve different problems.
- Signatures, versions, backups, and invalidation are separate concepts.
- A webhook is an asynchronous notification, and pagination uses API-provided cursors.
- Use the detailed chapters for full procedures and the glossary for quick reminders.

## References

- [Cloudinary documentation](https://cloudinary.com/documentation)

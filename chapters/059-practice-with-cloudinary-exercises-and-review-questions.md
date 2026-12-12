# Chapter 059 - Practice with Cloudinary Exercises and Review Questions

Use this chapter to check your understanding of the course. Try each question before reading the answer. The examples cover uploads, identifiers, transformations, asset management, security, delivery, and operations.

## Part 1: Review questions with answers

### 1. What is an asset?

**Answer:** A file stored and managed in a Cloudinary product environment, such as an image, video, audio file, or raw file.

### 2. What does a public ID do?

**Answer:** It identifies an asset for API operations and delivery URL generation. It does not grant permission to view the asset.

### 3. What is a resource type?

**Answer:** A broad asset family used for upload and delivery operations, such as `image`, `video`, or `raw`. Audio files use the `video` resource type.

### 4. Which credential must never be placed in browser code?

**Answer:** The API secret. It must remain in trusted server configuration.

### 5. Why use an upload preset?

**Answer:** It centralizes reusable upload choices and policy, such as folder, formats, transformations, and moderation settings.

### 6. Is an unsigned preset name a secret?

**Answer:** No. Client-side code can reveal it. Configure the preset as if an untrusted user may discover the name.

### 7. What is the purpose of a signed upload?

**Answer:** A trusted server authorizes a specific upload parameter set without exposing the API secret to the browser.

### 8. What happens if a signed parameter changes after signing?

**Answer:** The request parameters no longer match the signature and the upload can be rejected. Generate a new signature for the exact approved values.

### 9. What is the difference between a transformation and an upload?

**Answer:** An upload stores an asset. A transformation changes a delivered or processed version of an asset, such as its size, crop, format, or effects.

### 10. What is a responsive image?

**Answer:** An image delivered at a size suitable for its layout and viewing conditions, rather than always sending one large original.

### 11. When is a fill crop useful?

**Answer:** When an image must cover a fixed box. It may crop the edges, so check that important content remains visible.

### 12. What is the difference between progressive video and adaptive streaming?

**Answer:** Progressive delivery serves a single file. Adaptive streaming uses multiple representations and can change quality during playback based on conditions.

### 13. What is a tag useful for?

**Answer:** A simple label for grouping and filtering assets.

### 14. When is structured metadata useful?

**Answer:** When an asset needs fields with defined types or allowed values, such as an approval state or date.

### 15. Why use pagination for the Admin API?

**Answer:** It limits response size and work per request, making large libraries easier and more efficient to browse.

### 16. What does a pagination cursor represent?

**Answer:** An opaque value returned by the API to request a later page. It is not an authorization token.

### 17. Why verify a webhook signature?

**Answer:** To confirm the notification matches a signature from the expected service and to reject forged requests.

### 18. Why should webhook processing be idempotent?

**Answer:** A notification may be delivered more than once. Idempotency prevents repeated side effects such as duplicate records or emails.

### 19. Does a URL version equal a backup?

**Answer:** No. A version distinguishes delivery URLs. A backup is a retained copy that can support recovery when available.

### 20. What does CDN invalidation do?

**Answer:** It requests removal or refresh of supported cached responses. It may take time and cannot erase copies already downloaded or held by other systems.

### 21. Why should a pending moderation result not be public?

**Answer:** The content has not yet passed the application's review policy. Keep it unavailable until an approved outcome is verified.

### 22. What should be checked before deleting an asset?

**Answer:** Authorization, ownership, application references, backups or retention requirements, and whether a soft-delete or review step is needed.

### 23. What can cause an old image to appear after replacement?

**Answer:** A CDN or browser may have cached the old delivery URL. Use the new returned version and request invalidation when needed.

### 24. What should be tested before a media integration release?

**Answer:** Upload success and failure, access controls, transformations, file validation, visual output, responsive behavior, captions, and cleanup of test assets.

## Part 2: Practical exercises with solutions

### Exercise A: Choose an identifier

Create a stable public ID for a profile image owned by application user `u-204`.

**Solution:** `profiles/u-204/avatar`. It uses an internal stable ID rather than a display name or email address.

### Exercise B: Choose metadata

A product photo needs an internal category label, an alt description, and a fixed approval state chosen from three values. Which metadata types fit?

**Solution:** Use a tag for the broad category, context or the application content database for the alt description, and a structured single-choice field for the controlled approval state.

### Exercise C: Make a query safer

A browser sends an arbitrary Admin API search expression. What is safer?

**Solution:** Authenticate the user and map a small set of allowed filters to fixed expressions on the server. Return only the fields the interface needs.

### Exercise D: Respond to a stale image

An upload succeeded but the page still shows the old image. List the first three checks.

**Solution:** Confirm the upload returned a new version, confirm the application uses the new generated URL, then request supported invalidation and allow time for caches to update.

### Exercise E: Secure a public upload flow

List four controls for an unsigned image upload preset.

**Solution:** Restrict allowed formats, prevent arbitrary public IDs when possible, limit the preset to the required options, and apply application-side authentication, quota, and review policy. The preset name is not a secret.

### Exercise F: Choose a delivery mode

A short decorative background clip plays once on a landing page. A 45-minute course video needs to work across varying mobile networks. Which approach is suitable?

**Solution:** The short clip can use progressive delivery if its size and autoplay behavior are appropriate. The course video is a stronger candidate for adaptive streaming with a compatible player and captions.

### Exercise G: Plan a migration recovery

A batch migration stops after 40 percent of files. What lets you resume safely?

**Solution:** A durable source-to-target map with per-file status, stable IDs, and idempotent batch operations. Skip completed records, retry temporary failures, and report permanent failures.

## Part 3: Coding challenge - build an approved image URL helper

Create a helper that accepts only a known image profile, generates an automatic-format URL, and rejects unknown profiles. Do not accept a raw transformation from the caller.

### Solution

```js
import { Cloudinary } from "@cloudinary/url-gen";
import { fill } from "@cloudinary/url-gen/actions/resize";
import { auto } from "@cloudinary/url-gen/qualifiers/format";
import { auto as autoQuality } from "@cloudinary/url-gen/qualifiers/quality";

const cloudinary = new Cloudinary({
  cloud: { cloudName: "demo" }
});

const profiles = {
  thumbnail: { width: 160, height: 160 },
  card: { width: 640, height: 420 },
  hero: { width: 1440, height: 720 }
};

export function approvedImageUrl(publicId, profileName) {
  const profile = profiles[profileName];
  if (!profile) throw new Error("Unsupported image profile");

  return cloudinary
    .image(publicId)
    .resize(fill().width(profile.width).height(profile.height))
    .format(auto())
    .quality(autoQuality())
    .toURL();
}
```

The application should validate that the caller may access the selected asset, especially for private content. This helper only controls transformation choices.

## Part 4: Mini review quiz

Choose the best answer.

### 1. Where does an API secret belong?

A. In a React environment variable exposed to the browser  
B. In trusted server configuration  
C. In a public asset tag

**Answer:** B.

### 2. Which choice is not an access-control mechanism?

A. Authenticated delivery  
B. Server authorization  
C. An unpredictable public ID

**Answer:** C. A hard-to-guess ID is still an identifier, not a permission system.

### 3. What is the safest default for an unknown transformation profile?

A. Accept any values  
B. Reject it  
C. Use the largest dimensions possible

**Answer:** B.

### 4. When should the server acknowledge a webhook?

A. Before verifying it  
B. After durably storing or queuing a verified event  
C. Only after all slow image processing has finished

**Answer:** B.

### 5. What should a migration preserve?

A. Only file names  
B. A source-to-target mapping, metadata, access rules, and per-item status  
C. Only thumbnails

**Answer:** B.

## Self-check checklist

You are ready to build a small integration when you can explain and demonstrate:

- How an asset is uploaded, identified, transformed, and delivered.
- Where API credentials belong and how a signed upload is authorized.
- How resource types, delivery types, public IDs, and metadata differ.
- How to secure uploads and review user-generated content.
- How to paginate, verify webhooks, and handle retries.
- How to debug stale media and measure usage.
- How to test and release a change with rollback and cleanup plans.

## Chapter recap

- Review concepts through small scenarios, not memorization alone.
- Keep identifiers, credentials, metadata, and permissions distinct.
- Validate inputs and test both accepted and rejected cases.
- Use provided solution patterns as a starting point and adapt them to the installed SDK version.
- Apply the self-check before building or releasing a Cloudinary integration.

## References

- [Cloudinary documentation](https://cloudinary.com/documentation)

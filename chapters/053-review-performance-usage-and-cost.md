# Chapter 053 - Review Performance, Usage, and Cost

Media performance affects page speed and user experience. Media usage also affects account capacity and cost. A useful review connects what users experience with the activity shown in account reports.

Usage measurements and plan rules can change. Check the current account dashboard and plan details before making budgeting decisions. This chapter focuses on what to measure and how to improve it.

## 1. Understand the main usage categories

Common categories include:

- **Storage:** Original assets, generated derivatives, and retained backups.
- **Transformations:** New derived versions generated from transformation requests or upload processing.
- **Delivery:** Bytes, impressions, or video playback measures depending on the account plan.
- **Add-ons or special processing:** Optional analysis and media-processing features.

Repeated requests for a derivative that already exists may not count the same way as generating a new derivative. Review the current usage rules for your account rather than assuming every request has identical impact.

## 2. Establish a baseline

Before optimizing, record a typical period of usage and application performance:

1. Storage and asset count by resource type.
2. Transformation activity and which media types cause it.
3. Delivery usage and the most requested assets.
4. Page load, image transfer size, and video start time.
5. Error rates and failed transformations.

Compare trends over time. One busy launch day is different from a sustained increase.

## 3. Optimize images for their display size

Do not send a full-resolution original to a small card. Generate a version close to the actual display dimensions and use automatic format and quality where suitable.

```js
const productCardUrl = cloudinary.url("products/mug-blue", {
  width: 640,
  height: 420,
  crop: "fill",
  gravity: "auto",
  fetch_format: "auto",
  quality: "auto"
});
```

Avoid making hundreds of slightly different sizes if a smaller set of responsive breakpoints would serve the layout. Consistent transformation profiles help reuse generated derivatives.

## 4. Use responsive media delivery

Responsive images send a suitable size for the layout and device. Use `srcset`, a responsive plugin, or another supported approach. Specify intrinsic dimensions so the browser can reserve space before the file arrives.

For video, use responsive breakpoints for progressive delivery where appropriate. For adaptive streaming, let the player select stream representations rather than also applying progressive breakpoints.

## 5. Avoid unnecessary eager transformations

Eager transformations can make a derivative ready before a viewer requests it, which can reduce first-view delay. They also create derivatives that take processing and storage. Generate only outputs that the application will actually use.

Consider:

- Eager generation for essential video streams or high-traffic images.
- On-demand generation for rarely viewed variants.
- A limited set of named transformations for repeated design sizes.

Measure the result instead of eagerly generating every combination.

## 6. Keep storage under control

Review duplicate uploads, unused assets, unnecessary derived versions, and backup retention. Do not delete assets based only on a lack of recent views; check application references and retention rules first.

Use an asset inventory and a planned cleanup workflow. Keep backups when recovery needs justify them, and know how backup storage contributes to the account's usage.

## 7. Reduce avoidable delivery bytes

Use appropriately sized transformations and automatic format selection where appropriate. For video, choose progressive or adaptive delivery based on video length and audience networks. For audio, select a supported format and bitrate that preserves acceptable sound.

Do not reduce quality until media becomes visibly or audibly poor. Test representative devices and content.

## 8. Monitor usage reports and alerts

Review the product environment dashboard and usage reports regularly. Compare by date range, resource type, and metric when available. Configure usage notifications or thresholds supported by the account.

An alert should identify what changed and who will investigate it. A dashboard is most useful when the team has a normal baseline and a response plan.

## 9. Investigate a spike by metric

If storage rises, look for new uploads, backups, and derivatives. If transformations rise, look for newly requested URL combinations or a release that changed dimensions. If delivery rises, inspect popular pages and large original files. If errors rise, check invalid signatures, missing IDs, and unsupported transformations.

Example incident steps:

```text
1. Identify the metric and time window.
2. Compare the spike with a deployment, campaign, or batch job.
3. Find the high-volume assets or transformation patterns.
4. Confirm whether the activity is expected.
5. Apply a targeted fix and monitor the trend.
```

## 10. Use a simple performance audit

For the top media pages, ask:

- Are image dimensions close to the rendered size?
- Are off-screen images deferred?
- Is the main image loaded promptly?
- Is video delivery progressive or adaptive as appropriate?
- Are duplicate transformations creating avoidable variants?
- Does a cache or CDN policy match the update behavior?
- Are error and usage reports reviewed after releases?

## Exercises with answers

### Exercise 1: Why can many unique transformation URLs matter?

**Answer:** They can produce many distinct derivatives and increase processing or storage activity. Reuse a sensible set of responsive sizes and named profiles.

### Exercise 2: Should every possible video rendition be eagerly created?

**Answer:** No. Eagerly create only outputs with a clear first-play or reliability need. Other outputs can be generated on demand where appropriate.

### Exercise 3: What should you inspect during a storage spike?

**Answer:** Recent uploads, duplicate assets, generated derivatives, and backup retention.

### Exercise 4: Do exact usage units stay the same on every plan?

**Answer:** No. Metrics and calculation rules may vary by plan and can change, so inspect the current account's usage details.

## Coding challenge: select an image profile from the display size

Write a helper that chooses a small, medium, or large width for a product image. Reject invalid input and avoid generating arbitrary dimensions.

### Solution

```js
const widths = {
  small: 320,
  medium: 640,
  large: 1200
};

function productImageUrl(publicId, profile) {
  const width = widths[profile];
  if (!width) throw new Error("Unknown image profile");

  return cloudinary.url(publicId, {
    width,
    crop: "limit",
    fetch_format: "auto",
    quality: "auto"
  });
}
```

This controlled set improves consistency. Compare its image quality and transfer size on real product photos before changing it across the site.

## Chapter recap

- Track storage, transformations, delivery, and special processing.
- Establish a baseline before optimizing.
- Match image size to the display and choose responsive video delivery appropriately.
- Limit eager derivatives and duplicated transformation patterns.
- Review account reports, investigate spikes by metric, and verify plan-specific usage rules.

## References

- [Cloudinary image optimization](https://cloudinary.com/documentation/image_optimization)

# Chapter 043 - Build React Interfaces for Cloudinary Images

URL generation describes an asset and its transformations. The React package adds components and plugins that help render media in a user interface. Use these tools to build accessible image cards, lazy-loaded galleries, responsive layouts, and useful loading states.

## 1. Install and configure the React packages

Install the URL generator and React integration:

```bash
npm install @cloudinary/url-gen @cloudinary/react
```

Create one shared Cloudinary instance using your public cloud name:

```js
// src/cloudinary.js
import { Cloudinary } from "@cloudinary/url-gen";

export const cloudinary = new Cloudinary({
  cloud: { cloudName: "demo" }
});
```

This frontend configuration is for delivery. Do not put an API secret in it.

## 2. Render an image with AdvancedImage

`AdvancedImage` accepts an image builder and renders an image element. It can work with plugins for responsive loading and other behaviors.

```jsx
import { AdvancedImage } from "@cloudinary/react";
import { cloudinary } from "./cloudinary";

export function BrandMark() {
  const image = cloudinary.image("brand/mark");

  return (
    <AdvancedImage
      cldImg={image}
      alt="Acme brand mark"
      width="160"
      height="80"
    />
  );
}
```

Provide alternative text that matches the image's purpose. If it is purely decorative and conveys no information, use an empty alt value.

## 3. Use the lazy-load plugin

Lazy loading delays an off-screen image until it is near the viewport. This can reduce the initial work for a long gallery.

```jsx
import { AdvancedImage, lazyload } from "@cloudinary/react";

function GalleryImage({ image }) {
  return (
    <AdvancedImage
      cldImg={image}
      alt="Red bicycle leaning against a wall"
      width="480"
      height="320"
      plugins={[lazyload()]}
    />
  );
}
```

Keep width and height so the page reserves space before the image loads. Do not lazy-load the main above-the-fold image if it should appear immediately.

## 4. Make a responsive image

The responsive plugin can request a size appropriate for the element's rendered width. You can use a step size or provide candidate widths.

```jsx
import { AdvancedImage, responsive } from "@cloudinary/react";

<AdvancedImage
  cldImg={image}
  alt="A bowl of fresh fruit"
  width="800"
  height="600"
  plugins={[responsive({ steps: [320, 640, 960, 1280] })]}
/>
```

Choose candidate widths based on your layout and expected device sizes. Too many candidates can create unnecessary variants; too few may serve oversized files.

## 5. Combine plugins deliberately

Plugins can be combined for lazy loading, responsive sizing, accessibility, and placeholders. Only add the behaviors your interface needs.

```jsx
import {
  AdvancedImage,
  accessibility,
  lazyload,
  placeholder,
  responsive
} from "@cloudinary/react";

<AdvancedImage
  cldImg={image}
  alt="Blue ceramic mug"
  width="640"
  height="420"
  plugins={[lazyload(), responsive(), accessibility(), placeholder()]}
/>
```

Check plugin behavior with your package version and application rendering mode. For server-rendered pages, responsive images require a dimensioned container and appropriate styling; a placeholder plugin may also be needed to avoid layout changes.

## 6. Build a data-driven gallery

Keep image identifiers and alt descriptions in data, then render one component for each item.

```jsx
const photos = [
  {
    id: "photo-1",
    publicId: "gallery/forest-path",
    alt: "A path through a green forest"
  },
  {
    id: "photo-2",
    publicId: "gallery/blue-mug",
    alt: "A blue ceramic mug on a table"
  }
];

function PhotoGallery() {
  return (
    <div className="photo-grid">
      {photos.map((photo) => (
        <PhotoCard key={photo.id} photo={photo} />
      ))}
    </div>
  );
}
```

Keys should be stable record IDs, not array indexes when the list can change order. The next component can create the image builder from each public ID.

## 7. Compose a reusable card

```jsx
import { AdvancedImage, lazyload, responsive } from "@cloudinary/react";
import { fill } from "@cloudinary/url-gen/actions/resize";
import { cloudinary } from "./cloudinary";

function PhotoCard({ photo }) {
  const image = cloudinary
    .image(photo.publicId)
    .resize(fill().width(720).height(480));

  return (
    <article className="photo-card">
      <AdvancedImage
        cldImg={image}
        alt={photo.alt}
        width="720"
        height="480"
        plugins={[lazyload(), responsive()]}
      />
      <h2>{photo.title}</h2>
    </article>
  );
}
```

In production, ensure each photo object contains a title or render a fallback. Also consider how the crop affects the meaning of the image.

## 8. Add useful loading and error behavior

Network requests can fail. Provide a fallback UI so a broken image does not leave an empty or confusing card. A component can track image load state using its event handlers or an application-level image wrapper, depending on the SDK version.

```jsx
function PlainImageFallback({ src, alt }) {
  return (
    <img
      src={src}
      alt={alt}
      width="320"
      height="240"
      onError={(event) => {
        event.currentTarget.src = "/images/image-unavailable.png";
      }}
    />
  );
}
```

The fallback path above is local to the application. Avoid an error handler that repeatedly sets the same failing URL and causes an infinite loop.

## 9. Keep access control separate from presentation

The React component controls rendering, not authorization. For private assets, the application must obtain an authorized URL through a trusted server flow. Do not assume hiding a component or keeping an ID out of the visible page is sufficient protection.

## Exercises with answers

### Exercise 1: Which image should be lazy-loaded?

In a page with a large hero image and 40 gallery thumbnails, which images are good candidates for lazy loading?

**Answer:** The off-screen gallery thumbnails are good candidates. The main hero image should generally load promptly if it is visible immediately.

### Exercise 2: Why specify dimensions?

**Answer:** Dimensions reserve layout space and reduce content shifting as images load.

### Exercise 3: Should a React component protect a private asset by hiding it?

**Answer:** No. Access must be enforced in delivery and on the server. A hidden component is not an access-control system.

### Exercise 4: Which key should a changing list use?

**Answer:** A stable unique ID from the image record, rather than its current array position.

## Coding challenge: render an accessible responsive gallery

Render a gallery from `photos`. Each item should have a stable key, descriptive alt text, reserved dimensions, and lazy loading.

### Solution

```jsx
import { AdvancedImage, lazyload, responsive } from "@cloudinary/react";
import { cloudinary } from "./cloudinary";

function Gallery({ photos }) {
  return (
    <ul className="gallery">
      {photos.map((photo) => {
        const image = cloudinary.image(photo.publicId);

        return (
          <li key={photo.id}>
            <AdvancedImage
              cldImg={image}
              alt={photo.alt}
              width="480"
              height="320"
              plugins={[lazyload(), responsive()]}
            />
            <p>{photo.caption}</p>
          </li>
        );
      })}
    </ul>
  );
}
```

Validate that `photos` is an array and that each item has a stable `id`, valid public ID, and useful `alt` value before displaying user-managed data.

## Chapter recap

- `AdvancedImage` renders a Cloudinary image builder in React.
- Plugins can provide lazy loading, responsive sizing, placeholders, and accessibility behaviors.
- Provide stable keys, descriptive alt text, and dimensions.
- Add a fallback for failed image requests.
- Presentation components do not replace server-side authorization.

## References

- [Cloudinary React SDK](https://cloudinary.com/documentation/react_integration)

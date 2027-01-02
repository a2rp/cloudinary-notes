# Chapter 055 - Capstone: Build a Responsive Image Gallery

This capstone combines asset IDs, image transformations, accessible text, responsive rendering, and a reusable React interface. The finished gallery shows a set of images in cards, adapts to different screen widths, and provides a useful fallback when an image cannot load.

## 1. Plan the feature

The gallery needs:

- A list of trusted Cloudinary public IDs.
- A descriptive title and alternative text for each image.
- A consistent crop for card images.
- Responsive layout and reserved image dimensions.
- Lazy loading for images below the first row.
- A clear empty state when there are no images.

The gallery displays public images. A private gallery needs a server authorization flow before it returns media URLs.

## 2. Install the packages

```bash
npm install @cloudinary/url-gen @cloudinary/react
```

## 3. Configure the Cloudinary instance

Create `src/cloudinary.js`:

```js
import { Cloudinary } from "@cloudinary/url-gen";

export const cloudinary = new Cloudinary({
  cloud: {
    cloudName: "demo"
  }
});
```

Replace the sample cloud name with the public name for your environment. This file contains no API secret.

## 4. Create sample gallery data

Create `src/galleryData.js`:

```js
export const galleryItems = [
  {
    id: "forest-path",
    publicId: "gallery/forest-path",
    title: "Forest path",
    alt: "A narrow path through a green forest",
    description: "A shaded path surrounded by trees."
  },
  {
    id: "blue-mug",
    publicId: "gallery/blue-mug",
    title: "Blue ceramic mug",
    alt: "A blue ceramic mug beside a notebook",
    description: "A handmade mug photographed on a desk."
  },
  {
    id: "city-lights",
    publicId: "gallery/city-lights",
    title: "City at dusk",
    alt: "City buildings lit at dusk",
    description: "Warm lights appear across the evening skyline."
  }
];
```

Use public IDs that exist in your own product environment. Alternative text should describe the image's purpose, not repeat a filename.

## 5. Build one reusable gallery card

Create `src/GalleryCard.jsx`:

```jsx
import { AdvancedImage, lazyload, responsive } from "@cloudinary/react";
import { fill } from "@cloudinary/url-gen/actions/resize";
import { auto } from "@cloudinary/url-gen/qualifiers/format";
import { auto as autoQuality } from "@cloudinary/url-gen/qualifiers/quality";
import { cloudinary } from "./cloudinary";

export function GalleryCard({ item }) {
  const image = cloudinary
    .image(item.publicId)
    .resize(fill().width(900).height(600))
    .format(auto())
    .quality(autoQuality());

  return (
    <article className="gallery-card">
      <AdvancedImage
        className="gallery-card__image"
        cldImg={image}
        alt={item.alt}
        width="900"
        height="600"
        plugins={[lazyload(), responsive()]}
      />
      <div className="gallery-card__body">
        <h2>{item.title}</h2>
        <p>{item.description}</p>
      </div>
    </article>
  );
}
```

The fill crop creates a consistent card ratio. Review that important subjects remain visible. If a crop removes meaningful content, use a fit strategy or a focal point.

## 6. Build the gallery page

Create `src/Gallery.jsx`:

```jsx
import { galleryItems } from "./galleryData";
import { GalleryCard } from "./GalleryCard";

export function Gallery({ items = galleryItems }) {
  if (items.length === 0) {
    return (
      <main className="gallery-page">
        <h1>Photo gallery</h1>
        <p>No photos have been added yet.</p>
      </main>
    );
  }

  return (
    <main className="gallery-page">
      <header className="gallery-header">
        <p className="gallery-eyebrow">Cloudinary learning project</p>
        <h1>Photo gallery</h1>
        <p>Browse a responsive collection of selected images.</p>
      </header>

      <section className="gallery-grid" aria-label="Photo collection">
        {items.map((item) => (
          <GalleryCard key={item.id} item={item} />
        ))}
      </section>
    </main>
  );
}
```

Using a stable item ID as the React key keeps list updates predictable. The section label gives the image collection a clear name.

## 7. Add responsive styles

Create `src/gallery.css`:

```css
:root {
  color: #192333;
  background: #f4f7fb;
  font-family: system-ui, sans-serif;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
}

.gallery-page {
  width: min(1180px, calc(100% - 32px));
  margin: 0 auto;
  padding: 48px 0 72px;
}

.gallery-header {
  max-width: 680px;
  margin-bottom: 32px;
}

.gallery-header h1 {
  margin: 8px 0;
  font-size: clamp(2rem, 5vw, 3.5rem);
}

.gallery-eyebrow {
  color: #315fbd;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr));
  gap: 20px;
}

.gallery-card {
  overflow: hidden;
  border: 1px solid #dce3ec;
  border-radius: 16px;
  background: #fff;
  box-shadow: 0 8px 24px rgb(24 40 64 / 8%);
}

.gallery-card__image {
  display: block;
  width: 100%;
  aspect-ratio: 3 / 2;
  object-fit: cover;
  background: #dce3ec;
}

.gallery-card__body {
  padding: 16px 18px 20px;
}

.gallery-card__body h2 {
  margin: 0 0 8px;
  font-size: 1.15rem;
}

.gallery-card__body p {
  margin: 0;
  color: #536174;
  line-height: 1.55;
}
```

Import the stylesheet from the application's entry file:

```js
import "./gallery.css";
```

The grid creates as many columns as fit, while the image keeps its 3:2 display shape.

## 8. Add image-error handling

If one asset is missing, the page should still show the other cards. For a straightforward error fallback, use a normal image element with the URL generator. This makes the browser's `onError` event available directly:

```jsx
import { useState } from "react";

function ImageWithFallback({ publicId, alt }) {
  const [failed, setFailed] = useState(false);
  const url = cloudinary.image(publicId).toURL();

  if (failed) {
    return <div role="img" aria-label={alt} className="image-fallback">Image unavailable</div>;
  }

  return (
    <img
      src={url}
      alt={alt}
      width="900"
      height="600"
      onError={() => setFailed(true)}
    />
  );
}
```

Use this component where explicit failure handling matters. It renders a local fallback after one error and does not retry the failing URL in a loop.

## 9. Verify the gallery

Test these cases:

1. All public IDs exist and load.
2. Missing image IDs do not break other cards.
3. The crop preserves the important subject.
4. Narrow screens show one column without horizontal scrolling.
5. Alternative text is meaningful.
6. Images below the first viewport load lazily.
7. The empty state appears when the item list is empty.
8. No API secret is present in the browser bundle.

## Exercises with answers

### Exercise 1: Why store alt text with each item?

**Answer:** Different images communicate different things. Keeping descriptions beside the item data makes the gallery easier to maintain and avoids generic alt text.

### Exercise 2: Why use a stable React key?

**Answer:** It lets React identify each card correctly when items are added, removed, or reordered.

### Exercise 3: What should happen when the gallery is empty?

**Answer:** Show a clear empty state instead of rendering a blank grid.

### Exercise 4: What does responsive plugin loading solve?

**Answer:** It helps request image dimensions suited to the rendered layout and viewport rather than always sending an oversized asset.

## Coding challenge: add a category filter

Add a filter that displays only images whose `category` matches the selected category. Include an `all` option and keep the empty state working.

### Solution

```jsx
import { useMemo, useState } from "react";

function FilterableGallery({ items }) {
  const [category, setCategory] = useState("all");

  const visibleItems = useMemo(() => {
    if (category === "all") return items;
    return items.filter((item) => item.category === category);
  }, [items, category]);

  return (
    <main className="gallery-page">
      <label>
        Category
        <select value={category} onChange={(event) => setCategory(event.target.value)}>
          <option value="all">All photos</option>
          <option value="nature">Nature</option>
          <option value="objects">Objects</option>
        </select>
      </label>

      {visibleItems.length === 0 ? (
        <p>No photos match this category.</p>
      ) : (
        <section className="gallery-grid" aria-label="Filtered photo collection">
          {visibleItems.map((item) => (
            <GalleryCard key={item.id} item={item} />
          ))}
        </section>
      )}
    </main>
  );
}
```

Add a `category` string to each gallery item. In a larger interface, include keyboard focus styling and explain the filter to assistive technology.

## Chapter recap

- A gallery combines trusted asset data, URL generation, React components, and responsive CSS.
- Use descriptive alt text, stable keys, reserved dimensions, and lazy loading for off-screen images.
- Handle missing assets and empty collections clearly.
- Review crop quality across real images and screen sizes.
- Keep private delivery authorization on the server.

## References

- [Cloudinary responsive images](https://cloudinary.com/documentation/responsive_html)

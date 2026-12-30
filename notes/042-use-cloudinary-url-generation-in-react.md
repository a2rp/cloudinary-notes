# Chapter 042 - Use Cloudinary URL Generation in React

React applications can use Cloudinary's JavaScript URL generation package to build delivery URLs with transformations. The URL generator does not upload a file by itself. It describes which asset to deliver and how that asset should be transformed.

This chapter focuses on creating a URL in a React application. The next chapter focuses on React rendering components and UI patterns.

## 1. Install the URL generation package

In an existing React project, install the URL generation package:

```bash
npm install @cloudinary/url-gen
```

Use the version that fits your project and lockfile. The package creates URLs; it does not need your API secret for ordinary public delivery URL generation.

## 2. Configure a Cloudinary instance

The cloud name identifies the product environment used to deliver assets. It is safe to use as part of frontend URL generation.

```js
import { Cloudinary } from "@cloudinary/url-gen";

const cloudinary = new Cloudinary({
  cloud: {
    cloudName: "demo"
  }
});
```

In a real project, replace `demo` with the public cloud name for the correct environment. Never configure the API secret in this frontend module.

## 3. Create an image URL

An image is addressed by its public ID. The URL builder converts that ID and any selected transformation into a delivery URL.

```js
const productImage = cloudinary.image("products/mug-blue");
const imageUrl = productImage.toURL();

console.log(imageUrl);
```

If the asset is not in the `upload` delivery type or uses another resource type, configure the appropriate delivery options. Public ID alone may not describe every special delivery case.

## 4. Add a resize and crop transformation

Import only the actions that the component uses. For a fixed card size, a fill crop makes the result fit both dimensions and crop excess content.

```js
import { fill } from "@cloudinary/url-gen/actions/resize";

const cardImage = cloudinary
  .image("products/mug-blue")
  .resize(fill().width(640).height(420));

const cardUrl = cardImage.toURL();
```

Choose crop behavior based on the design. A fill crop may cut off part of an image. For diagrams or products that must remain fully visible, use a fit or pad style instead.

## 5. Request automatic format and quality

The URL generator can express automatic delivery choices. The browser and delivery service can then choose suitable output based on support and content.

```js
import { auto } from "@cloudinary/url-gen/qualifiers/format";
import { auto as autoQuality } from "@cloudinary/url-gen/qualifiers/quality";

const optimizedImage = cloudinary
  .image("products/mug-blue")
  .format(auto())
  .quality(autoQuality());

const optimizedUrl = optimizedImage.toURL();
```

Test output quality on real content. Fine text, transparency, and brand colors may need specific choices or visual review.

## 6. Use a URL in a React component

The resulting URL can be passed to a normal image element:

```jsx
function ProductPhoto() {
  const image = cloudinary
    .image("products/mug-blue")
    .resize(fill().width(640).height(420))
    .format(auto())
    .quality(autoQuality());

  return (
    <img
      src={image.toURL()}
      alt="Blue ceramic mug"
      width="640"
      height="420"
    />
  );
}
```

The `alt` text describes the image's purpose for users who cannot see it. The width and height attributes reserve space and reduce layout movement while the image loads.

## 7. Build a reusable URL helper

Keep transformation rules in one helper when several components need the same style.

```js
export function productCardUrl(publicId) {
  return cloudinary
    .image(publicId)
    .resize(fill().width(640).height(420))
    .format(auto())
    .quality(autoQuality())
    .toURL();
}
```

Then components can focus on layout:

```jsx
function ProductCard({ product }) {
  return (
    <article>
      <img
        src={productCardUrl(product.imagePublicId)}
        alt={product.imageAlt}
        width="640"
        height="420"
      />
      <h2>{product.name}</h2>
    </article>
  );
}
```

Use trusted values for public IDs. If a public ID comes from a user-controlled source, validate it and do not use it to bypass the application's access checks.

## 8. Choose a loading strategy

For an image visible immediately at the top of a page, use normal loading so it can be discovered promptly. For off-screen images, native lazy loading is often useful:

```jsx
<img
  src={productCardUrl(product.imagePublicId)}
  alt={product.imageAlt}
  width="640"
  height="420"
  loading="lazy"
/>
```

Do not lazy-load the main image that determines the initial visible content if doing so delays the page's main visual.

## 9. Avoid rebuilding unnecessary configuration

Create the Cloudinary instance once in a shared module. Create a new image transformation when the asset or transformation inputs change. For expensive derived data in a component, `useMemo` can make the dependency relationship explicit.

```jsx
import { useMemo } from "react";

function ProductPhoto({ publicId }) {
  const imageUrl = useMemo(() => {
    return cloudinary
      .image(publicId)
      .resize(fill().width(640).height(420))
      .format(auto())
      .quality(autoQuality())
      .toURL();
  }, [publicId]);

  return <img src={imageUrl} alt="Product" width="640" height="420" />;
}
```

For very simple code, ordinary calculation is fine. Use memoization when it helps readability or avoids repeated work in a large component tree.

## Exercises with answers

### Exercise 1: What does the URL generator do?

Does `cloudinary.image("products/mug-blue")` upload a local image?

**Answer:** No. It creates a delivery asset builder. Uploading is a separate operation.

### Exercise 2: Which value is safe for frontend configuration?

Should the React app contain the cloud name or the API secret?

**Answer:** The cloud name can be used for frontend delivery configuration. The API secret must never be included in frontend code.

### Exercise 3: Why specify image dimensions?

**Answer:** Dimensions reserve layout space and can reduce page movement while the image loads.

### Exercise 4: When is a fill crop a poor choice?

**Answer:** When cropping could remove important content, such as a complete product, chart, document, or logo. Use a fitting strategy that preserves the whole image.

## Coding challenge: create a reusable avatar URL

Write a function that generates a square 160 by 160 automatic-format avatar URL from an avatar public ID.

### Solution

```js
import { Cloudinary } from "@cloudinary/url-gen";
import { fill } from "@cloudinary/url-gen/actions/resize";
import { auto } from "@cloudinary/url-gen/qualifiers/format";

const cloudinary = new Cloudinary({
  cloud: { cloudName: "demo" }
});

function avatarUrl(publicId) {
  return cloudinary
    .image(publicId)
    .resize(fill().width(160).height(160))
    .format(auto())
    .toURL();
}
```

The caller should provide a valid image public ID. Add an accessible text description when rendering the resulting URL in an image element.

## Chapter recap

- `@cloudinary/url-gen` builds delivery URLs and transformations; it does not upload files.
- Use the cloud name for frontend delivery configuration and keep secrets server-side.
- Reuse transformation helpers for consistent visual output.
- Add useful alternative text and dimensions to rendered images.
- Choose lazy loading and crop behavior based on the image's role and content.

## References

- [Cloudinary React SDK](https://cloudinary.com/documentation/react_integration)

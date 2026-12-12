# Chapter 021 - Build and Deliver Asset URLs

## What a delivery URL does

A delivery URL tells the media service which asset a page needs and how that asset should be returned. It usually identifies an environment, resource type, delivery type, optional transformations, and public ID. The browser can use the generated address as an image source or video source.

Use an SDK URL builder when possible. It reduces string-concatenation mistakes and can provide typed helpers for transformations. Do not add a private API secret to a delivery URL.

## Install the frontend URL-generation package

A frontend project that builds delivery URLs can install the URL-generation package:

```bash
npm install @cloudinary/url-gen
```

This package is for generating delivery URLs and transformations. It is different from the Node SDK used for uploads and administration. A frontend bundle may include the cloud name and public IDs, but it must never contain the API secret.

## Configure the Cloudinary instance

```js
import { Cloudinary } from "@cloudinary/url-gen";

const cloudinary = new Cloudinary({
  cloud: {
    cloudName: "your_cloud_name",
  },
});
```

The cloud name identifies the environment. Load it from ordinary application configuration or pass it from your build setup. It is not the API secret.

## Generate a basic image delivery URL

```js
const image = cloudinary.image("products/blue-backpack/main");
const deliveryAddress = image.toURL();

console.log(deliveryAddress);
```

The `toURL()` method returns a delivery address. Do not manually put a provider address in your notes or application if the SDK can build it from the cloud configuration and asset ID.

## Request a thumbnail version

A product list needs a square image. Use a resize action that fills the dimensions while preserving the image's proportions. The crop may remove some edges, so choose a focal point or crop mode appropriate to the content.

```js
import { fill } from "@cloudinary/url-gen/actions/resize";

const thumbnail = cloudinary
  .image("products/blue-backpack/main")
  .resize(fill().width(320).height(320));

const thumbnailAddress = thumbnail.toURL();
```

A detail page can request a different result from the same original:

```js
import { limitFit } from "@cloudinary/url-gen/actions/resize";

const detailImage = cloudinary
  .image("products/blue-backpack/main")
  .resize(limitFit().width(1200).height(900));
```

Check the resize action supported by your installed package version. If an action name differs, use the equivalent mode for your desired behavior.

## Render the generated address

```js
function ProductPhoto({ cloudinary, product }) {
  const src = cloudinary
    .image(product.imagePublicId)
    .resize(fill().width(320).height(320))
    .toURL();

  return (
    <img
      src={src}
      alt={product.imageAlt}
      width="320"
      height="320"
      loading="lazy"
    />
  );
}
```

The `alt` value describes the image's purpose. If the image is decorative and the surrounding text already conveys the same information, use an empty alt value. Width and height help the browser reserve space before the image loads.

## Build one original into several sizes

```js
function productImageSources(cloudinary, publicId) {
  return {
    card: cloudinary.image(publicId)
      .resize(fill().width(320).height(320))
      .toURL(),
    detail: cloudinary.image(publicId)
      .resize(limitFit().width(1200).height(900))
      .toURL(),
  };
}
```

You can choose the appropriate variant based on the page. A later chapter covers browser-responsive source selection in more detail.

## Delivery URL safety

Treat a public ID as data. Prefer known IDs loaded from your application database, and use SDK encoding instead of joining untrusted strings into an address. Do not allow users to submit arbitrary transformations if the account has transformation restrictions. For sensitive assets, use an access-controlled delivery design rather than a public URL.

## Exercise 1: Pick a transformation size

A card is 280 pixels wide and square. A product details area is at most 1000 pixels wide and should keep its source proportions. What two variants could you request?

### Answer

Request a square fill crop around 280 by 280 for the card. Request a proportional limit-fit version with a maximum width of 1000 for the detail view. Avoid enlarging a small source unnecessarily.

## Exercise 2: Find the accessibility problem

This code displays a product image with `alt="image"`. Why is this weak?

### Answer

It does not describe the image or its role. Use meaningful text such as `Blue canvas backpack, front view`, or an empty alt value when the image is decorative and redundant.

## Exercise 3: Decide what belongs in the browser

Which values are reasonable in client-side URL generation: cloud name, public ID, API secret?

### Answer

The cloud name and a public ID may be used to generate a delivery URL. The API secret must remain on the server and must not be included in frontend code.

## Coding challenge: generate a consistent card image

Write a helper that returns a generated thumbnail address and useful display dimensions. Reject an empty public ID.

### Solution

```js
import { fill } from "@cloudinary/url-gen/actions/resize";

function createCardImage(cloudinary, publicId) {
  if (typeof publicId !== "string" || !publicId.trim()) {
    throw new Error("A public ID is required");
  }

  const src = cloudinary
    .image(publicId)
    .resize(fill().width(320).height(320))
    .toURL();

  return { src, width: 320, height: 320 };
}

const cardImage = createCardImage(cloudinary, "products/mug/main");
```

The component can use `src`, `width`, and `height`, while the caller provides meaningful alt text based on the product record.

## Key takeaways

- A delivery URL identifies an asset and any requested transformation.
- Use the URL-generation SDK to create delivery addresses.
- One original can serve multiple page sizes.
- Add meaningful alternative text and dimensions to rendered images.
- Keep private secrets out of browser code and protect sensitive assets with access rules.

## References

- [Cloudinary image and video URLs](https://cloudinary.com/documentation/image_transformations)

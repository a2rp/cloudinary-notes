# Chapter 038 - Restrict Transformations and Protect Delivery

Cloudinary can transform media as part of delivery. A transformation might resize an image, crop it, change its format, or create a video thumbnail. Transformations are convenient, but a system should decide which transformations users may request and which assets may be delivered.

## 1. Why control transformations?

Unrestricted transformations can create operational and security concerns:

- A client may request many unique variants and increase processing or storage use.
- An overly broad endpoint may reveal assets that should be private.
- A custom overlay or transformation may produce output the product did not intend.
- Untrusted transformation values may be malformed or create surprising output.

Use a server-generated allowlist for important application flows. Do not let a browser submit an arbitrary transformation string unless that is an intentional product feature with appropriate limits.

## 2. Build transformations from fixed choices

Map a friendly size choice to a known transformation rather than passing raw values through from the client.

```js
const imageSizes = {
  thumbnail: { width: 160, height: 160, crop: "fill" },
  card: { width: 640, height: 420, crop: "fill" },
  hero: { width: 1440, height: 720, crop: "fill" }
};

function getImageSize(name) {
  const options = imageSizes[name];
  if (!options) throw new Error("Unsupported image size");
  return options;
}
```

The server or trusted rendering layer then uses the selected options to create a delivery URL with the SDK. The client can choose `card`, but it cannot inject arbitrary dimensions or effects.

## 3. Validate dimensions and quality values

If custom dimensions are a genuine feature, impose numeric bounds and integer checks.

```js
function validateWidth(value) {
  const width = Number(value);
  if (!Number.isInteger(width) || width < 64 || width > 1600) {
    throw new Error("Width is outside the allowed range");
  }
  return width;
}
```

Validate each user-controlled option. A valid width does not make an arbitrary crop mode or overlay safe. Prefer a complete allowlist of supported operations.

## 4. Reuse named transformations

Named transformations let a team define a transformation once and reuse it across code. They improve consistency and reduce repeated transformation strings. Define and manage them deliberately, and restrict which names application features may use.

Example application-level mapping:

```js
const namedProfiles = {
  productCard: "product_card_v1",
  authorAvatar: "author_avatar_v2"
};

function getProfile(name) {
  if (!Object.hasOwn(namedProfiles, name)) {
    throw new Error("Unknown transformation profile");
  }
  return namedProfiles[name];
}
```

The mapping prevents a caller from choosing an arbitrary named transformation. Verify the actual named transformations and account restrictions in your Cloudinary setup.

## 5. Use strict transformation settings where appropriate

Account settings can restrict delivery to transformations that have been allowed or generated in advance. This is useful when a project needs predictable output and controlled transformation generation. Exact settings and behavior depend on the account and delivery type.

Before enabling restrictions:

1. Inventory every transformation used by the application.
2. Decide which should be eager, named, or otherwise permitted.
3. Test every important page and responsive layout.
4. Confirm errors are visible during development.
5. Roll out the restriction after validating production paths.

An incomplete allowlist can make legitimate images disappear. Prepare a rollback plan for configuration changes.

## 6. Protect delivery independently

Transformation restrictions do not replace access control. A restricted transformation on a public asset can still leave the original or another delivery path available. Use the appropriate delivery type and server authorization for private content.

Similarly, signed delivery does not automatically make an unsafe transformation desirable. Apply both access rules and transformation rules where the content requires them.

## 7. Avoid leaking secrets through URL generation

Normal delivery URL generation can often happen in a client library with public settings, but any signing operation that requires a secret must happen on the server. Never bundle API secrets in front-end code. Return only the signed or authorized value required by the page.

## Exercises with answers

### Exercise 1: Should the browser send a full transformation string?

An image component sends `w_900,h_900,c_fill,e_blur` directly from user input. Is this a good default?

**Answer:** No. Define named choices or validate every option. The browser should request an approved profile such as `thumbnail` or `card`.

### Exercise 2: Do transformation restrictions make an asset private?

**Answer:** No. Transformation controls limit output options. Use delivery access controls for private content.

### Exercise 3: What should happen before enabling strict transformation rules?

**Answer:** Inventory existing URL variants, build an allowlist, test all pages, and plan a rollback for missing variants.

### Exercise 4: Where should a secret-based signature be generated?

**Answer:** On the trusted server. Never expose the signing secret in browser code.

## Coding challenge: permit two image profiles

Create a helper that maps a request to either `thumbnail` or `card`, rejecting all other profile names.

### Solution

```js
const profiles = {
  thumbnail: { width: 160, height: 160, crop: "fill" },
  card: { width: 640, height: 420, crop: "fill" }
};

function resolveProfile(requestedProfile) {
  const profile = profiles[requestedProfile];
  if (!profile) {
    throw new Error("Unsupported image profile");
  }
  return { ...profile };
}
```

The component should use the returned options with a trusted URL builder. For private assets, perform authorization and any secret-based signing on the server as well.

## Chapter recap

- Transformation capabilities should match the application's actual needs.
- Fixed profiles and allowlists are safer than arbitrary client-supplied operations.
- Strict transformation settings require careful inventory and testing.
- Transformation controls and access controls solve different problems.
- Signing secrets must remain server-side.

## References

- [Cloudinary security](https://cloudinary.com/documentation/security)

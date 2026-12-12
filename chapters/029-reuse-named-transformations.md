# Chapter 029 - Reuse Named Transformations

## What a named transformation does

A named transformation is a reusable set of transformation instructions defined in the Cloudinary environment. Instead of repeating a long resize, crop, and effect sequence in many parts of an application, code can refer to a short transformation name.

A team might define these recipes:

- `product_card`: fixed product-card crop and dimensions.
- `article_cover`: wide crop for article headers.
- `avatar_small`: square face-focused profile image.

The exact names are chosen by your team. The definitions live in account configuration, so update and test them with a release process.

## Why use a named transformation

- Keep common visual rules consistent.
- Reduce duplication across application code.
- Restrict delivery to approved transformation recipes when account settings support it.
- Make a design change easier to manage.
- Give designers and developers a shared vocabulary for image variants.

A named transformation is useful when a transformation is reused. For a one-off experiment, a local SDK action may be clearer.

## Create and use a named recipe

A typical workflow is:

1. Choose the required dimensions and crop behavior.
2. Create the named transformation in the environment's settings.
3. Test it with representative source images.
4. Use its name in the delivery builder.
5. Document where the transformation is used.
6. Change it carefully because existing pages may depend on the result.

A conceptual SDK example:

```js
const cardImage = cloudinary
  .image("products/mug/main")
  .addTransformation("t_product_card");

const address = cardImage.toURL();
```

The transformation name must match the definition configured for the same environment. Verify the exact builder syntax for the SDK version used in the project.

## Keep application presets in one place

```js
const namedImageTransforms = {
  productCard: "t_product_card",
  articleCover: "t_article_cover",
  avatar: "t_avatar_small",
};

function getNamedTransform(name) {
  const value = namedImageTransforms[name];
  if (!value) throw new Error("Unknown named transformation");
  return value;
}
```

This map prevents a typo from appearing in many components and limits the choices made by application code.

## Version and rollout considerations

Changing the definition behind a name may change every delivery that uses it. Review the effect with several assets before updating a production definition. If a change must roll out gradually, use a new name such as `product_card_v2`, update selected pages, then remove the old version after it is no longer referenced.

A transformation name is not an access-control credential. If assets are sensitive, configure authenticated delivery and application permissions separately.

## Exercise 1: Decide whether to name it

1. A square avatar transformation is used in five application screens.
2. A one-time debug crop is used to inspect an asset.
3. A wide article banner transformation is shared across two projects.

### Answer

1. A named transformation is useful because the recipe is reused.
2. A one-off SDK transformation may be simpler.
3. A named transformation can help maintain consistency, provided both projects use compatible environment configuration and are coordinated when the definition changes.

## Exercise 2: Manage a breaking style change

The existing `product_card` crop will change in a way that may cut off some products. What is a safe rollout?

### Answer

Test a new transformation name with representative product images. Roll it out to a small part of the application, compare results, and switch more screens after approval. Keep the old name until no pages need it.

## Exercise 3: Separate transformation and privacy

Does using a named transformation make a private document private?

### Answer

No. A named transformation only defines how media is transformed. Access control must be configured separately, and the application must verify that the user is authorized.

## Coding challenge: restrict variants to known names

Create a helper that applies one of three named transformations and rejects all other values.

### Solution

```js
const allowedVariants = new Set([
  "t_product_card",
  "t_article_cover",
  "t_avatar_small",
]);

function imageWithNamedVariant(cloudinary, publicId, variant) {
  if (!allowedVariants.has(variant)) {
    throw new Error("Variant is not allowed");
  }

  return cloudinary
    .image(publicId)
    .addTransformation(variant)
    .toURL();
}

const cardAddress = imageWithNamedVariant(
  cloudinary,
  "products/mug/main",
  "t_product_card",
);
```

An even safer application API can accept an internal option such as `"card"` and map that value to the transformation name, rather than accepting the transformation name from a request.

## Key takeaways

- Named transformations are reusable transformation recipes.
- Use them for repeated visual patterns and keep definitions versioned carefully.
- Test a definition against varied assets before changing a production name.
- A transformation name does not provide privacy or user authorization.
- Map application choices to a small allowlist of approved recipes.

## References

- [Cloudinary named transformations](https://cloudinary.com/documentation/named_transformations)

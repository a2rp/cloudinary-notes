# Chapter 054 - Test and Release a Cloudinary Integration

Testing an integration means checking more than whether a URL can load once. Verify the application rules, upload behavior, access controls, transformations, and failure paths before releasing changes to real users.

## 1. Separate tests by risk and cost

Use several layers:

- **Unit tests:** Validate your own mapping, naming, transformation choices, and authorization logic without network requests.
- **Integration tests:** Make a small number of requests to a non-production product environment.
- **Visual checks:** Inspect representative images, crops, video playback, and responsive layouts.
- **Release smoke tests:** Confirm the deployed environment can upload or deliver a known test asset as intended.

Do not run a full live upload in every unit test. Keep tests predictable and clean up test assets.

## 2. Test your transformation choices

Keep transformation rules in a helper that can be tested without rendering the whole application.

```js
export function imageProfile(name) {
  const profiles = {
    card: { width: 640, height: 420, crop: "fill" },
    avatar: { width: 160, height: 160, crop: "fill" }
  };

  const profile = profiles[name];
  if (!profile) throw new Error("Unknown image profile");
  return profile;
}
```

Using Node's built-in test runner:

```js
import test from "node:test";
import assert from "node:assert/strict";
import { imageProfile } from "./imageProfile.js";

test("card profile uses the expected dimensions", () => {
  assert.deepEqual(imageProfile("card"), {
    width: 640,
    height: 420,
    crop: "fill"
  });
});

test("unknown profiles are rejected", () => {
  assert.throws(() => imageProfile("giant"), /Unknown image profile/);
});
```

These tests verify your application policy. They do not prove that every transformed asset looks correct, so also inspect actual output.

## 3. Test authorization logic

Write tests for allowed and denied users. A protected media route should reject unauthorized requests before creating a signed delivery value or calling an administrative API.

```js
test("a user cannot access another user's document", async () => {
  const result = await authorizeDocument({ id: "user-a" }, {
    ownerId: "user-b"
  });

  assert.equal(result.allowed, false);
});
```

Test not-found behavior carefully. Some applications return the same response for absent and unauthorized records to avoid revealing whether private content exists.

## 4. Use a dedicated test environment

Keep test and production credentials separate. Upload test assets only to the test product environment, use a recognizable test folder, and do not put production API secrets in local test files.

Example test identifier:

```js
const testPublicId = `test-runs/${process.env.TEST_RUN_ID}/sample`;
```

Generate a unique identifier per run so parallel tests do not overwrite one another.

## 5. Write a small integration test

An integration test can upload a tiny fixture, check the result, and remove the asset afterward. Guard it so it runs only when the test environment is explicitly configured.

```js
test("test environment can upload a small fixture", async (t) => {
  if (process.env.RUN_MEDIA_INTEGRATION_TESTS !== "true") {
    t.skip("Integration test is not enabled");
  }

  const publicId = `test-runs/${crypto.randomUUID()}/tiny-image`;
  const result = await cloudinary.uploader.upload("./fixtures/tiny.jpg", {
    resource_type: "image",
    public_id: publicId,
    overwrite: false
  });

  assert.equal(result.public_id, publicId);
  assert.equal(result.resource_type, "image");

  await cloudinary.uploader.destroy(publicId, {
    resource_type: "image",
    invalidate: true
  });
});
```

In production-grade tests, place cleanup in a `finally` block so it runs even when an assertion fails. Do not enable the integration flag against production credentials.

## 6. Test failures, not only success

Include cases for:

- Invalid or missing upload fields.
- Unsupported formats and oversized files.
- Stale or mismatched signatures.
- Missing assets and wrong resource types.
- Unauthorized deletion or private delivery.
- Moderation pending, rejected, and approved states.
- Network timeouts and rate limits.

Your interface should show a useful message and your server should log safe diagnostic details.

## 7. Review visual and accessibility behavior

Inspect the actual image on mobile and desktop layouts. Confirm that a crop preserves important content, alternative text is useful, video captions are available, and keyboard controls work. Test slow network behavior and failed images.

Automated checks can catch missing alt attributes and layout issues, but a person should review meaning and visual crop quality.

## 8. Release through stages

Use a predictable release sequence:

1. Run unit tests and static checks.
2. Run integration tests in a non-production environment.
3. Review visual output and access-control cases.
4. Deploy to a small internal or staged audience.
5. Run smoke tests and check error and usage reports.
6. Expand rollout after the checks pass.

Keep configuration changes and code changes traceable so the team can identify which change caused a failure.

## 9. Prepare rollback and cleanup

Before release, identify how to disable the new route, restore a previous transformation profile, or switch back to old media records. Keep a list of test assets and clean them up on schedule.

Do not delete old assets or source copies until the new integration has passed acceptance checks and the retention plan allows cleanup.

## Exercises with answers

### Exercise 1: Should unit tests upload real files?

**Answer:** Usually no. Unit tests should test application logic without external network calls. Use a small, explicitly enabled integration suite for real uploads.

### Exercise 2: Where should integration tests run?

**Answer:** Against a dedicated non-production product environment with separate credentials and test-only assets.

### Exercise 3: What should happen when an integration assertion fails after upload?

**Answer:** Cleanup should still run, ideally in a `finally` block or test teardown, so temporary assets do not accumulate.

### Exercise 4: Why test unauthorized requests?

**Answer:** A successful delivery test proves usability, while a denied-user test proves the access policy is enforced.

## Coding challenge: create a test-safe integration guard

Write a function that refuses to run a media integration test unless an explicit flag is set and the environment is labeled `test`.

### Solution

```js
function assertMediaTestEnvironment(env) {
  if (env.RUN_MEDIA_INTEGRATION_TESTS !== "true") {
    throw new Error("Set the integration test flag to continue");
  }

  if (env.APP_ENV !== "test") {
    throw new Error("Media integration tests must use the test environment");
  }
}
```

Call this guard before any upload or delete request. Use separate test credentials so a mistaken flag cannot target production assets.

## Chapter recap

- Unit tests check application rules; integration tests check actual service behavior.
- Use a dedicated test environment and unique test asset IDs.
- Test denial cases, failures, visual output, and accessibility.
- Clean up test assets even when assertions fail.
- Release in stages with a rollback and monitoring plan.

## References

- [Cloudinary Node.js integration](https://cloudinary.com/documentation/node_integration)

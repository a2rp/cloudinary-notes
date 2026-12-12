# Chapter 009 - Understand the Upload Workflow

## What happens during an upload

An upload transfers bytes from a source to a Cloudinary environment. The source might be a server file, a browser-selected file, a mobile app, or an existing remote asset. A successful upload returns details about the asset. The application should store the returned identifier and any metadata needed for future use.

A beginner-friendly workflow looks like this:

1. The user chooses a file.
2. The client gives immediate feedback about obvious problems, such as an empty selection.
3. The application server checks the signed-in user and its upload policy.
4. The file is sent with the correct resource type and upload configuration.
5. The service processes the request and returns the asset details.
6. The application validates the response and saves a reference in its database.
7. The interface displays success or a useful error.

## Server-side and browser uploads

### Server-side upload

The browser sends the file to your application. Your server validates it and sends it to Cloudinary. This gives the application a central place to enforce authorization, file size rules, and business logic. It may use more server bandwidth because the file passes through your server.

```text
Browser -> Application server -> Cloudinary
```

### Direct browser upload

The browser sends the file directly to Cloudinary. This can reduce the amount of data passing through your server. It still needs safe authorization. A signed flow can ask the server for a limited signature, or an unsigned flow can use a carefully restricted preset.

```text
Browser -> Cloudinary
      \-> Application server checks policy or provides signature
```

Never send the API secret to the browser. The browser can receive a limited signature from the server, but it must not calculate a signature using the private secret.

## Model upload states

The interface should tell the user what is happening. Common states are:

```text
idle -> selected -> uploading -> succeeded
                         \-> failed
```

A user may cancel or retry. Your state model should prevent a second submission from creating accidental duplicate assets.

```js
const state = {
  status: "uploading", // idle, selected, uploading, succeeded, failed
  progress: 42,
  errorMessage: null,
};
```

The progress number should only be shown if the chosen transport can report progress. Do not invent progress by running a timer. A clear "Uploading" state is better than inaccurate feedback.

## Validate at more than one layer

Browser checks help the user correct simple mistakes quickly. Server checks enforce application policy. Upload presets can add service-level restrictions. These layers work together.

For a profile photo, rules might include:

- The user must be signed in.
- The file must be within a configured byte limit.
- The expected file type must be allowed.
- The upload must use an approved naming and access policy.
- The saved asset must be associated with the current user's ID.

A browser can say "Choose an image under 5 MB," but the server and the upload configuration must also enforce the limit.

## Handle the upload response carefully

A successful response can contain many fields. Validate the fields needed for your application before saving them.

```js
function getSavedImageReference(result) {
  if (!result || typeof result.public_id !== "string") {
    throw new Error("The upload did not return an asset ID");
  }

  if (result.resource_type !== "image") {
    throw new Error("Expected an image asset");
  }

  return {
    publicId: result.public_id,
    resourceType: result.resource_type,
    format: result.format,
  };
}
```

Do not save a browser-supplied public ID as proof that an upload succeeded. Use the server's verified upload response or a verified notification.

## Think about retries and duplicate uploads

Network failures can happen after the file reached the service but before the browser received the response. Retrying may create a duplicate unless the upload uses a deliberate ID and overwrite policy. For unique items, use an application record or idempotency design to associate one upload attempt with one asset. For a replaceable avatar, a stable ID can be appropriate if overwriting is intentional.

A failed response should not cause your database to claim that an asset exists. A successful upload followed by a failed database write can leave an orphaned asset. Decide whether your application will retry the database operation, remove the orphan, or reconcile it later.

## Exercise 1: Put the workflow in order

Arrange these actions: validate the returned asset ID, ask the user to select a file, save the asset reference, enforce server rules, send the upload.

### Answer

1. Ask the user to select a file.
2. Enforce server rules.
3. Send the upload.
4. Validate the returned asset ID.
5. Save the asset reference.

## Exercise 2: Choose where to validate

For each rule, choose browser, server, or both.

1. Show an immediate message when no file is selected.
2. Require the user to be signed in.
3. Enforce the maximum allowed file size.
4. Display upload progress.

### Answer

1. Browser.
2. Server.
3. Both. Browser feedback helps, while server and upload policy enforcement are necessary.
4. Browser, if the upload transport reports actual progress.

## Exercise 3: Handle an ambiguous retry

The browser times out during upload and does not know whether Cloudinary stored the file. What should the application avoid, and what should it do next?

### Answer

It should avoid blindly creating another asset with a new ID. It should check the status through a server-side record, verified result, or reconciliation process. If the application retries, use a deliberate ID and overwrite policy so the result is predictable.

## Coding challenge: model upload state transitions

Write a small reducer that starts an upload, records success, or reports failure. Invalid actions should keep the current state.

### Solution

```js
function uploadReducer(state, action) {
  switch (action.type) {
    case "start":
      return { status: "uploading", progress: 0, error: null, asset: null };
    case "progress":
      if (state.status !== "uploading") return state;
      return {
        ...state,
        progress: Math.max(0, Math.min(100, action.progress)),
      };
    case "success":
      if (!action.asset?.publicId) {
        return { ...state, status: "failed", error: "Missing asset ID" };
      }
      return { status: "succeeded", progress: 100, error: null, asset: action.asset };
    case "failure":
      return {
        status: "failed",
        progress: 0,
        error: action.message || "Upload failed",
        asset: null,
      };
    default:
      return state;
  }
}

const initialState = {
  status: "idle",
  progress: 0,
  error: null,
  asset: null,
};

const uploading = uploadReducer(initialState, { type: "start" });
const complete = uploadReducer(uploading, {
  type: "success",
  asset: { publicId: "profiles/user-42/avatar" },
});
```

The reducer centralizes allowed state changes. A UI can render a progress indicator while `status` is `uploading`, a success message after `succeeded`, and a retry action after `failed`.

## Key takeaways

- Choose server-side or direct browser upload based on authorization, bandwidth, and product needs.
- Validate user input on both client and server where appropriate.
- Keep private credentials on the server.
- Use explicit upload states and show accurate progress.
- Design retries, duplicates, and database failures deliberately.

## References

- [Cloudinary upload API](https://cloudinary.com/documentation/image_upload_api_reference)

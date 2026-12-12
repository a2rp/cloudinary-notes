# Chapter 015 - Build an Upload Flow with the Upload Widget

## What the upload widget provides

The Upload Widget is a browser interface for selecting and uploading media. It can provide file selection sources, upload feedback, and result callbacks so an application does not need to build every interaction from scratch.

The widget does not decide whether your application should trust a user. You still configure a restricted preset or use a server-generated signature, validate returned data, and associate the verified asset with the correct application record.

## Load the widget in your application

The widget is provided by a browser-side script. Add it using the package or script-loading method supported by your project, then initialize it after it is available. Do not copy an outdated script address from an example. The required script version and loading method can change.

In the following code, `cloudinary` is the browser global provided by the widget script:

```js
const widget = cloudinary.createUploadWidget(
  {
    cloudName: "your_cloud_name",
    uploadPreset: "public-feedback-images",
    sources: ["local", "camera"],
    multiple: false,
    resourceType: "image",
    clientAllowedFormats: ["jpg", "jpeg", "png", "webp"],
    maxFileSize: 4_000_000,
  },
  (error, result) => {
    if (error) {
      console.error("Widget error:", error.message);
      return;
    }

    if (result?.event === "success") {
      const asset = result.info;
      console.log("Uploaded asset:", asset.public_id);
    }
  },
);
```

This example uses an unsigned preset for a low-risk learning flow. The preset must be restricted to the purpose. For account-specific authorization, use the widget's supported signature callback so your server authorizes each upload. Never pass the API secret to the widget.

## Open the widget from a button

```js
const chooseButton = document.querySelector("#choose-image");

chooseButton.addEventListener("click", () => {
  widget.open();
});
```

A real page should also provide a visible label, keyboard-accessible button, loading state, and a useful error message. Keep the widget instance available so your application can open or close it as needed.

## Use a signature callback for protected uploads

For a signed flow, configure the widget to request a signature from an authenticated server endpoint. The callback interface can vary by widget version. The important responsibilities are:

- The server verifies the signed-in user.
- The server creates a timestamp and signs only allowlisted parameters.
- The server returns the signature and timestamp through the widget's expected callback format.
- The API secret never leaves server code.
- The widget sends only the parameters that the server authorized.

Conceptual callback pattern:

```js
async function requestWidgetSignature(parametersToSign) {
  const response = await fetch("/api/media/widget-signature", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ purpose: "support-image", parametersToSign }),
  });

  if (!response.ok) {
    throw new Error("Upload authorization was denied");
  }
  return response.json();
}
```

The server must not blindly sign `parametersToSign` just because the widget sent them. It should compare the purpose to a known policy and construct a safe parameter set itself.

## Handle events intentionally

The callback may report several event types, such as opening, closing, upload progress, or success. Treat `success` as the moment to inspect the uploaded asset result. Also handle errors and cancellation. Do not save an asset based on an event that only says the widget opened.

```js
function handleWidgetEvent(error, result) {
  if (error) {
    showMessage("Upload could not be completed.");
    return;
  }

  if (!result) return;

  if (result.event === "close") {
    setUploadState("idle");
  }

  if (result.event === "success") {
    setUploadState("uploaded");
    showPreview(result.info.public_id);
  }
}
```

Avoid displaying raw error details to end users if they contain internal information. Log safe details for debugging.

## Widget options and safe defaults

Useful options may include:

- Allowed sources.
- Single or multiple file selection.
- Resource type.
- Allowed formats and maximum file size.
- Default tags or metadata.
- A restricted upload preset.
- A signature callback for protected flows.

Keep UI restrictions and server-side enforcement aligned. A browser option that hides a source or format is not a security boundary. Use preset and server configuration to enforce important limits.

## Exercise 1: Find two problems

A developer configures an image widget with no format limit, enables every resource type, and saves every callback result immediately. Name two improvements.

### Answer

Limit the resource type and accepted formats to the feature's needs. Also save only after a success event and validate or verify the returned asset before associating it with the user's record.

## Exercise 2: Which values stay private?

Which values may be used in browser widget configuration: cloud name, API key, API secret?

### Answer

The cloud name and, in signed flows, the API key can be included as required by the widget. The API secret must remain on the server and must never be included in browser configuration.

## Exercise 3: Choose a widget policy

A public suggestion form accepts one small image that will be reviewed by a moderator. Suggest a safe starting configuration.

### Example answer

Use a dedicated preset restricted to images, a modest file-size limit, a controlled folder or tag, and a review status before display. Disable unnecessary sources and multiple selection if they are not needed. Add abuse controls appropriate to the application.

## Coding challenge: normalize a widget success event

Create a function that extracts an allowlisted media summary only from a successful image event.

### Solution

```js
function summarizeWidgetSuccess(error, result) {
  if (error) throw new Error("The widget reported an upload error");
  if (result?.event !== "success") {
    throw new Error("The widget has not reported a successful upload");
  }

  const info = result.info;
  if (!info || info.resource_type !== "image" || !info.public_id) {
    throw new Error("The uploaded result is not a valid image summary");
  }

  return {
    publicId: info.public_id,
    resourceType: info.resource_type,
    format: info.format ?? null,
    width: Number.isFinite(info.width) ? info.width : null,
    height: Number.isFinite(info.height) ? info.height : null,
  };
}
```

The server should still validate the asset before making important application decisions. This browser helper only normalizes a widget event for display or a follow-up request.

## Key takeaways

- The widget can provide a ready-made selection and upload interface.
- Restrict its preset and options to the feature.
- Use a server signature when uploads need account-specific authorization.
- Handle success, error, and close events separately.
- Verify uploaded assets before associating them with important records.

## References

- [Cloudinary Upload Widget](https://cloudinary.com/documentation/upload_widget)

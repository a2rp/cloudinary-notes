# Chapter 014 - Upload from a Browser Application

## Why upload directly from the browser

A browser upload sends the file from the visitor's device to the media service instead of sending all file bytes through your application server. This can reduce server bandwidth and keep the upload responsive for larger files. The server still participates when it creates a signed upload authorization or later verifies the result.

```text
Browser -> Cloudinary: file and limited authorization
Browser -> Application server: request signature and save verified result
```

The private API secret must never enter browser code. A browser can receive a temporary signature, timestamp, API key, cloud name, and a fixed set of permitted upload parameters.

## Browser upload steps

1. The visitor selects a file.
2. The browser gives immediate size and format feedback.
3. The browser requests an upload authorization from the application server.
4. The server checks the signed-in user and chooses the public ID, resource type, preset, and access policy.
5. The browser builds a multipart form containing the file and signed fields.
6. The browser sends the upload to an endpoint derived from the cloud name and resource type.
7. The browser reports the result to the application server.
8. The server validates or verifies the result and stores the asset reference.

## Prepare the multipart request

This example uses an authorization object returned by Chapter 013. `buildUploadEndpoint` represents a small helper that creates the provider upload endpoint from trusted cloud-name and resource-type values. Do not accept an arbitrary endpoint from the user.

```js
function makeUploadForm(file, authorization) {
  const form = new FormData();
  form.append("file", file);
  form.append("api_key", authorization.apiKey);
  form.append("timestamp", String(authorization.timestamp));
  form.append("signature", authorization.signature);

  for (const [name, value] of Object.entries(authorization.params)) {
    if (name !== "timestamp") {
      form.append(name, Array.isArray(value) ? value.join(",") : String(value));
    }
  }

  return form;
}
```

Do not add fields that were not authorized by the server. If an upload parameter is signed, send the same value that the server signed. Do not include the API secret.

## Send an upload with progress feedback

`XMLHttpRequest` supports upload progress events in browsers. The progress value is based on bytes transferred, not on the full time required for server processing.

```js
function sendUploadWithProgress(endpoint, form, onProgress) {
  return new Promise((resolve, reject) => {
    const request = new XMLHttpRequest();
    request.open("POST", endpoint);

    request.upload.addEventListener("progress", (event) => {
      if (event.lengthComputable) {
        const percent = Math.round((event.loaded / event.total) * 100);
        onProgress(percent);
      }
    });

    request.addEventListener("load", () => {
      let body;
      try {
        body = JSON.parse(request.responseText);
      } catch {
        reject(new Error("The upload response was not valid JSON"));
        return;
      }

      if (request.status < 200 || request.status >= 300) {
        reject(new Error(body.error?.message || "Upload failed"));
        return;
      }
      resolve(body);
    });

    request.addEventListener("error", () => reject(new Error("Network error during upload")));
    request.addEventListener("abort", () => reject(new Error("Upload was canceled")));
    request.send(form);
  });
}
```

Avoid setting the `Content-Type` header manually for `FormData`. The browser must add the multipart boundary. A manually supplied header may make the request invalid.

## Put the pieces together

```js
async function uploadSelectedImage(file, onProgress) {
  const validationError = checkPublicImage(file);
  if (validationError) throw new Error(validationError);

  const authResponse = await fetch("/api/media/avatar-signature", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ purpose: "avatar" }),
  });

  if (!authResponse.ok) {
    throw new Error("The application did not authorize this upload");
  }

  const authorization = await authResponse.json();
  const endpoint = buildUploadEndpoint(
    authorization.cloudName,
    authorization.resourceType,
  );
  const form = makeUploadForm(file, authorization);
  const result = await sendUploadWithProgress(endpoint, form, onProgress);

  return {
    publicId: result.public_id,
    resourceType: result.resource_type,
    format: result.format,
    width: result.width,
    height: result.height,
  };
}
```

This example assumes `checkPublicImage` from the prior chapter and a trusted `buildUploadEndpoint` helper. In a framework, put the state updates in a hook or component and prevent duplicate submissions while the request is active.

## CORS and network errors

A cross-origin upload may be blocked if the browser origin or service configuration does not allow the request. The browser's network panel can show whether a request failed before reaching the upload endpoint. Do not disable browser security to work around a configuration error. Check the application origin, request method, headers, and supported upload configuration.

## Exercise 1: Find two browser upload bugs

A developer adds the API secret to `FormData` and manually sets `Content-Type` to `multipart/form-data`. Identify both problems.

### Answer

The API secret must never be sent to the browser. Also, manually setting the multipart content type can omit the boundary generated by the browser. Leave the content type unset for `FormData` and send only the API key, signature, timestamp, file, and authorized parameters.

## Exercise 2: What does 100 percent mean?

The upload progress reaches 100 percent, but the response is still pending. Can the UI say the asset is fully saved?

### Answer

Not yet. The bytes may have transferred, but the service may still be processing the request. Keep a processing state until a successful response arrives.

## Exercise 3: Decide what the browser may choose

Can the browser freely set the public ID and upload preset after it receives an authorization for one avatar?

### Answer

No. The server authorization should limit the operation to the intended avatar ID and preset. The browser should send exactly the allowed signed values.

## Coding challenge: return one upload promise

Implement a reusable browser helper that sends `FormData`, reports progress, parses JSON, and rejects on HTTP or network errors.

### Solution

```js
function uploadForm(endpoint, formData, onProgress = () => {}) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open("POST", endpoint);
    xhr.upload.onprogress = (event) => {
      if (event.lengthComputable) {
        onProgress(Math.floor((event.loaded / event.total) * 100));
      }
    };

    xhr.onload = () => {
      let result;
      try {
        result = JSON.parse(xhr.responseText);
      } catch {
        reject(new Error("Could not read the upload response"));
        return;
      }

      if (xhr.status < 200 || xhr.status >= 300) {
        reject(new Error(result.error?.message || `Upload failed (${xhr.status})`));
        return;
      }
      resolve(result);
    };

    xhr.onerror = () => reject(new Error("Upload network request failed"));
    xhr.onabort = () => reject(new Error("Upload canceled"));
    xhr.send(formData);
  });
}
```

The caller can update a progress bar with the callback and show a success message only after the promise resolves.

## Key takeaways

- Direct browser upload can avoid routing file bytes through the application server.
- A server still authorizes the request and keeps the API secret.
- Send the file and exactly the fields authorized by the server.
- Let the browser set multipart boundaries and use real upload progress events.
- A successful response, not just 100 percent transferred, confirms upload completion.

## References

- [Cloudinary client-side uploading](https://cloudinary.com/documentation/client_side_uploading)

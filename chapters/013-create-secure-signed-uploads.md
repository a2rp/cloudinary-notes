# Chapter 013 - Create Secure Signed Uploads

## What a signed upload does

A signed upload lets an application server authorize a specific upload request without sending the API secret to the browser. The server verifies the user, chooses allowed parameters, creates a signature, and returns the limited data the browser needs. The browser uploads the file directly to the media service using those values.

```text
Browser asks for upload authorization
          |
          v
Server verifies user and chooses allowed parameters
          |
          v
Server signs parameters with its private API secret
          |
          v
Browser uploads file with the signature
```

The secret stays on the server. A signature is not a replacement for user authorization or a way to trust arbitrary client parameters. The server must decide what it is willing to sign.

## Select only allowed parameters

Suppose a signed-in user can replace their own profile photo. The server can choose a fixed resource type, a public ID derived from the authenticated user, a timestamp, and a preset with image restrictions. It must not accept a public ID such as `profiles/someone-else/avatar` directly from the browser.

```js
function buildAvatarUploadParams(authenticatedUserId, timestamp) {
  return {
    timestamp,
    public_id: `profiles/${authenticatedUserId}/avatar`,
    upload_preset: "profile-photo-signed",
  };
}
```

Validate the authenticated ID and make sure the preset is configured for the intended flow. Keep the parameter set small and deterministic.

## Generate a signature on the server

A common Node SDK utility can sign a parameter object. The exact helper name and parameter rules depend on the SDK version, so use the API provided by your installed version.

```js
import { cloudinary } from "./cloudinaryClient.js";

function createAvatarSignature(authenticatedUserId) {
  const timestamp = Math.floor(Date.now() / 1000);
  const paramsToSign = buildAvatarUploadParams(authenticatedUserId, timestamp);
  const signature = cloudinary.utils.api_sign_request(
    paramsToSign,
    process.env.CLOUDINARY_API_SECRET,
  );

  return {
    timestamp,
    signature,
    apiKey: process.env.CLOUDINARY_API_KEY,
    cloudName: process.env.CLOUDINARY_CLOUD_NAME,
    resourceType: "image",
    params: paramsToSign,
  };
}
```

Only return the API key, cloud name, signature, timestamp, and required permitted parameters. Never return the API secret. Require authentication and consider whether authorization, CSRF defenses, and rate limits are needed for the signature endpoint.

## Browser uses the signed values

The browser receives a short-lived response from the application server, then adds the selected file and signed fields to its upload request. It does not generate the signature. The resource type selects the upload endpoint path and is not part of the signed parameter object.

```js
async function requestUploadAuthorization() {
  const response = await fetch("/api/media/avatar-signature", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ purpose: "avatar" }),
  });

  if (!response.ok) {
    throw new Error("Could not authorize the upload");
  }
  return response.json();
}

function createUploadForm(file, signed) {
  const formData = new FormData();
  formData.append("file", file);
  formData.append("api_key", signed.apiKey);
  formData.append("timestamp", String(signed.timestamp));
  formData.append("signature", signed.signature);

  for (const [key, value] of Object.entries(signed.params)) {
    if (key !== "timestamp") formData.append(key, String(value));
  }

  return formData;
}
```

The example shows the data flow, not a complete network request. Use the supported client SDK or request format for your application, selecting the upload endpoint with `signed.resourceType`. Do not let the browser add extra signed parameters after authorization is created.

## Avoid signing arbitrary input

Unsafe signature endpoint:

```js
// Unsafe idea: do not sign the complete visitor-supplied object.
const signature = sign(req.body, apiSecret);
```

A visitor could request permissions or IDs the application never intended to allow. Instead, inspect a small allowlisted purpose value and generate all important parameters on the server.

## Short-lived authorization and replay concerns

Include a current timestamp and avoid reusing signatures. A signature response should be requested only when needed and should not be cached for a long time. A signature alone does not stop the same signed request from being replayed within its validity window. Use unique IDs, overwrite rules, application record state, and server-side verification where appropriate.

## Exercise 1: Identify the secret leak

The server returns `api_secret` together with `signature` to the browser. Is this safe?

### Answer

No. The API secret must remain server-only. Return only the signature and the specific public parameters required for the upload.

## Exercise 2: Choose the right public ID source

The browser requests an avatar signature and sends `userId: "user-900"`. The signed-in account belongs to `user-42`. Which ID should the server use?

### Answer

Use the authenticated server-side identity, `user-42`. Do not trust a user ID supplied in the request body for authorization or naming.

## Exercise 3: Limit the signed values

A signature endpoint signs `folder`, `public_id`, `resource_type`, `timestamp`, and every other property sent by the browser. Name one safer change.

### Answer

Allowlist the fields for one upload purpose, derive the folder and public ID from verified server state, and set the resource type on the server. Do not sign arbitrary request body properties.

## Coding challenge: create a restricted signature response

Implement a function that verifies the user ID, constructs only avatar parameters, signs them, and returns no private secret.

### Solution

```js
function createRestrictedAvatarAuthorization(userId, cloudinary, env) {
  if (typeof userId !== "string" || !/^[a-z0-9-]+$/i.test(userId)) {
    throw new Error("A verified user ID is required");
  }

  const timestamp = Math.floor(Date.now() / 1000);
  const params = {
    timestamp,
    public_id: `profiles/${userId}/avatar`,
    upload_preset: "profile-photo-signed",
  };

  const signature = cloudinary.utils.api_sign_request(
    params,
    env.CLOUDINARY_API_SECRET,
  );

  return {
    apiKey: env.CLOUDINARY_API_KEY,
    cloudName: env.CLOUDINARY_CLOUD_NAME,
    resourceType: "image",
    timestamp,
    signature,
    params,
  };
}
```

Call this function only after authenticating the user. Its `userId` argument must come from trusted session data. The return object deliberately omits the API secret.

## Key takeaways

- A server creates signatures with its private API secret.
- The browser receives only limited signed parameters and the signature.
- The server must authenticate and authorize before signing.
- Derive resource type, folder, and public ID from server policy.
- Do not sign arbitrary client-supplied values or expose the secret.




## References

- [Cloudinary authenticated uploads](https://cloudinary.com/documentation/upload_images#authenticated_requests)

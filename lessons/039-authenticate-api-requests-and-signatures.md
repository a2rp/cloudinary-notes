# Chapter 039 - Authenticate API Requests and Signatures

An API request must prove who is making it and that important parameters were not changed in transit. Cloudinary SDKs can authenticate many server-side calls automatically. Some browser workflows need a server-generated signature so the browser can upload directly without receiving the account API secret.

This chapter explains the basic signed-request flow. Do not write your own signing algorithm for a production integration. Use the backend SDK whenever possible.

## 1. API key and API secret

The API key identifies the account credential used for a request. The API secret is confidential and is used by trusted server code to authenticate or sign requests. Treat it like a password with significant account access.

Store credentials in server environment variables:

```text
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=stored-only-on-server
```

Do not put the secret in a browser bundle, mobile application, HTML page, public repository, or a variable intended for client-side exposure.

## 2. Prefer SDK-managed authentication on the server

When you use a backend SDK for an upload or Admin API operation, it can create and attach the required authentication signature automatically.

```js
import { v2 as cloudinary } from "cloudinary";

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET
});

const result = await cloudinary.uploader.upload(filePath, {
  folder: "products"
});
```

For a normal server-side SDK call, avoid manually constructing the signature unless you have a specific direct REST integration that requires it.

## 3. Why browser uploads use a server signature

In a direct browser upload, the file can travel from the browser to the media service, which avoids routing large file bytes through your application server. The browser must not know the API secret, so the server creates a short-lived signature for the exact allowed upload parameters.

Flow:

```text
1. Browser asks your server for upload authorization.
2. Server checks the signed-in user and upload policy.
3. Server chooses the allowed upload parameters and creates a signature.
4. Browser uploads using those same parameters, the API key, timestamp, and signature.
```

The server should decide or validate the folder, public ID, tags, upload preset, and other policy-sensitive fields. A signature does not remove the need for application authorization.

## 4. Generate a signature with the Node.js SDK

The backend SDK has a helper named `api_sign_request`. Include the timestamp and the parameters that the request will actually use. The secret remains on the server.

```js
import { v2 as cloudinary } from "cloudinary";

function createUploadAuthorization(userId) {
  const timestamp = Math.floor(Date.now() / 1000);
  const paramsToSign = {
    timestamp,
    folder: "user-uploads",
    public_id: `user-uploads/${userId}/${crypto.randomUUID()}`
  };

  const signature = cloudinary.utils.api_sign_request(
    paramsToSign,
    process.env.CLOUDINARY_API_SECRET
  );

  return {
    timestamp,
    signature,
    apiKey: process.env.CLOUDINARY_API_KEY,
    cloudName: process.env.CLOUDINARY_CLOUD_NAME,
    publicId: paramsToSign.public_id,
    folder: paramsToSign.folder
  };
}
```

The browser receives the API key, timestamp, signature, and approved upload parameters. It does not receive the API secret.

## 5. Sign the correct parameters

The signature must match the parameters sent in the request. For an upload signature, include the relevant upload fields and timestamp. Fields such as `file`, `cloud_name`, `resource_type`, and `api_key` are part of the upload request but are not included in the upload signature parameter set. Do not sign one set of values and send a different set.

Example signed fields:

```js
{
  timestamp: 1700000000,
  folder: "user-uploads",
  public_id: "user-uploads/user-42/image-a1b2"
}
```

If you add or change signed parameters after generating the signature, generate a new signature. Keep parameter names and values exactly as expected by the SDK and request.

## 6. Timestamp and expiration

Signatures are time-bound. Cloudinary signed requests use a timestamp, and the signature is valid for a limited period. A stale signature should be rejected. Generate it just before the upload and avoid caching authorization responses for long periods.

Do not reuse an old signature indefinitely. If a user changes the chosen folder or another signed option, ask the server to sign the new approved values.

## 7. Validate the requester before signing

An endpoint that signs any parameters provided by the browser is dangerous. The server should authenticate the user and apply fixed policy:

```js
async function signForUserUpload(req, res) {
  if (!req.user) {
    return res.status(401).json({ error: "Sign in first" });
  }

  const authorization = createUploadAuthorization(req.user.id);
  return res.json(authorization);
}
```

In practice, also enforce file size, allowed formats, upload count, and any user-specific storage limits in the relevant upload flow.

## 8. Do not confuse signature types

There are several signing use cases:

- **API request signature:** Authenticates an API operation such as an upload or admin action.
- **Delivery URL signature:** Restricts or signs a URL used to deliver an asset.
- **Notification or response signature:** Helps verify that a received callback or response came from the expected service.

These signatures have different input data and purposes. A signature created for one operation is not automatically valid for another.

## 9. Use safe configuration and errors

Do not log the secret or return it in an error. A signature endpoint should return only the values required for the approved operation. Handle missing server configuration at startup so the error is detected before a user begins an upload.

## Exercises with answers

### Exercise 1: What is confidential?

Which credential must stay on the server: API key or API secret?

**Answer:** The API secret must stay on the server. The API key can be sent as part of a supported client upload flow, but it should still be used only as intended.

### Exercise 2: Why does the server check the user?

The browser asks for a signed upload. Why should the server authenticate the user first?

**Answer:** A signature authorizes a specific operation. Without an application check, anyone could request signatures and consume the account's upload resources.

### Exercise 3: What happens if a signed parameter changes?

**Answer:** The signature will not match the sent values. The server must create a new signature for the approved parameter set.

### Exercise 4: Can an API upload signature be reused for a delivery URL?

**Answer:** No. The signature types use different inputs and serve different purposes.

## Coding challenge: create a restricted upload authorization

Write a server handler that accepts no client-supplied folder or public ID. It signs a timestamp, a fixed folder, and a server-generated unique public ID.

### Solution

```js
async function createBrowserUploadAuth(req, res) {
  if (!req.user) {
    return res.status(401).json({ error: "Sign in first" });
  }

  const timestamp = Math.floor(Date.now() / 1000);
  const publicId = `user-uploads/${req.user.id}/${crypto.randomUUID()}`;
  const params = {
    timestamp,
    folder: "user-uploads",
    public_id: publicId
  };

  const signature = cloudinary.utils.api_sign_request(
    params,
    process.env.CLOUDINARY_API_SECRET
  );

  return res.json({
    timestamp,
    signature,
    publicId,
    folder: params.folder,
    apiKey: process.env.CLOUDINARY_API_KEY,
    cloudName: process.env.CLOUDINARY_CLOUD_NAME
  });
}
```

The API secret never leaves this route. Add rate limits and validate the user's quota before creating the authorization.

## Chapter recap

- Use backend SDK authentication for server-side API calls when possible.
- For direct browser uploads, have the server sign a narrow, approved parameter set.
- Never expose the API secret.
- Keep signed parameters identical between signature generation and the request.
- API, delivery URL, and notification signatures have different purposes.

## References

- [Cloudinary authenticated requests](https://cloudinary.com/documentation/authentication_signatures)

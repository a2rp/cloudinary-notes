# Chapter 041 - Receive Upload Events with Webhooks

A webhook is an HTTP request that one service sends to another when an event occurs. Cloudinary notifications can tell your application that an upload or another configured operation completed. A webhook can help your server update a database, start a background task, or notify a user.

Webhook endpoints are reachable over the internet, so treat every incoming request as untrusted until you verify it.

## 1. Synchronous result or webhook?

When your server makes an API call, it normally receives a response as part of that request. A notification is useful when an operation completes later or when you want Cloudinary to report an event to your server.

Example flow:

```text
User begins an upload
Cloudinary processes the upload
Cloudinary sends a notification to your server
Your server verifies the sender and processes the event
```

A browser receiving an upload response does not automatically notify your backend. Configure a notification URL when the workflow needs a server-side event.

## 2. Create a public HTTPS endpoint

The notification endpoint must be reachable by the service. In production, use HTTPS and a route designed specifically for the event type.

```text
POST /api/cloudinary/notifications
```

Do not expose a general endpoint that accepts arbitrary administrative operations. The webhook should process only known event types and the minimum required fields.

## 3. Verify the notification signature

Cloudinary notifications include signature headers, including a timestamp and a signature. Verification proves that the body matches the signature created using the relevant signing key. It also helps reject forged requests.

For the legacy HMAC signature in a Node.js backend, the SDK provides a verification helper. Keep the API secret on the server and use the exact request body representation expected by your framework and SDK.

```js
function isValidCloudinaryNotification(req) {
  const timestamp = req.get("X-Cld-Timestamp");
  const signature = req.get("X-Cld-Signature");

  if (!timestamp || !signature) return false;

  const body = req.rawBody;
  if (typeof body !== "string") return false;

  return cloudinary.utils.verifyNotificationSignature(
    body,
    timestamp,
    signature,
    7200
  );
}
```

This example verifies the HMAC signature scheme. Webhook signing configuration can support different schemes. Match the verifier to the scheme enabled for your trigger, and verify any versioned signature header required by that configuration. Do not silently accept an unverified request if a header is missing.

## 4. Preserve the raw body when needed

Signature verification may depend on the exact body bytes or exact serialized body string. If your JSON middleware parses and re-serializes the body, the result may differ from the signed payload. Configure your server to preserve the raw request body for this endpoint, then use the verifier supported by the SDK.

Framework integration differs. Do not assume `JSON.stringify(req.body)` recreates the exact bytes received over the network.

## 5. Check timestamp freshness

Signatures include a timestamp to help prevent replay attacks. Reject requests that fall outside the allowed time window, and ensure the server clock is accurate. Choose a reasonable validity window for your delivery model.

```js
const isFresh = Math.abs(Date.now() / 1000 - Number(timestamp)) <= 7200;
```

Use the SDK helper's freshness check when available. The arithmetic above illustrates the idea; do not skip signature verification just because a timestamp looks recent.

## 6. Verify the correct API key

If an environment has multiple API keys, a notification may be signed with a different key from the one that initiated the operation. Use the key identified by the notification configuration or the notification payload's signing-key field, when present. Store and select secrets deliberately. A signature mismatch can be caused by choosing the wrong secret.

## 7. Make webhook processing idempotent

Services may retry notifications if your endpoint does not acknowledge the request or a network problem occurs. Your handler should be safe if the same event arrives more than once.

Use a stable event or request ID as a deduplication key:

```js
async function processUploadEvent(event) {
  const eventId = event.request_id;
  if (!eventId) throw new Error("Missing event identifier");

  const alreadyProcessed = await eventStore.exists(eventId);
  if (alreadyProcessed) return;

  await database.media.upsert({
    publicId: event.public_id,
    assetId: event.asset_id,
    resourceType: event.resource_type,
    status: "ready"
  });

  await eventStore.markProcessed(eventId);
}
```

Use a database transaction or durable job queue if partial processing could lead to duplicates. The exact event fields vary by notification type.

## 8. Acknowledge quickly and process reliably

The webhook endpoint should verify the request, save a durable event or queue job, and respond promptly. Perform slow work in a background worker.

```js
async function cloudinaryWebhook(req, res) {
  if (!isValidCloudinaryNotification(req)) {
    return res.status(401).send("Invalid notification");
  }

  await webhookQueue.enqueue(req.body);
  return res.status(200).send("Accepted");
}
```

If you accept the event before storing it durably, the process could crash and lose it. Persist the event or queue record before acknowledging success.

## 9. Process only known event types

Check the notification type and validate required fields before changing application state.

```js
switch (event.notification_type) {
  case "upload":
    await processUploadEvent(event);
    break;
  case "eager":
    await processEagerResult(event);
    break;
  default:
    await logIgnoredEvent(event.notification_type);
}
```

Unknown events should be safely logged or ignored. Never execute a command, database query, or arbitrary URL supplied by an untrusted payload.

## Exercises with answers

### Exercise 1: Is the URL hard to guess enough?

An endpoint path contains a random string. Can the server skip signature verification?

**Answer:** No. A private-looking URL is not a substitute for authenticating the sender and validating the notification.

### Exercise 2: Why preserve the raw body?

**Answer:** Parsing and serializing JSON can change whitespace, ordering, or representation. Verification must use the exact input expected by the signature method.

### Exercise 3: Why should processing be idempotent?

**Answer:** Notifications may be delivered again. Idempotent processing avoids duplicate database changes, emails, or background jobs.

### Exercise 4: When should the server return success?

**Answer:** After the valid event has been durably stored or queued. Slow processing can continue in a worker.

## Coding challenge: verify and queue a notification

Write a handler that rejects invalid signatures, rejects missing event type, and queues a valid event before acknowledging it.

### Solution

```js
async function handleCloudinaryNotification(req, res) {
  const valid = isValidCloudinaryNotification(req);
  if (!valid) {
    return res.status(401).json({ error: "Invalid notification" });
  }

  const event = req.body;
  if (!event || typeof event.notification_type !== "string") {
    return res.status(400).json({ error: "Invalid event payload" });
  }

  await webhookQueue.enqueue({
    eventId: event.request_id,
    eventType: event.notification_type,
    payload: event
  });

  return res.status(200).json({ accepted: true });
}
```

In production, ensure the queue write is durable and deduplicate repeated event IDs in the worker. Configure verification for the exact signature scheme used by the notification trigger.

## Chapter recap

- Webhooks report events to a server endpoint.
- Verify the signature and timestamp before trusting the payload.
- Preserve the raw body when the verifier requires it and use the correct signing key.
- Make processing idempotent and queue durable work before acknowledging success.
- Validate event types and fields instead of blindly executing payload instructions.

## References

- [Cloudinary notifications](https://cloudinary.com/documentation/notifications)

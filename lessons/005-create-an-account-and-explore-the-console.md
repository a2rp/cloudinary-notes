# Chapter 005 - Create an Account and Explore the Console

## What the account console is for

The Cloudinary console is the browser-based workspace for viewing account settings, media assets, upload configuration, usage, and API credentials. It is useful for learning and for inspecting a development environment. Production applications should use controlled programmatic workflows for repeatable operations.

The exact layout can change over time, but the concepts remain familiar:

- The **media library** shows stored assets and their details.
- **Settings** control account and security behavior.
- **Upload presets** hold reusable upload rules.
- **API credentials** identify the account environment and authenticate server operations.
- **Usage information** helps monitor storage, transformations, and delivery.

## Create a safe learning environment

1. Create or sign in to the Cloudinary account intended for your learning project.
2. Open the product environment you will use for practice.
3. Record the cloud name. It identifies the environment used to form delivery paths and configure SDKs.
4. Locate the API key and API secret in account settings.
5. Treat the API secret as a password. Do not paste it into a browser console, commit it to source control, or share it in a screenshot.
6. Create a development environment or use clearly named practice assets before testing changes.

Do not place real customer documents or private photographs into an account used only for experiments. Use sample files you have permission to use.

## Cloud name, API key, and API secret

These values have different purposes:

- **Cloud name** identifies the Cloudinary environment. It is commonly used in delivery addresses and configuration.
- **API key** identifies the application or account credentials used for API operations. It is not the same as the secret.
- **API secret** is private material used for secure server-side operations and signatures.

A cloud name and API key may appear in some client-side setup because they are identifiers. The secret must remain on the server. A public application should never expose it in a bundled JavaScript file.

## Use environment variables for local development

Create a local environment file that is excluded from version control. The values below are placeholders, not real credentials.

```env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_private_secret
```

A Node.js server can load those values through its environment. A typical setup might look like this:

```js
import "dotenv/config";
import { v2 as cloudinary } from "cloudinary";

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

export { cloudinary };
```

The exact import and SDK API depend on the installed package version. Never place `CLOUDINARY_API_SECRET` into a variable intended for a frontend build. Frontend environment variables are often compiled into public JavaScript.

## Keep local credentials out of Git

Add local secret files to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

An example file may document the required variable names without containing real values:

```env
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

If a secret was accidentally committed, deleting it from the latest file is not enough. Rotate the credential in account settings, then remove the leaked value from the repository history according to your team's incident process.

## Console practice: inspect one sample asset

After uploading a permitted sample image through a safe workflow, inspect:

- Its public ID.
- Resource type and delivery type.
- Format and dimensions.
- Tags or contextual fields.
- Whether access is public or restricted.

Do not click destructive actions while exploring. If you need to test deletion or renaming, use a development asset that can be recreated.

## Exercise 1: Match each credential

1. Identifies the Cloudinary environment.
2. Identifies a credential used in API configuration.
3. Private value used by the server for secure operations.

Choose from: cloud name, API key, API secret.

### Answer

1. Cloud name.
2. API key.
3. API secret.

## Exercise 2: Find the leak

A developer creates a React variable called `VITE_CLOUDINARY_API_SECRET` and reads it from browser code. Explain the problem and give the safer design.

### Answer

Frontend build variables can be included in public browser JavaScript. Anyone who can inspect the application may be able to read the secret. Keep the secret in a server-only environment variable. Have the server perform authenticated uploads or generate a limited signature for a specific upload request.

## Exercise 3: Plan a safe practice session

You need to experiment with renaming, public IDs, and upload presets. List three precautions.

### Answer

- Use a development environment or clearly isolated practice assets.
- Use only files you own or are allowed to upload.
- Keep secrets out of source files and avoid destructive actions on production assets.

## Coding challenge: validate server configuration

Create a function that checks required environment variables at server startup. It should fail with a clear message if the cloud name, key, or secret is missing.

### Solution

```js
function readCloudinaryConfig(env) {
  const names = [
    "CLOUDINARY_CLOUD_NAME",
    "CLOUDINARY_API_KEY",
    "CLOUDINARY_API_SECRET",
  ];

  const missing = names.filter((name) => !env[name]?.trim());
  if (missing.length > 0) {
    throw new Error(`Missing required configuration: ${missing.join(", ")}`);
  }

  return {
    cloudName: env.CLOUDINARY_CLOUD_NAME,
    apiKey: env.CLOUDINARY_API_KEY,
    apiSecret: env.CLOUDINARY_API_SECRET,
  };
}

const config = readCloudinaryConfig(process.env);
```

This check does not print secret values. It reports only which configuration names are missing.

## Key takeaways

- The console helps inspect environments, credentials, settings, and assets.
- Cloud name, API key, and API secret are distinct values.
- Store secrets on the server and outside Git.
- Use safe practice assets and a development environment when learning account controls.
- Rotate any credential that has been exposed.

## References

- [Cloudinary console](https://cloudinary.com/documentation/cloudinary_console)

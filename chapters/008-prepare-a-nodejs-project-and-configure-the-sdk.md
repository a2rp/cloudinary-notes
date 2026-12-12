# Chapter 008 - Prepare a Node.js Project and Configure the SDK

## Create a small practice project

A server-side project is a good place to begin because it can keep private credentials away from browsers. Create a folder for the practice application, initialize npm, and install the Cloudinary package plus a local environment-variable loader.

```bash
mkdir cloudinary-practice
cd cloudinary-practice
npm init -y
npm install cloudinary dotenv
```

For a project that uses ES modules, add a `type` entry to `package.json`:

```json
{
  "name": "cloudinary-practice",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node app.js"
  }
}
```

When editing an existing package file, keep its current dependencies and scripts. Do not replace the entire file with a small example if it already has useful configuration.

## Add environment variable names

Create a local `.env` file for your own machine. Use your account values locally, but never commit that file.

```env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_private_secret
```

Add these lines to `.gitignore`:

```gitignore
node_modules/
.env
.env.*
!.env.example
```

An `.env.example` file can show required variable names with blank values. It helps another developer configure the app without exposing credentials.

## Configure the SDK once

Create a module such as `cloudinaryClient.js`:

```js
import "dotenv/config";
import { v2 as cloudinary } from "cloudinary";

const required = [
  "CLOUDINARY_CLOUD_NAME",
  "CLOUDINARY_API_KEY",
  "CLOUDINARY_API_SECRET",
];

const missing = required.filter((key) => !process.env[key]);
if (missing.length > 0) {
  throw new Error(`Missing Cloudinary configuration: ${missing.join(", ")}`);
}

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

export { cloudinary };
```

This example uses a common Node SDK import style. SDK interfaces evolve, so match the import and method calls to the package version installed by your project. The important security rule remains the same: only server code reads the secret.

## Add a configuration check

Create `app.js`:

```js
import { cloudinary } from "./cloudinaryClient.js";

const config = cloudinary.config();
console.log(`Configured environment: ${config.cloud_name}`);
```

Run the script:

```bash
npm start
```

This check confirms that the process can read the environment and configure the SDK. It does not upload an asset or verify every permission. If the cloud name prints as `undefined`, check the `.env` file name, variable spelling, and whether the environment loader is loaded before configuration.

## Use a narrow module boundary

Other server modules should import the configured client instead of repeating the credentials in many files.

```js
// mediaService.js
import { cloudinary } from "./cloudinaryClient.js";

export async function getAssetDetails(publicId) {
  return cloudinary.api.resource(publicId);
}
```

Central configuration reduces mistakes and makes testing easier. For a larger app, you can inject a client into a service instead of importing one global instance.

## Common setup mistakes

- Running the application from a different folder so the environment file is not found.
- Misspelling an environment variable in one file.
- Placing the secret in a frontend-prefixed variable.
- Committing `.env` before adding it to `.gitignore`.
- Installing a package but forgetting to restart a running development process.
- Copying example code for a different major SDK version.

If a secret appears in a commit, rotate it. Removing the line in a later commit does not make the old value safe.

## Exercise 1: Put the setup steps in order

Arrange these actions: configure the SDK, install packages, create the project, add local environment values.

### Answer

1. Create the project.
2. Install packages.
3. Add local environment values and ignore the local file.
4. Configure the SDK in server code.

## Exercise 2: Find the unsafe variable

Which variable name is unsafe for a frontend bundle?

A. `CLOUDINARY_API_SECRET` read only by a server.

B. `VITE_CLOUDINARY_API_SECRET` read by browser code.

### Answer

B is unsafe. Frontend build variables can become part of client-side code. The secret must stay on the server.

## Exercise 3: Diagnose the missing cloud name

The server starts and prints `Configured environment: undefined`. Name two checks.

### Answer

Check that the local `.env` file is in the expected working directory, that it contains `CLOUDINARY_CLOUD_NAME`, and that the loader runs before the SDK configuration. Also check spelling and restart the process after changing environment values.

## Coding challenge: export a validated client configuration

Write a function that reads a plain environment object and returns a Cloudinary configuration. It should not log credential values.

### Solution

```js
function createCloudinaryOptions(env) {
  const cloudName = env.CLOUDINARY_CLOUD_NAME?.trim();
  const apiKey = env.CLOUDINARY_API_KEY?.trim();
  const apiSecret = env.CLOUDINARY_API_SECRET?.trim();

  const missing = [];
  if (!cloudName) missing.push("CLOUDINARY_CLOUD_NAME");
  if (!apiKey) missing.push("CLOUDINARY_API_KEY");
  if (!apiSecret) missing.push("CLOUDINARY_API_SECRET");

  if (missing.length) {
    throw new Error(`Missing required values: ${missing.join(", ")}`);
  }

  return {
    cloud_name: cloudName,
    api_key: apiKey,
    api_secret: apiSecret,
  };
}

const options = createCloudinaryOptions(process.env);
```

The function returns the values for server-side configuration and reports only variable names when something is missing. It never prints the secret itself.

## Key takeaways

- Use Node.js server code for operations that need the private API secret.
- Keep local environment files out of version control.
- Configure the SDK in one module and reuse that client.
- Confirm package API syntax against the version installed in the project.
- Rotate credentials that have been exposed.

## References

- [Cloudinary Node.js SDK](https://cloudinary.com/documentation/node_integration)

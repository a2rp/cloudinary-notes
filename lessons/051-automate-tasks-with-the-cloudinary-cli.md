# Chapter 051 - Automate Tasks with the Cloudinary CLI

The Cloudinary command-line interface, or CLI, lets you run upload and asset-management operations from a terminal. It is useful for one-time uploads, batch tasks, troubleshooting, and repeatable scripts. The CLI uses credentials with account access, so run it only in a trusted local or server environment.

## 1. Install the CLI

The CLI requires a compatible Python runtime. An isolated tool installer avoids mixing its dependencies with a project's packages. For example, with `pipx`:

```bash
pipx install cloudinary-cli
```

On Windows, install `pipx` for your Python environment and reopen the terminal if the `cld` command is not found. Another supported isolated tool manager is `uv`:

```bash
uv tool install cloudinary-cli
```

Check installation:

```bash
cld --version
cld --help
```

The CLI also provides a `cloudinary` command alias in supported installations.

## 2. Configure credentials safely

The CLI needs the cloud name, API key, and API secret for the product environment. Use the CLI configuration mechanism or set `CLOUDINARY_URL` through a secure environment-variable manager.

Do not paste credentials into shared scripts, screenshots, command history, or a public repository. Do not run account-management commands from a public browser application.

Use a test product environment while learning. Before running a destructive command, verify which environment is currently configured.

## 3. Explore help before running a command

The CLI can display help for each group and operation:

```bash
cld admin
cld uploader
cld search --help
cld uploader --help
```

Read the method help and inspect the command's target before adding options. CLI syntax can change between releases, so check the installed version's help when an example behaves differently.

## 4. Search assets

The search command accepts an expression that filters assets. Keep the first query narrow and inspect a small result set.

```bash
cld search "resource_type:image AND folder=products"
```

To include additional asset attributes, use the fields options supported by your installed CLI. For example, tags or context may be requested to help inspect the result.

```bash
cld search --with_field tags "resource_type:image AND tags=featured"
```

Confirm option spelling using `cld search --help`, since versions can expose short and long forms.

## 5. Upload one file

The uploader command can upload a local file and set supported upload options.

```bash
cld uploader upload ./images/mug-blue.jpg public_id=products/mug-blue folder=products tags=catalog
```

Check the output for the public ID, resource type, format, and upload result. Do not overwrite an existing asset unless replacement is intended.

## 6. Upload a directory

The CLI includes helper commands for uploading directories or syncing assets. Read the exact command help before using a directory operation, because options and folder behavior can depend on account folder mode and CLI version.

```bash
cld upload_dir --help
cld sync --help
```

Start with a small test directory. Confirm how local folders map to public IDs and asset folders, and check whether same-named files could collide.

## 7. Save output to a file

For a repeatable report, use the CLI's output option when supported and review the result before using it in another operation.

```bash
cld search "resource_type:image AND folder=products" --save product-assets.json
```

The exact argument order varies by command. Run the command's help to confirm where output options are accepted. Protect report files if they contain private IDs or metadata.

## 8. Automate a safe repeatable task

A shell script can run a sequence of operations. Start with read-only commands, stop on errors, and make destructive steps require explicit review.

```bash
#!/usr/bin/env bash
set -euo pipefail

cld --version
cld search "resource_type:image AND folder=products"
```

For an upload script, validate the input folder, test the mapping, and log the operation result. Never print the API secret as part of diagnostic output.

## 9. Protect destructive operations

Commands that rename, overwrite, or delete assets can affect production. Before running them:

1. Confirm the active product environment.
2. Search for the target and inspect the exact public ID.
3. Save a list of intended changes.
4. Test the command on a disposable asset.
5. Run the smallest possible batch.
6. Verify results and retain an audit record.

Avoid using a broad wildcard for deletion unless you have validated every match.

## 10. Troubleshoot the CLI

If `cld` is not found, check that the installer's scripts directory is on `PATH`, then reopen the terminal. If authentication fails, check that the cloud name, API key, and API secret belong to the same product environment. If an option is rejected, use the installed CLI's help and version output before changing credentials.

## Exercises with answers

### Exercise 1: Where should CLI commands run?

**Answer:** In a trusted local terminal or server environment, not inside browser code where a secret might be exposed.

### Exercise 2: What should happen before a destructive command?

**Answer:** Confirm the environment, inspect the exact target, test on a disposable asset, and review the intended change list.

### Exercise 3: Why run `cld --version`?

**Answer:** It confirms that the command is installed and helps diagnose differences in supported syntax.

### Exercise 4: Is a secret safe in a shell script committed to a repository?

**Answer:** No. Store credentials in a protected configuration mechanism and keep them out of source control and logs.

## Coding challenge: make a read-only inventory script

Write a shell script that exits on errors, prints the CLI version, and searches product images without modifying assets.

### Solution

```bash
#!/usr/bin/env bash
set -euo pipefail

cld --version
cld search "resource_type:image AND folder=products"
```

Run it only after configuring the intended product environment. Review the returned records before automating any operation that changes assets.

## Chapter recap

- The CLI provides terminal access to upload and asset-management operations.
- Install it in an isolated Python environment and verify its version.
- Keep credentials in a protected local or server configuration.
- Use help output to confirm command syntax and options.
- Inspect targets and test before running destructive or large batch operations.

## References

- [Cloudinary CLI](https://cloudinary.com/documentation/cloudinary_cli)

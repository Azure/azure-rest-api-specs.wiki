# Overview
`spec-model` is a shared component that returns a "model" of a spec folder.  The "model" includes data like the readme.md files, the tags within those readmes, the swagger files within those tags, etc.  This code was recently made more strict, so existing specs that were previously passing checks, may now start seeing errors that must be fixed.

# Running Locally
Complete the Node.js and pnpm setup in [[Contributing]] first. Install dependencies from the repository root. The `spec-model` binary is provided by the `.github` workspace's `@azure-tools/specs-shared` dependency, so use `--dir .github` to run it. Spec paths are then relative to `.github`, hence the `../specification/` prefix.

```
$ cd azure-rest-api-specs
$ pnpm ci
$ pnpm --dir .github exec spec-model ../specification/contosowidgetmanager

{
  "folder": "/home/mharder/specs/specification/contosowidgetmanager",
  "readmes": [
    {
      "path": "/home/mharder/specs/specification/contosowidgetmanager/data-plane/readme.md",
      "globalConfig": {
        "openapi-type": "data-plane",
...
```

# Errors
If spec-model detects any errors in your spec (e.g. unreferenced or missing swagger files), it will throw an error like this:

```
$ pnpm --dir .github exec spec-model ../specification/with-errors

Multiple input-file definitions for tag package-preview-2024-01 in
/home/mharder/specs-pr/specification/with-errors/resource-manager/readme.md
file:///home/mharder/specs-pr/.github/shared/src/readme.js:148
          throw new Error(message);
                ^

Error: Multiple input-file definitions for tag package-preview-2024-01 in
/home/mharder/specs-pr/specification/with-errors/resource-manager/readme.md
    at #getData (file:///home/mharder/specs-pr/.github/shared/src/readme.js:148:17)
    at async Readme.getTags (file:///home/mharder/specs-pr/.github/shared/src/readme.js:188:13)
```

Any errors from spec-model are fatal, and must be fixed before proceeding.  There are no exceptions or suppressions.

### Missing Swagger files

For `SpecModelError` failures where a Swagger file is missing from `specModel`, check whether the file is included by the selected README tag. A file can exist in the repository but still be excluded from `specModel` if it is not listed in the tag's `input-file` section and is not referenced by another included Swagger file.

If the README tag and Swagger files are out of sync, update the tag's `input-file` entries or the Swagger `$ref`s so the file is included.

### Invalid `input-file` entries

For LintDiff or Swagger Avocado type errors involving file-path operations, such as `swaggerPath.includes is not a function` or `f.replace is not a function`, check whether `input-file` contains invalid entries. `input-file` should contain only Swagger file paths in the expected structure, not configuration objects such as `suppress`.

Move suppression settings outside `input-file`, in their proper configuration location.
# Table of Contents
- [Running Locally](#running-locally)
- [Examples Source and Destination](#examples-source-and-destination)
- [Validation Rule Suppression](#validation-rule-suppression)

# Running Locally
To ensure you see the same results from TypeSpecValidation in your PR check and `tsv` on your local machine:

1. Merge latest from parent (e.g. `main` or `RPSaaSMaster`) to your PR branch
2. Run locally
   1. `git clean -xdf` (may revert any local changes)
   2. `git pull`
   3. `npm ci`
3. `npx tsv specification/contosowidgetmanager/Contoso.Management`
4. If you are still having problems, try cloning your branch to a new folder, or try on another machine.
5. If the problem can be reproduced on a clean machine, request assistance from the [TypeSpec Discussion](https://teams.microsoft.com/l/channel/19%3A906c1efbbec54dc8949ac736633e6bdf%40thread.skype/TypeSpec%20Discussion?groupId=3e17dcb0-4257-4a30-b843-77f47f1d4121&tenantId=72f988bf-86f1-41af-91ab-2d7cd011db47) teams channel.

# Examples Source and Destination
If you are having problems with diffs from "tsp compile" related to examples, ensure you understand how examples flow from source to destination.

The **source** of examples is under your TypeSpec source code folder, and the **destination** of examples is under the Swagger folder.  The TypeSpec compiler copies from source to destination.  In our sample:
 
* source
  * https://github.com/Azure/azure-rest-api-specs/tree/main/specification/contosowidgetmanager/Contoso.Management/examples/2021-10-01-preview 
* destination
  * https://github.com/Azure/azure-rest-api-specs/tree/main/specification/contosowidgetmanager/resource-manager/Microsoft.Contoso/preview/2021-10-01-preview/examples

If you are changing examples, you must **first** change the copy under your TypeSpec folder, and then run `tsp compile` (or `tsv` which calls `compile`) to update the copies in your Swagger folder.

# Validation Rule Suppression

> For now, only `SdkTspConfigValidation` supports suppression.

Rules can be suppressed via adding `suppressions.yaml`.

## SdkTspConfigValidation Rule Suppression

You can suppress either the entire `SdkTspConfigValidation` rule or sub-rules in the `SdkTspConfigValidation` rule to skip validations of validations of emitter options and parameters in `tspconfig.yaml`.

### Suppress `SdkTspConfigValidation` rule

If you want to skip all validations of emitter options and parameters in `tspconfig.yaml`, you need to suppress `SdkTspConfigValidation` rule by adding or updating `suppressions.yaml` file with the following content in the root folder of your service.

```
- tool: TypeSpecValidation
  paths:
    - /path/to/the/file/you/want/to/suppress
  rules:
    - SdkTspConfigValidation
  reason: the-reason-you-want-to-suppress
```

### Suppress sub rules in `SdkTspConfigValidation` rule

If you want to skip part of the validations of emitter options and parameters in `tspconfig.yaml`, you need to suppress sub-rules in `SdkTspConfigValidation` rule by adding or updating `suppressions.yaml` file with the following content in the root folder of your service.

> for nested option like `package-details: name: "xxx"`, sub rule can be expressed like `options.<emitter-name>.package-details.name`

```
- tool: TypeSpecValidation
  paths:
    - /path/to/the/file/you/want/to/suppress
  rules:
    - SdkTspConfigValidation
  sub-rules:
    - parameters.<key-to-validate>.default
    - options.<emitter-mame>.<key-to-validate>
  reason: the-reason-you-want-to-suppress
```

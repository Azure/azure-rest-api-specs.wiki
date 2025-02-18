## Remaining Work
- ~~Ensure "SignOff" and "TypeSpec" use this casing everywhere~~
  - https://github.com/Azure/azure-rest-api-specs/pull/32682
- Review "ARM Incremental TypeSpec", "ARM Auto SignOff", and "Update Labels"
  - Correctness
  - Performance
- [[ARM Incremental Typespec] Skip check if no files changed match glob `**/resource-manager/**/*.json` (#32649)](https://github.com/Azure/azure-rest-api-specs/issues/32649)

## Issue Queries

```
base:main AND
is:pr AND
is:open AND
(label:ARMAutoSignOffPreview OR
 (label:ARMReview AND
  label:TypeSpec AND
  (-label:SuppressionReviewRequired OR
   label:Approved-Suppression)))
```
https://github.com/Azure/azure-rest-api-specs/issues?q=base%3Amain%20AND%20is%3Apr%20AND%20is%3Aopen%20AND%20(label%3AARMAutoSignOffPreview%20OR%20(label%3AARMReview%20AND%20label%3ATypeSpec%20AND%20(-label%3ASuppressionReviewRequired%20OR%20label%3AApproved-Suppression)))

## Source Code
* ARM Incremental TypeSpec
  * Determines if PR contains only incremental changes to an existing TypeSpec RP
  * https://github.com/Azure/azure-rest-api-specs/blob/main/.github/workflows/arm-incremental-typespec-preview.yaml
* ARM Auto SignOff
  * Combines results of "ARM Incremental TypeSpec", labels, and checks to determine if PR is eligible for auto sign-off
  * https://github.com/Azure/azure-rest-api-specs/blob/main/.github/workflows/arm-auto-signoff-preview.yaml
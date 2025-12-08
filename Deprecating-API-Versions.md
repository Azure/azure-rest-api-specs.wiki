# UNDER CONSTRUCTION

Spec owners are encouraged to remove old preview API versions once they are retired.

## Policies

TO DO: Add link to deprecation policies, e.g. "remove preview specs 180 days after stable".

## Process
1. Open a PR deleting one (or more) previews.  All of:
   1. TypeSpec sources (`*.tsp`)
   2. Example sources (examples closest to `*.tsp` files)
   3. Generated swaggers and examples (`preview/YYYY-MM-DD-preview/**`)
   4. readme.md (remove tags)
2. PR should fail check `Swagger BreakingChange`, but pass all other checks.
3. Request approval following the normal process for breaking changes
   - https://aka.ms/brch
   - email azbreakchangereview@microsoft.com

## Example
* [[widget] Remove preview #39095](https://github.com/Azure/azure-rest-api-specs/pull/39095)
# Goal
Improve reliability, performance, maintainability, portability (the ability to run locally), and "contribute-ability" of the checks run on PRs in this repo.

# Expected outcomes
1. Code for all checks moves out of repo `openapi-alps`, and into repo `azure-rest-api-specs` or `azure-sdk-tools`.
2. All pipelines, jobs, etc. move out of DevDiv DevOps org and into GitHub Actions or the azure-sdk DevOps org.
3. Reduced complexity - Examples: minimize server resources, all tests can be run locally, clear/actionable error messages everywhere

# Tracking
## Owners
- Mike 
  - TypeSpecValidation as ESLint rules ([PR](https://github.com/Azure/azure-rest-api-specs/pull/31909))
  - ARMAutoSignOff ([Issue](https://github.com/Azure/azure-rest-api-specs/issues/32173)) ([Prototype](https://github.com/mikeharder/AzurePipelineTests/tree/main/.github))
  - PR Summary
  - ~~Pipeline-bot~~
    - Included as part of other named checks
  - Swagger Avocado
  - Swagger LintDiff
  - Swagger BreakingChanges
- Wes
  - CredScan
  - PoliCheck
- Daniel
  - ~~SDK azure-resource-manager-schemas~~
  - ~~TypeSpec Validation (ramp up)~~
  - ~~Swagger SpellCheck (ramp up)~~
  - Swagger ApiDocPreview
- Ray
  - SDK azure-sdk-for-* pipelines (SDK automation)
  - Swagger ModelValidation (TBD)
  - Swagger SemanticValidation (TBD)
- APIView
  - ~~[Dozie] Swagger ApiView~~
  - ~~[Albert] TypeSpec ApiView~~

## Victor's List
_"For those about to simplify, we salute you!"_
| Date       | Check                                                     | Gladiator |
| ---------- | --------------------------------------------------------- | --------- |
| 10/9/24    | SDK azure-resource-manager-schemas                        | Daniel    |
| 10/25/2024 | TypeSpec Validation (perf improvements and GHA migration) | Daniel    |
| 11/13/24   | Armstrong Validation                                      | Mike      |
| 11/13/24   | Swagger ApiView                                           | Dozie     |
| 12/11/24   | TypeSpec ApiView<br>- Disable in openapi-alps             | Albert    |
| 12/11/24   | Add-label, update-labels composite actions                | Mike      |
| 1/8/25     | SDK Suppression Labels ([PR](https://github.com/Azure/azure-rest-api-specs/pull/31878)) | Jack + Ray |
| 1/8/25     | Swagger SpellCheck                                        | Daniel    |

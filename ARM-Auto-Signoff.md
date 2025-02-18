## Issue Queries

```
base:main AND
is:pr AND
is:open AND
(label:ARMAutoSignoffPreview OR
 (label:ARMReview AND
  label:TypeSpec AND
  (-label:SuppressionReviewRequired OR
   label:Approved-Suppression)))
```
https://github.com/Azure/azure-rest-api-specs/issues?q=base%3Amain%20AND%20is%3Apr%20AND%20is%3Aopen%20AND%20(label%3AARMAutoSignoffPreview%20OR%20(label%3AARMReview%20AND%20label%3ATypeSpec%20AND%20(-label%3ASuppressionReviewRequired%20OR%20label%3AApproved-Suppression)))

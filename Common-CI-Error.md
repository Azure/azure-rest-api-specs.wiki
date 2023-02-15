# Duplicated Schema
## What is duplicated schema
You can find it in SDK generation report like:
![image](https://user-images.githubusercontent.com/70930885/217412734-13d4a238-8569-40a4-9394-d0d5e4bc24cd.png)

## Why does it happen
When one tag includes two or more files and each file define model with same name, SDK generator will report the error. For example, in [Tag: pacakge-2021-08](https://github.com/Azure/azure-rest-api-specs/tree/main/specification/alertsmanagement/resource-manager#tag-package-2021-08), both of [2021-08-08/AlertProcessingRules.json](https://github.com/Azure/azure-rest-api-specs/blob/48c0c2036efcf0ccae7c0592a597699aac75ec4d/specification/alertsmanagement/resource-manager/Microsoft.AlertsManagement/stable/2021-08-08/AlertProcessingRules.json#L392-L399) and [2021-07-22-preview/PrometheusRuleGroups.json](https://github.com/Azure/azure-rest-api-specs/blob/48c0c2036efcf0ccae7c0592a597699aac75ec4d/specification/alertsmanagement/resource-manager/Microsoft.AlertsManagement/preview/2019-05-05-preview/ActionRules.json#L536-L543) define `ErrorResponse` so that SDK has to generate two model with same name. This kind of behavior does not correspond with SDK guideline so SDK generator reports error.

## How to fix it
### solution 1
If the definition is common definition like `ErrorResponse`, please [use common reference directly](https://github.com/Azure/azure-rest-api-specs/blob/48c0c2036efcf0ccae7c0592a597699aac75ec4d/specification/alertsmanagement/resource-manager/Microsoft.AlertsManagement/preview/2021-07-22-preview/PrometheusRuleGroups.json#L55).

### solution 2
Extract common definition in another file, then refer to it in original file. For example, [Microsoft.Web/stable/2022-03-01/ResourceProvider.json](https://github.com/Azure/azure-rest-api-specs/blob/main/specification/web/resource-manager/Microsoft.Web/stable/2022-03-01/ResourceProvider.json#L868) and [Microsoft.Web/stable/2022-03-01/ResourceProvider.json#L1284](https://github.com/Azure/azure-rest-api-specs/blob/3e6f238a1f74d77ba6970f297c77995a9f1f374e/specification/web/resource-manager/Microsoft.Web/stable/2022-03-01/ResourceProvider.json#L868) are included in [tag-package-2022-03](https://github.com/Azure/azure-rest-api-specs/tree/main/specification/web/resource-manager#tag-package-2022-03) that both of the files need `AppServiceEnvironment`. To avoid duplicated schema, author defines it in common file [Microsoft.Web/stable/2022-03-01/CommonDefinitions.json](https://github.com/Azure/azure-rest-api-specs/blob/main/specification/web/resource-manager/Microsoft.Web/stable/2022-03-01/ResourceProvider.json#L1284) and let other files refer to the definition.

### solution 3
If you do need to use different definitions, rename the model names such as add a prefix to avoid duplicated schema issue.
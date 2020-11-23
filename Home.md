> **Note:** Additional documentation specific to Azure employees can be found at https://github.com/Azure/azure-rest-api-specs-pr/wiki
## Overview

This repository (Azure/azure-rest-api-specs) is the canonical source for [Open API Specs (e.g. Swagger)](https://swagger.io) reflecting Azure services. This wiki attempts to document answers to frequently asked questions and commonly held concerns.

## Branch Strategy

As a Microsoft employee and contributor to an Azure REST API Spec, you're welcome to create/push to branches in this repository. To register as a contributor please join the following GitHub team: [azure-rest-api-writers](https://repos.opensource.microsoft.com/azure/teams/azure-rest-api-writers). PRs to branches you create will not automatically be reviewed by the Swagger Review team.

A handful of branches are protected, and require special authorization for push operations. `master` in the public repository may only be merged to by Swagger Reviewers, and the `master` branch in the private repository may never be merged to. If you feel your branch needs to be protected, reach out to adxsr@microsoft.com to have the appropriate permissions applied.

## Related Projects

The Open API Specs that are found in this repository may be used for whichever purposes you find useful, with whichever tools you find helpful. The best way to take advantage of these documents is to use the AutoRest generated libraries in an ever-expanding number of languages and environment. Below, you can find an abbreviated list of Azure repositories which are useful when attempting to use Azure services:

- AutoRest (https://github.com/Azure/autorest)
- Azure CLI (https://github.com/Azure/azure-cli)
- Azure PowerShell (https://github.com/Azure/azure-powershell)
- Azure SDK for Go (https://github.com/Azure/azure-sdk-for-go)
- Azure SDK for Java (https://github.com/Azure/azure-sdk-for-java)
- Azure SDK for JavaScript (https://github.com/Azure/azure-sdk-for-js)
- Azure SDK for .NET (https://github.com/Azure/azure-sdk-for-net)
- Azure SDK for PHP (https://github.com/Azure/azure-sdk-for-php)
- Azure SDK for Python (https://github.com/Azure/azure-sdk-for-python)
- Azure SDK for Ruby (https://github.com/Azure/azure-sdk-for-ruby)

## Directory Structure

The structure of the directory should strictly follow these rules:

1. **Profile**: The profile holder contains the profiles' definition MD files. these files will contain information and references to the snapshots of the RPs' Resource types or Dataplane API versions that represent a specific profile.

2. **Specification**: This folder the is root folder for all Specs (Management and Dataplane) related docs. 

3. **<RP-Name>** Folders - each RP will have a seperate folder

4. **'resource-manager' and 'data-plane' Folders**: the RPs can put specs in one of two categories: `resource-manager` (for ARM resources) and `data-plane` (for everything else) . The autorest configuration file (`readme.md`) for the RP should be inside this folder 
4. **'stable' and 'preview' Folders**: A spec has to be under one of two categories\folders "stable" or "preview". 
    * **Stable Swagger under the Stable Folder:** a swagger that completely and accurately describes a specific stable API version. A stable API version is subject to Azure’s versioning and breaking change rules. After merging a stable Swagger into this repo any future PR\Change should NOT violate Azure’s versioning and breaking change guidelines and will be reported on otherwise.

    * **Preview Swagger under the 'preview' Folder:** a swagger that accurately describes a specific preview or stable API version. Breaking changes or deletion of such a swagger are acceptable. 
    
4. **API versions**: this folder will be the direct child of the category folder. there will be one such folder per resource type or data-plane service version. This folder will contain the OpenAPI validation Specs (Swaggers previously) and the examples folder. 

6. **Examples**: the example folder will contain the x-ms-examples files. it will reside under the APIs or Resources' version folders as different APIs or Resource types version can have different examples. 

7. **Notes**: 
    - folder names should be singular (ie, 'profile' not 'profiles' ) -- this removes ambiguity for some non-english speakers. 
    - generic folder names should be lower-case
    - proper-name/product name/namespace folders can be PascalCased (ie, "KeyVault")
    - files are whatever case you think is good for your soul.


The structure should appear like so:
```bash
.
\---specification
|    +---automation
|    |   \---resource-manager
|    |   |   \---Microsoft.Automation
|    |   |       \---stable
|    |   |           +---2015-10-31
|    |   |           |   \---examples
|    +---batch
|    |   +---data-plane
|    |   |   \---Microsoft.Batch
|    |   |       \---stable
|    |   |          +---2015-12-01.2.2
|    |   |          +---2016-02-01.3.0
|    |   |       \---preview
|    |   |          +---2016-07-01.3.1
|    |   |          +---2017-01-01.4.0
|    |   |          |   \---examples
|    |   +---resource-manager
|    |   |    \---Microsoft.Batch
|    |   |         \---stable
|    |   |           +---2015-12-01
|    |   |           +---2017-01-01
|    |   |           |   \---examples
|    |   |         \---preview
|    |   |           +---2017-05-01
|    |   |           |   \---examples
|    +---billing
|    |    +---resource-manager
|    |    |    \---Microsoft.Billing
|    |    |        \---preview
|    |    |          +---2017-02-27-preview
|    |    |          |   \---examples
|    |    |          +---2017-02-27-preview.1
|    |    |          |   \---examples
|    |    |          +---2017-04-24-preview
|    |    |          |    \---examples
```

Currently, the specifications are expected to be in Swagger JSON format

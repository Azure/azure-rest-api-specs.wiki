## Overview

Going in to new year, there are some refinements that we'd like to roll-out to the Azure REST API Specs repositories. Our goal with these changes is to eliminate confusion for folks who are contributing to and consuming the assets here.

| Action                                              | Date of Change      | Complete |
| --------------------------------------------------- |:-------------------:|:--------:|
| Stop accepting PRs for the year                     | December 20th, 2017 | False    |
| [Restore default branch to `master`](https://github.com/Azure/azure-rest-api-specs/wiki/December-2017-Refactoring#restoring-master)                  | December 21st, 2017 | False    |
| [Begin mirroring `master` between public and private](https://github.com/Azure/azure-rest-api-specs/wiki/December-2017-Refactoring#developing-swaggers-in-private) | December 21st, 2017 | False    |
| [Preview & Stable branches added to the repository](https://github.com/Azure/azure-rest-api-specs/wiki/December-2017-Refactoring#stable-and-preview)   | December 21st, 2017 | False    |

## Restoring `master`

The changes described below are scheduled to be made on: **December 21st, 2017**

In a previous refactor of our repository, for reasons not needing to be discussed here, the `master` branch needed to stay in the older format. To accomodate this, we moved the default branch of our repositories to `current`. While it was necessary at the time, it has caused a lot of confusion. That requirement is no longer in place, and we'd like to eliminate some of the noise introduced by deviating from the Git norm of having the default branch be named `master`.

To do this, we're going to merge the `current` and `master` branches, allowing people targeting either, to [fast-forward](https://git-scm.com/docs/git-merge/2.14.2#git-merge---ff-only) their changes. Once we've made the merge, we'll stop accepting contributions to `current`, and will update each of the open PRs targeting `current` to instead target `master`.

### Changes in Private `current` not yet in Public `current`

While Git history is very different, the contents of the `current` branches between the public and private repositories are largely the same. However for the residual differences that do exist, we will work with the corresponding service teams on a base-by-case basis to migrate their changes to the new model as appropriate.

## Developing Swaggers in Private

The changes described below are scheduled to be made on: **December 21st, 2017**

Today, we're pretty nonchalant about where we will accept contributions to Swagger documents. While that has lead to amazing flexibility for our contributors, it has muddied the waters between the public and private repositories. Our goal is to establish an easy and simple process which enables private development and review, until new features have been announced and we can publish the changes into the public branch.

### Branch Creation

Teams developing Swaggers in private will still be able/faciliated to do so from a private Fork, if that is the vector they choose.

However, working out of a fork can require independent configuration of GitHub permissions and CI/CD systems. For some, that overhead is prohibitive or undesirable. To facilitate teams meeting this description, at their request, we will create branches in the private repository. With those branches present, they will be able to send PRs for internal development.

### Doing Work in Private

Once a branch is created in the private repository, teams are welcome to use it for active development of their Swagger. PRs against the branch that was created for you can come from individuals' forks and will not be subject to the review processes that are needed to get changes into the `master` branches.

### Making Private Changes Public

All swaggers that are developed for the Azure SDKs, CLIs, and Modules, will be made public and maintained in the public eye. This commitment to the Open Source community and process is key to our success, and something we look to continue. Until Azure services have been announced, it makes sense to develop them in private, but there is a time for every Service where it must become public. When that time comes, the changes that have been made in the private repository must be sheparded into the public repository. There are multiple vectors for these changes:

  1. *Completed Swaggers were developed in private and are now ready to be included in `master`:* When teams would like their work to be made public after it is complete, they will sumbit a PR to the `master` branch in the private repository. Once the relevant reviews have all been completed, and it would be ready to merge into the `master` branch, the team in charge of the Azure REST API Specs repository will pull the changes into the public repository. The PR will then be complete, and subsequently closed.
  1. *Incomplete Swaggers can be moved into the public eye, further development will happen in the public repository:* Should a team have its product announced in the middle of development, the team in charge of the Azure REST API Specs repository will pull and push the changes from the private repository into the public repository. Future contributions should be made in the public repository, and when it is time to include those changes in `master` a PR can be opened in the public repository as usual.

## Stable and Preview

The changes described below are scheduled to be made on: **December 21st, 2017**

Today, we do not have a robust mechanism for differentiating to customers which Swaggers and API Versions should be considered available for general consumption and which should be considered preview quality. It has lead to a few incidents where Swaggers that were not yet ready get included in SDKs' code generation. The new structure should also allow for syndication of SDL preview builds. To address this, we're going to tweak the structure of the `specification` directory to include `stable` and `preview` directories for each RP. 

e.g.

  `https://github.com/Azure/azure-rest-api-specs/blob/current/specification/automation/resource-manager/Microsoft.Automation/2015-10-31/webhook.json`

  would become:

  `https://github.com/Azure/azure-rest-api-specs/blob/current/specification/automation/resource-manager/Microsoft.Automation/stable/2015-10-31/webhook.json`

  When a Swagger is ready to be considered stable, a PR should be submitted by the service team **moving** the API-Version directory from the `preview` directory to the `stable` directory and modifying any tags in the `README.md` file associated with their service.
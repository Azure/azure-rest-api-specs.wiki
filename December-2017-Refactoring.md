## Overview

Going in to new year, there are some refinements that we'd like to roll-out to the Azure REST API Specs repositories. Our goal with these changes is to eliminate confusion for folks who are contributing to and consuming the assets here.

| Action                                              | Date of Change      | Complete |
| --------------------------------------------------- |:-------------------:|:--------:|
| Stop merging PRs for the year                     | December 22nd, 2017 | False    |
| [Restore default branch to `master`](https://github.com/Azure/azure-rest-api-specs/wiki/December-2017-Refactoring#restoring-master)                  | December 28th, 2017 | False    |
| [Begin mirroring `master` between public and private](https://github.com/Azure/azure-rest-api-specs/wiki/December-2017-Refactoring#developing-swaggers-in-private) | December 28th, 2017 | False    |
| [Preview & Stable branches added to the repository](https://github.com/Azure/azure-rest-api-specs/wiki/December-2017-Refactoring#stable-and-preview)   | December 28th, 2017 | False    |

## Restoring `master`

The changes described below are scheduled to be made on: **December 28th, 2017**

In a previous refactor of our repository, for reasons not needing to be discussed here, the `master` branch needed to stay in the older format. To accomodate this, we moved the default branch of our repositories to `current`. While it was necessary at the time, it has caused a lot of confusion. That requirement is no longer in place, and we'd like to eliminate some of the noise introduced by deviating from the Git norm of having the default branch be named `master`.

To do this, we're going to merge the `current` and `master` branches, allowing people targeting either, to [fast-forward](https://git-scm.com/docs/git-merge/2.14.2#git-merge---ff-only) their changes. Once we've made the merge, we'll stop accepting contributions to `current`, and will update each of the open PRs targeting `current` to instead target `master`.

### What's happening to my Open PRs or Swaggers already checked into the Private Repo???
- Open PRs: open PRs will be adjusted from our side to target the new branches in both the private and public repos.
- Swaggers checked into Private Repo's "Current" branch: the current branch will NOT be deleted, when you're ready to go to public simple send a PR with your changes to the "master" branch of the public repo.


## Developing Swaggers in Private

The changes described below are scheduled to be made on: **December 28th, 2017**

As of the date mentioned above we will no longer allow changes to be merged into the default branch of the private repo. as this has caused stale data to be buried in the private repo and in some cases accidental slippage of data into the public repos especially with specs for services maintained by multiple contributors.

### Doing Work in Private

There are two supported modes of swagger authoring:

1. Forks: Teams developing Swaggers in private will still be able/faciliated to do so from a private Fork, if that is the vector they choose. however the validation suite running in our repos branches would not be available by default.

2. Feature Branches: for teams working in a group on authoring swagger creating feature branches and collaborating on them might be the best approach. at their request to the ADX Swagger Reviewers <adxsr@microsoft.com> alias, we will create specific feature branches in the private repository and empower them to merge their Dev PRs on these branches. PRs against the feature branch that was created for you can come from individuals' forks and will not be subject to the ADX review processes that are needed to get changes into the `master` branches. The CI validation tools will be available automatically which will help the teams fix their validation errors in advance before the final review.

### Ready to review your Swagger in the Private repo

there are two stages of reviews depending on the state of your spec:

1. Initial ARM\API board review: since this is in early stages you can do this review from your fork or feature branch.

2. once you've addressed the initial feedback and completed developing your swagger, send a PR from your feature branch against the Master branch of the private repo. ADX and ARM team we will review that PR and Approve it however we will NOT be merging it and when you ready to go Public with your feature you'll need to follow the steps in the next section.

### Making Private Changes Public

There is a time for every Service where it must become public. When that time comes, the changes that have been made in the private repository must be shepared into the public repository. 

When teams would like their work to be made public after it is complete, they will sumbit a PR to the `master` branch of the Public repository. if they have already reviewed and got a PR approved for their updates in the private repo then they should reference that PR, this way no further reviews will be required, given that the changes are identical in the two PRs.

## Stable and Preview

The changes described below are scheduled to be made on: **December 28th, 2017**

Today, we do not have unified mechanism for differentiating to customers between Preview Swagger and Stable swaggers.

* **Stable Swagger:** a swagger that completely and accurately describes a specific Stable API version. A stable API version is subject to Azure’s versioning and breaking change rules and any change on this API version which will have impact of the swagger should not violate Azure’s versioning and breaking change guidelines. 

* **Preview Swagger:** a swagger that accurately describes a specific Preview or Stable API version. Breaking changes or deletion of such a swagger are acceptable. 

To address this, we're going to tweak the structure of the `specification` directory to include `stable` and `preview` directories for each RP. 

e.g.

  `https://github.com/Azure/azure-rest-api-specs/blob/current/specification/automation/resource-manager/Microsoft.Automation/2015-10-31/webhook.json`

  would become:

  `https://github.com/Azure/azure-rest-api-specs/blob/current/specification/automation/resource-manager/Microsoft.Automation/stable/2015-10-31/webhook.json`

  When a Swagger is ready to be considered stable, a PR should be submitted by the service team **moving** the API-Version directory from the `preview` directory to the `stable` directory and modifying any tags in the `README.md` file associated with their service.
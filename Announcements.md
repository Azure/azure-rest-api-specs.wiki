# November 7th, 2018

MSFT employees can try out our new experience at [OpenAPI Hub](https://aka.ms/openapihub) - one location for using our validation tools and finding your workflow.

# February 7th, 2018 10:43 a.m.
## `current` Deleted

In accordance with our plan, and after a successful scream test, we've deleted the `current` branch from this repository.

# February 5th, 2018 12:12 PM PST
## Scream Test
As announced below, we are in the middle of a scream test, where the `current` branch is deleted. If you encounter any trouble, please reach out to @marstr or @salameer.
 
# January 24th, 2018 1:29 PM PST
## Action Required

On Wednesday, February 7th, 2018 the branch `current` will be deleted from the public Azure Specs repository (https://github.com/Azure/azure-rest-api-specs). Any tools that rely on the presence of the `current` branch must be updated.

### Who?

Maintainers/owners of tools relying on the `current` branch will need to update them to target `master` instead.

Most swagger editors should be unimpacted. A small number of people will have Git start reporting the error, “fatal: Couldn't find remote ref current”.

### What? When?

On February 7th, 2018, the `current` branch will be deleted from the public Azure REST API Specs repository. Before that, on Monday February 5th, we will conduct a scream test by deleting the `current` branch during business hours.

### Why?

In December 2017, we refactored the specs repositories. One of those changes was to start working out of `master` again. In order to allow for a transition period, we ensured that `current` continued to be advanced and it is currently a duplicate of `master`. That redundancy stands to create some confusion, and we’d like to get back to having one clear source of truth as soon as possible. These changes are not being applied to the private repository, because there continue to be a lot of changes in the private `current` branch that haven’t made their way into one of  the supported branches yet.

### Where?

This change will only occur in the public repository (https://github/Azure/azure-rest-api-specs). For now, the private repository (https://github.com/Azure/azure-rest-api-specs-pr) will not be impacted.

# December 14th, 2017 

While you're away for the holiday season, we're going to be making a few improvements to the Azure REST API Specs repository:

  - We will stop merging PRs until the new year starting on **6:00 p.m. December 20th, 2017**.
  - Starting on **December 21st, 2017**, we will be restoring `master` as the default branch for this repository.
    - All open PRs will automatically be updated to target `master` instead of `current`.
    - We will stop accepting contributions to the `current` branch.
  - On **December 21st, 2017**, we will merge a refactoring of this repository where we introduce `preview` and `stable` directories to differentiate Swaggers and services that are ready for General Availability and those that are not yet.
  - Beginning **December 21st, 2017**, the `master` branch in the private repository will become a read-only copy of the `master` branch in the public repository.

For more information about this project, please see [December 2017 Refactoring](https://github.com/Azure/azure-rest-api-specs/wiki/December-2017-Refactoring).
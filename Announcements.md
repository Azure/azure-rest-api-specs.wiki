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

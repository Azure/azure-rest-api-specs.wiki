## Overview
This wiki contains some (but not all) documentation for the repo.  Documentation updated frequently lives in the wiki, while documentation updated less often lives here:

1. https://eng.ms/docs/products/azure-developer-experience
2. https://github.com/Azure/azure-rest-api-specs/tree/main/documentation 

## Editing
The wiki can be edited using the GitHub UI (click "Edit" or "New Page"), or by cloning and pushing changes directly.  Unfortunately there is no way to make a Pull Request to the wiki repo.

1. `git clone https://github.com/azure/azure-rest-api-specs.wiki.git`
2. Make changes
3. `git push` your changes to `master`
   * Branch must be named `master`, not `main`.  The GitHub Wiki code appears to hardcode `origin/master` instead of using `origin/HEAD`.

## Old Content
Content prior to 6/20/24 was moved to branch `master-backup`, which can be viewed using `git` but not the GitHub Wiki UI.
## Running Locally
To ensure you see the same results from TypeSpecValidation in your PR check and `tsv` on your local machine:

1. Merge latest from parent (e.g. `main` or `RPSaaSMaster`) to your PR branch
2. Run locally
   1. `git clean -xdf` (may revert any local changes)
   2. `git pull`
   3. `npm ci`
3. `npx tsv ...`
4. If you are still having problems, try cloning your branch to a new folder, or try on another machine.
5. If the problem can be reproduced on a clean machine, request assistance from the [TypeSpec Discussion](https://teams.microsoft.com/l/channel/19%3A906c1efbbec54dc8949ac736633e6bdf%40thread.skype/TypeSpec%20Discussion?groupId=3e17dcb0-4257-4a30-b843-77f47f1d4121&tenantId=72f988bf-86f1-41af-91ab-2d7cd011db47) teams channel.

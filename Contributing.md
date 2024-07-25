## Prerequisites
- LTS version of NodeJS
  - Linux/MacOS
    - Install https://github.com/nvm-sh/nvm
    - `nvm install --lts`
  - Windows
    - Install https://github.com/coreybutler/nvm-windows
    - `nvm install lts`

## Install toolchain
- Run `npm ci` from repo root
- Installs the correct versions of all JS tool packages (e.g. `@typespec/compiler`)

## Update toolchain
- Merge latest from your target branch (e.g. `main`, `RPSaaSMaster`) to your source branch
- Run `npm ci` again
- If errors or incorrect tool versions, ensure no uncommitted changes, then run `git clean -xdf` to remove all old files, and try again

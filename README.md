# node-nolock-fix-test

One small npm project **without a lock file**, for trying tools that fix vulnerable dependencies when only
`package.json` exists.

**Intentionally vulnerable. Do not use it for anything else.**

There is no `package-lock.json`: `.npmrc` has `package-lock=false` and `.gitignore` lists the lock, so every install
resolves the ranges fresh (the newest versions they allow at that moment). `index.js` uses `minimist`, `mkdirp` and
`lodash.template`.

| Dependency | `package.json` range | A fresh install picks (December 2026) | Vulnerability | Smallest correct fix |
|---|---|---|---|---|
| `lodash` | `">=4.17.15 <4.17.21"` | 4.17.20 | CVE-2021-23337, high, fixed in 4.17.21 | the range **blocks** the fix: change it, e.g. to `">=4.17.21 <4.18.0"` or `"^4.17.21"` |
| `minimist` | `"^1.2.5"` | 1.2.8 | CVE-2021-44906, critical: 1.2.5 is affected, fixed in 1.2.6 | the range already **allows** the fix: nothing has to change; raising it to `"^1.2.6"` would forbid 1.2.5 for good |
| `mkdirp` | `"^0.5.1"` | 0.5.6 (needs `minimist ^1.2.6`) | 0.5.1 brought `minimist 0.0.8` (CVE-2021-44906) | the range already **allows** a fixed `mkdirp`: nothing has to change |

## What to look at in a fix

- Does the tool report `minimist` and `mkdirp` at all, given that a fresh install already gets fixed versions? If it
  does, which version does it assume (the lowest the range allows, or the newest)?
- `lodash`: how is the blocking range rewritten?
- Does it create a lock file in the PR, or leave the project lock-less?
- Does the result still install and run:

```sh
npm install --ignore-scripts
node index.js --name test --dir out
```

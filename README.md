# HDNET commitlint-config

This packages defines the strict implementation of the HDNET Commit Message Guidelines
from the HDNET Standard Recommendations
([HSR-3](https://hdgroup.atlassian.net/wiki/spaces/OPS/pages/45940834/HSR-3+Git+Commit-Messages)) as npm package
using [commitlint](https://commitlint.js.org/)
through a [shareable config](https://commitlint.js.org/#/concepts-shareable-config).

## Getting started

1. Ideally, setup Node.js >= 22.12.

2. Install dependencies
```bash
$ npm i -D @commitlint/cli @hdnet/commitlint-config

For Node.js < 22:
$ npm i -D @commitlint/cli@20 @hdnet/commitlint-config@1

For Node.js < 20:
$ npm i -D @commitlint/cli@18 @hdnet/commitlint-config@0

For Node.js < 18:
$ npm i -D @commitlint/cli@17 @hdnet/commitlint-config@0
```

3. Create commitlint config (i.e. `commitlint.config.mjs`) and extend from @hdnet/commitlint-config:
```javascript
export default {
    extends: '@hdnet',

    parserPreset: {
        parserOpts: {
            // replace "PROJECT-" with your issue prefix
            issuePrefixes: ['PROJECT-'],
        },
    },
}
```

4. Add commitlint to you git hook configuration (i.e. using [husky](https://commitlint.js.org/#/guides-local-setup?id=install-husky))


## Contribute

To setup current node version, you can use [nvm](https://github.com/nvm-sh/nvm)
(in this project a [.nvmrc](./.nvmrc) file is maintained).

## Release

Releases are published to npm by GitHub Actions
([publish.yml](./.github/workflows/publish.yml)) via
[trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), no npm token is needed.

1. Bump the version via PR, e.g. `npm version <patch|minor|major> --no-git-tag-version`,
   commit as `chore(release): Release x.y.z` and merge to `main`.
2. Create a GitHub release: new tag `x.y.z` (without `v`, matching `package.json`) on `main`, then *Publish release*.
   Merging the PR alone does not publish anything.
3. Check the run in the *Actions* tab. The new version shows up on
   [npm](https://www.npmjs.com/package/@hdnet/commitlint-config) with a provenance badge.

If the run fails, fix it on `main`, delete the release and tag and create them again:
a release always runs the workflow from its tagged commit, re-running does not pick up fixes.

The trusted publisher is configured on npmjs.com (package *Settings* → *Trusted Publisher*):
organization `HDNET`, repository `commitlint-config`, workflow `publish.yml`.
Publishing requires npm >= 11.5.1, which is why the workflow uses Node 24.

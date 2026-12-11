# pi-package-template

A template for Pi packages published to npm. It has CI, releases on a tag push through npm
trusted publishing with provenance, Dependabot, and a test that installs the packed tarball
and loads it in Pi.

## Start a new package

1. On GitHub, choose **Use this template** (or `gh repo create <name> --template JangMan-J/pi-package-template --public --clone`).
2. In the new clone:

   ```sh
   npm install
   npm run init-package -- --description "What the package does"
   npm run check
   ```

   The template carries no versions. `init-package` sets the npm name (default: the
   repository name), `repository`, `homepage`, `bugs`, and this title, then installs the
   current Pi and TypeScript. It installs `pi-ai` and `typebox` at the versions that Pi
   itself uses, and derives the floors from what it installed: the `pi-coding-agent` peer
   range and `engines.node`. npm provenance fails when `repository` does not match the
   repository that publishes. Commit the `package-lock.json` it creates; CI installs from
   it.
3. Write the extension in `src/`, update this README, and set the version you want to
   release first in `package.json`. Commit, push, and wait for CI to go green.
4. Preview the one-time setup, then run it in an interactive terminal. The preview works while signed out of npm.

   ```sh
   npm run bootstrap:npm -- --dry-run
   npm run bootstrap:npm -- --with-cleanup
   ```

   The real run checks `npm whoami` and opens npm's web login if your session is missing or
   expired. npm asks you to approve the GitHub publisher link. CI publishes the first stable release.
   `--with-cleanup` then uses the same npm login to reject the staged `0.0.0-bootstrap` and
   remove the public `0.0.0-stage` placeholder. Each pending cleanup action can require
   its own approval. On a headless machine, open npm's approval links on another device.

   To defer cleanup, use `npm run bootstrap:npm` for the first release. Once a stable version
   is published, `npm run bootstrap:npm -- --cleanup` needs only your npm login.
   Setup continues as soon as npm accepts the private stage. Leave the throwaway pending so
   an interrupted run can reuse it.
   If you already approved the publisher link, resume with `npm run bootstrap:npm -- --from 3`
   and add `--with-cleanup` if you want cleanup in the same run.

## Release

```sh
npm version patch        # or minor / major: bumps package.json, commits, and tags vX.Y.Z
git push --follow-tags   # the tag runs .github/workflows/publish.yml
```

The publish workflow runs CI, checks the tag against `package.json`, publishes the exact
tarball CI tested, and checks npm's SHA-512 checksum and GitHub provenance before creating
the GitHub release. A rerun can finish a release whose upload already succeeded.

Optional hardening, once the first release is out: on npmjs.com, under the package's
**Settings > Publishing access**, choose *Require two-factor authentication and disallow
tokens*. CI still publishes through the trusted publisher.

## Development

The Pi core packages and `typebox` are peer dependencies, because Pi provides them at
runtime. Their exact dev pins make the tests run against what that Pi provides. CI reads
its floors from `package.json`: it tests the `engines.node` floor, the current LTS, and
the newest Node, plus the lowest Pi the peer range allows. Dependabot keeps the pins
current; `npm run init-package -- --refresh` moves them, and the floors, to today's
versions in one step. CI skips the template repository itself, which has no toolchain.

```sh
npm run check        # type checker and tests
npm run smoke:pack   # pack, install the tarball, and load it in Pi
```

## License

MIT. See `LICENSE`.

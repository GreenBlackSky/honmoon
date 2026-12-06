# Publishing Honmoon and building the apps on GitHub

Set up: Honmoon is published on npmjs.com, publicly, and GitHub publishes
each new version (`.github/workflows/publish.yml`, through trusted
publishing). Mira, Rumi and Zoey install it from there, test every push and
deploy to Firebase Hosting on their own version tags. This page is how it
works and how it was set up.

The package is called **`@greenblacksky/honmoon`**. The scope (`@greenblacksky`)
is your account name in lowercase, and the engine keeps its own name after
the slash.

## Why publishing is needed at all

In the local workspace, `@greenblacksky/honmoon` is linked straight to
the `honmoon/` folder. GitHub builds each repo on a
fresh, empty machine that has only *that one repo*. There, `mira` asks for
`@greenblacksky/honmoon ^0.4.0` and npm has nowhere to find it.

Publishing fixes that. You upload a numbered copy of Honmoon to a package
registry, and every app installs it from there.

Nothing changes locally. The workspace still links the local folder, as
long as its version fits the range the apps ask for.

## Where: npmjs.com (public) or GitHub Packages (private)

| | **npmjs.com**, public | **GitHub Packages**, private |
|---|---|---|
| Who can install | anyone, no login | only you and repos you allow |
| Installing on GitHub | nothing to set up | a token and a per-repo permission |
| Account | a free npmjs.com account | your GitHub account |
| Scope must match | your **npm** username (or an npm org) | your **GitHub** username |
| Cost | free for public packages | free within the plan's limits |

For a public package, use **npmjs.com**. GitHub Packages asks for a login
even to install *public* packages, so it adds work and gives nothing back.

### Before the first public release

- **npm account:** create one on npmjs.com named `greenblacksky`, so the
  `@greenblacksky` scope is yours. (If that name is taken, create a free
  npm *organisation* called `greenblacksky` instead. Either one owns the
  scope.)
- **Licence:** done. Honmoon is MIT (`LICENSE`, and `"license": "MIT"`
  in `package.json`).
- **Anything private:** everything in `src/lib` becomes readable by
  anyone, forever. Published versions can't really be taken back.
- **Name check:** the HUNTR/X nod is only in names and the README, with no
  art, logos or quotes, so it's fine as it is.

### Changes to `honmoon/package.json`

```jsonc
{
  "name": "@greenblacksky/honmoon",
  // "private": true,          ← remove: npm refuses to publish private packages
  "license": "MIT",            // already set
  "repository": {
    "type": "git",
    "url": "git+https://github.com/GreenBlackSky/honmoon.git"
  },
  "publishConfig": { "access": "public" }   // scoped packages are private by default
}
```

## What gets published

Honmoon's `package.json` points at the TypeScript and Svelte source in
`src/lib`, and the apps' Vite build already compiles that source on the fly.
The simplest choice is to publish the source just as it is. The app build
on GitHub then does what it already does here. (Many Svelte libraries ship
`.svelte` source the same way.) The `files` field already limits the upload
to `src/lib`.

The other choice is `npm run package`, which writes compiled JavaScript to
`dist/`. Then `exports` would have to point at `dist/` for the published
copy but at `src/lib` for local work, and that's easy to get wrong. Keep it
for later, if a published copy ever needs to work outside Vite.

To see exactly what would be uploaded, without uploading anything:

```
npm pack --dry-run
```

## The pipeline: GitHub Actions

GitHub Actions runs a script on a fresh Linux machine whenever something
happens in a repo (a push, a tag, a pull request). The script is a YAML
file in `.github/workflows/`. Think of it as a `Makefile` that GitHub runs
for you and reports on with a ✓ or ✗ next to each commit.

Every repo has the same two kinds of workflow:

```
honmoon repo                           each app repo (mira, rumi, zoey)
────────────                           ───────────────────────────────
push to any branch (test.yml)          push to any branch (test.yml)
  → format check, lint, check, test      → install @greenblacksky/honmoon from npm
                                         → format check, lint, check,
                                           build, Playwright tests
                                       pull request (firebase-hosting-pull-request.yml)
                                         → build, deploy a temporary preview site
tag v0.5.0 (publish.yml)               tag v1.3.0 (release.yml)
  → the tests again                      → the tests again
  → the commit must be on main           → the commit must be on main
  → the tag must match package.json      → build, deploy dist/ to the live site
  → publish @greenblacksky/honmoon 0.5.0
```

In every repo a ruleset on `main` asks for a pull request and lets it merge
only when the **Tests** check is green. (The ruleset screen offers a check
only after it has run once, so push `test.yml` before creating the
ruleset.) Tags aren't covered by it; the workflows' "on main" check is what
stops a tag on an unmerged commit from being published or deployed.

### Releasing a new engine version

`main` only takes pull requests, so the version bump goes through one too.
From the `honmoon` folder:

```
git switch -c release-0.5.0
npm version minor --no-git-tag-version     0.4.1 → 0.5.0 in package.json, no tag yet
git commit -am "0.5.0"
git push -u origin release-0.5.0           open a PR, merge it when Tests is green
git switch main
git pull
git tag v0.5.0
git push origin v0.5.0                     GitHub sees the tag and publishes
```

Use `patch` instead of `minor` for a fix (0.4.1 → 0.4.2). A published
version is permanent: if the tag was wrong, delete the tag, fix things and
tag the next version.

### How a new engine version reaches the apps

Locally the apps use the `honmoon/` folder directly. On GitHub they install
the newest **published** version that fits their range, at the time they
build. So:

- **Patch releases** (0.4.1 → 0.4.2) fit `^0.4.0` and are picked up by the
  next app build. Publishing doesn't rebuild the apps: to put a new patch
  on the live site, tag a new app version or press *Run workflow* on the
  app's Release workflow.
- **Minor releases** (0.4 → 0.5) don't fit: below 1.0, `^0.4.0` means
  0.4.x only. Raise the range in each app (`"@greenblacksky/honmoon":
  "^0.5.0"`) in a PR, then release the app.
- **Order matters.** If an app change needs an engine change, publish
  Honmoon first. Until then the app's tests on GitHub run against the old
  published engine and may fail even though everything works locally.

### Letting GitHub publish: trusted publishing

There's no password or token to store. On npmjs.com, open the package's
*Settings* → *Trusted publishing*, choose GitHub Actions, and enter the
repo (`GreenBlackSky/honmoon`) and workflow file (`publish.yml`). After
that, npm accepts uploads from that workflow only. It also marks each
version with *provenance*, a public note showing which commit it was built
from.

The very first version has to exist before you can open its settings. So
publish `0.4.0` once by hand from your own machine (`npm login`, then `npm publish`
in `honmoon/`), and let GitHub do every release after that. (Trusted
publishing is newish. If npm's screens look different when you set it up,
its documentation has the current steps.)

### The workflow files

The workflows themselves, each with a comment at the top saying what it does:

- `honmoon/.github/workflows/test.yml` and `publish.yml` (`publish.yml`
  calls `test.yml` before publishing).
- In each app: `test.yml`, `release.yml` (calls `test.yml`, then deploys)
  and `firebase-hosting-pull-request.yml`.

The package is public, so the apps need no token or permissions to install
it.

### Deploying to Firebase Hosting

The apps deploy with Firebase's official action,
`FirebaseExtended/action-hosting-deploy`, which uploads `dist/` to the
app's Hosting site. It needs one secret, a Firebase service account key,
saved under the repo's *Settings → Secrets and variables → Actions*. It
never goes in the code.

## If you'd rather keep it private

Use GitHub Packages instead. The differences from the above:

- **package.json:** `"publishConfig": { "registry": "https://npm.pkg.github.com" }`
  instead of `"access": "public"`.
- **Both workflows:** `setup-node` gets
  `registry-url: https://npm.pkg.github.com` and `scope: '@greenblacksky'`.
- **Publish workflow:** needs `packages: write` permission, and
  `NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}` on the `npm publish` step.
- **App workflows:** need `packages: read`, and the same `NODE_AUTH_TOKEN`
  on `npm install`.
- **Access:** on GitHub, open the package → *Package settings* →
  *Manage Actions access* → add `mira`, `rumi` and `zoey`.

## Things to know

- **No lock file on GitHub.** The workspace's single `package-lock.json`
  lives in `apps/`, which isn't in any repo, so GitHub runs `npm install`
  without one. Versions can drift slightly from the ones installed locally. The
  tools are pinned to exact versions in each `package.json`, so the risk is
  small.
- **Published versions are permanent.** You can't re-publish `0.5.0` with
  different contents. Bump to `0.5.1` instead.

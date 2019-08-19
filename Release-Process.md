# Summary
Our release process is assisted by scripts in the `package.json`. Release consists of bumping the version number, building the minified script, and deploying the minified script to [AWS S3](https://console.aws.amazon.com) which will serve our package through Cloudfront to `cdn.latticeautomation.com`.

You may want to read the [Running in Development](https://github.com/Lattice-Automation/seqviz/wiki/Running-in-Development-Mode) wiki-page first if you haven't already.

The deployment steps assumes that you have command-line access to the `seqviz` GitHub Repo. If you haven't already, consider [setting up an SSH key for GitHub](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and then make sure that your relevant `git remote` uses the SSH url (starts with `git@`) rather than the `https` route.

## Example Deployment
```
~/seqviz#master$
npm run release:minor
git push --tags origin master
git checkout develop
git pull . master
git push --tags origin develop
```

# Version Management
The source of truth for `seqviz` version is the `package.json`. We use semi-automatic version management through npm using [`npm version`](https://docs.npmjs.com/cli/version.html) which uses the specific semvar-compliant notation of [v{Major}.{minor}.{patch}-{prereleasetag}.{prerelease}](https://github.com/npm/node-semver#functions).

## Bumping Version
The following commands will change the version in the `package.json` and `package-lock.json`, commit that with a commit message of `chore: Release version $version` and create a git tag.

The following examples are based of current version being `v0.0.1`

| Command | Result | Example | Optional Parameters |
| --- | --- | --- | --- |
| `npm run release:major`  | Bump major  | `v1.0.0` | none |
| `npm run release:minor`  | Bump minor  | `v0.1.0` | none |
| `npm run release:patch`  | Bump patch  | `v0.0.2` | none |
| `npm run release:prerelease`  | Create prerelease or bump prerelease  | `v0.0.1-alpha.0` | `--preid={prereleasetag}`|
| `npm run release:premajor`  | Bump major and create prerelease  | `v1.0.0-alpha.0` | `--preid={prereleasetag}` |
| `npm run release:preminor`  | Bump minor and create prerelease  | `v0.1.0-alpha.0` | `--preid={prereleasetag}` |
| `npm run release:prepatch`  | Bump patch and create prerelease  | `v0.0.2-alpha.0` | `--preid={prereleasetag}` |

## Prerelease
npm semvar treats the prerelease tag as an incremental part of the version. The default prerelease tag is `alpha` so if you run `npm run release:prerelease` and there is no prerelease tag on the current version it will add `alpha.0`.

If you run `npm run release:prerelease` and there is an prerelease tag on the current version it will increment that prerelease tag.

If you would like to specify the prerelease tag be `beta` (for example) you can run `npm run release:prerelease --preid=beta`.
  
The `preid` field works the same for the `release:premajor`, `release:preminor`, and `release:prepatch` commands.

| Command | Current | New |
| --- | --- | --- |
| `npm run release:prerelease`  | `v0.0.1` | `v0.0.1-alpha.0` |
| `npm run release:prerelease`  | `v0.0.1-alpha.0` | `v0.0.1-alpha.1` |
| `npm run release:prerelease --preid=beta`  | `v0.0.1` | `v0.0.1-beta.0` |
| `npm run release:prerelease --preid=beta`  | `v0.0.1-alpha.0` | `v0.0.1-beta.0` |
| `npm run release:premajor --preid=beta`  | `v0.0.1`  | `v1.0.0-beta.0` |
| `npm run release:preminor --preid=debug`  | `v0.0.1`  | `v0.1.0-debug.0` |
| `npm run release:prepatch --preid=andromeda`  | `v0.0.1`  | `v0.0.2-andromeda.0` |

# Deployment Steps
1.  Merge all changes into `develop` branch
2.  Fetch and sync `develop` remote branch with your local `develop` branch
3.  Make sure tests are passing in `develop`. If there are changes to `develop` in your local branch run `npm run test`
4.  Make a pull request into `master` from `develop`
5.  Merge the pull request after it has been approved by at least one maintainer
6.  Checkout your local `master` branch and fetch and sync `master` remote branch with your local `master` branch
7.  Decide what version incrementation you will be using and run corresponding `npm run release:` command
8.  The console will tell you what version it created. Check `git log` to see that a new commit with `chore: Release version $version` is at the top. Check `git tag` to see that the tags you have in local are up to date. You should see the new version here as well.
9.  If all things check out push with tags to master e.g. (`git push --tags origin master`).
10.  Check that your commits made it to Github and a new tag was created under [releases](https://github.com/Lattice-Automation/seqviz/tags)
11.  Check [AWS S3](https://s3.console.aws.amazon.com/s3/buckets/lattice-cdn-s3/libs/seqviz/?region=us-east-1&tab=overview) for a new folder with the new minified file in it
12.  Check propagation status of the `cdn.latticeautomation.com` [Cloudfront Distribution](https://console.aws.amazon.com/cloudfront/home?region=us-east-1).
14.  Once propagation is finished check that you can access the new version via `https://cdn.latticeautomation.com/libs/seqviz/$version/seqviz.min.js`
13. Merge changes and tags from `master` back into `develop` so that the next deploy doesn't run into merge conflicts.

# Release Script
The `npm run release` command does 8 things:
1.  It uses `npm version` to bump the package version, create a git tag, and a git commit message for the new version
2.  It builds the package into a new `seqviz.min.js` in places it in the `dist` folder
3.  It adds the new distribution and updates to the README to the commit message previously generated by `npm version`
4.  It uploads the new `seqviz.min.js` to S3 `cdn.latticeautomation.com` under a folder with the version number
5.  It distributes the new library package to the demos
6.  It installs and builds the semantic demo with the new library package
7.  It uploads the new semantic demo to S3 `tools.latticeautomation.com`
8.  It triggers a cache invalidation for `tools.latticeatuomation.com`
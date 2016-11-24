Releasing the Web Toolkit currently requires some manual steps.
This page describes what you have to do in order to publish a new version.

Clone the Web Toolkit, make sure you've checked out the latest `master` branch
where all your changes are merged into.

### :one: Bump the version and tell the world what changed in a couple of words.

```
npm version prerelease -m "Bump version to %s"
```

💡 We currently bump our `prerelease` version,
which is the last digit in ex. `v1.0.0-alpha.1`.
You could replace `prerelease` with `minor`, `major` or `patch`;
it depends what impact your changes have
on the previous release.

The command will do all these things:

* Update `version` field in your `package.json`
* Commit the version bump with the provided message
* Add a tag for your newly created version, e.g. `v1.2.3`

### :two: Now push the newly created commit with the version tag to the remote.

```
git push --follow-tags
```

### :three: Create or update the GitHub release note

If there is a release note already created in
[our GitHub releases](https://github.com/axa-group/web-toolkit/releases),
just connect it to your newly created version tag.

If there's no entry yet, create it by adding release notes from the `tags` page.

### :four: Now build the AXA Web Toolkit

Build the toolkit.

```sh
npm install
npm run build
```

### :five: Publish it to `npmjs`

Finally it's time to publish the built toolkit to `npmjs`.

```sh
npm publish --access public
```

🚨 Don't forget the `--access public`, because our package name
is scoped, the default is `restricted`, which we don't want!

### :six: Create the `web-toolkit-vX.Y.Z-dist.zip` file and upload it to the GitHub release page

```sh
npm run release:dist:zip
```

Then upload the newly generated `web-toolkit-vX.Y.Z-dist.zip` file to the new GitHub release page.
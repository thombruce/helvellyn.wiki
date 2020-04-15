There's only me here for now. That doesn't mean I shouldn't start to think about best practises. In particular, we need to think about how merges to master happen and tagging them with version numbers (these are important because we now display them in the app and it could be useful for debugging errors in old versions).

## Merging to Master

### Single Commit/PR

_TODO: Think about how versions will be tagged - don't forget about updating the version in package.json_

Update the version patch number in package.json. Create a tag with the new version number, e.g. 'v0.1.1'.

### Multiple PRs

We've thought about this a bit in the past: What if we reach a point where we want to package multiple PRs into a single update to master?

In this case, we should update the version minor number in package.json and create a tag with the new version number, e.g. '0.2.0'.
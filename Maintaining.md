## Merging a PR

Step 1: From your project repository, bring in the changes and test.

```bash
git fetch origin
git checkout -b [branch name] origin/[branch name]
git merge master
```

Step 2: Bump the version in package.json based on semver.

```diff
- "version": "0.1.23",
+ "version": "0.1.24",
```

_Reconsider positioning of this. Perhaps it should be after the merge to master... That way branch deletion doesn't throw a warning if the updated branch isn't matching remote._

Step 3: Merge the changes into master.

```bash
git checkout master
git merge --no-ff [branch name]
```

Step 4: Tag the version and push to GitHub.

```bash
git tag v0.1.24
git push origin master --tags
```

# Manual Release Process

In `main` branch:
1. Determine the release version:
```bash
cd <project directory>
export YOJ_VERSION=<Current project version with -SNAPSHOT suffix removed>
```
2. Update version to release for all modules but BOM:
```bash
mvn versions:set -DnewVersion=${YOJ_VERSION}
```
3. Update version to release for BOM module:
```bash
cd ./bom
mvn versions:set -DnewVersion=${YOJ_VERSION}
cd ..
```
4. Update version in `README.md` example (`<version>...</version>`)
5. `git add` all changed files:
```bash
git add -A
```
6. Commit the release:
```bash
git commit -m "Release YOJ ${YOJ_VERSION}"
```
7. Tag the release:
```bash
git tag "v${YOJ_VERSION}"
```
8. Push the tag and new commit to `main`:
```bash
git push origin && git push origin --tags
```
9. After creating the tag, the new version will be published to Sonatype Staging by an automatic build, e.g.:
https://github.com/ydb-platform/yoj-project/actions/runs/7477939156
10. If the build is successful, ping @nvamelichev or @alex268. We will review the new release and allow it to be deployed to Maven Central.
11. Update YOJ dependencies in your projects as soon as the new release appears in https://central.sonatype.com/search?q=tech.ydb.yoj
12. Prepare for development of the next version:
```bash
export YOJ_VERSION=<release version with last component incremented by 1>-SNAPSHOT
cd <project directory>
mvn versions:set -DnewVersion=${YOJ_VERSION}
cd ./bom
mvn versions:set -DnewVersion=${YOJ_VERSION}
cd ..

git add -A

git commit -m "Prepare for development of YOJ ${YOJ_VERSION}"
git push origin
```
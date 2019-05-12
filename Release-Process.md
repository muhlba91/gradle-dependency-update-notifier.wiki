# Release Process

1) check for breaking open issues and PRs
1) create release issue
1) make sure CI status is green
1) check and update [`CHANGELOG.md`](https://github.com/muhlba91/gradle-dependency-update-notifier/blob/master/CHANGELOG.md) for new version
1) create and push tag
```
git tag -a x.y.z -m x.y.z
git push --tags
```
6) check CI and [Gradle Plugin Repository](https://plugins.gradle.org/plugin/org.muehlbachler.gradle.plugin.dependency-update-notifier) for new release
1) update [`VERSION`](https://github.com/muhlba91/gradle-dependency-update-notifier/blob/master/VERSION) to new development (`SNAPSHOT`) version
1) push new development version
1) close release issue
1) close milestone, create new one and move all open issues/PRs to this milestone
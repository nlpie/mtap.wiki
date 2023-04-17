# Prior to tag

Create release branch.

```bash
export VERSION=v1.y.z
git checkout -b release/${VERSION:?}
```

```bash
cd go
go generate doc.go
```

Then commit, create and merge PR, and switch back to main.

```
git commit -a -m "Release ${VERSION#v}"
git push origin release/${VERSION:?}
gh pr create
```

```
git checkout main
git pull upstream main
git push origin
```

# Tagging

Tag the commit on main with the release tag and then push tag to upstream remote.

```bash
git tag -a -s ${VERSION:?} -m "Release Message"
git push origin ${VERSION:?}
git push upstream ${VERSION:?}
```

# Publishing Python to PyPI

```bash
pip install build twine
rm -r build dist
python -m build -sw
twine check dist/*
twine upload dist/*
```

# Publishing Java to Maven Central

Make sure you have gpg installed for signing and the following $HOME/.gradle/gradle.properties variables:

```text
signing.gnupg.keyName=

sonatypeUsername=
sonatypePassword=
```

Then:

```bash
cd java
./gradlew clean build publish
```

Go to [[https://oss.sonatype.org/]] and close then release the staging repository.

# GitHub Release

Create the GitHub Releases entry summarizing changes and incompatibilities.

Change the name of the "Next Release" milestone to the released version and create a new "Next Release" milestone.
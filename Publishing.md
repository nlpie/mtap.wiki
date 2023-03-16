# Prior to tag

```bash
cd go
go generate doc.go
```

Update version numbers in README.md.

Then commit.

# Tagging

Example:
```bash
export VERSION=v1.0.0-rc.4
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

This will prompt for a username / password twice.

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

# Python docs

```bash
cd python/docs
make html
```

Copy contents from _build/html to [[https://github.com/nlpie/mtap-python-api]].

# Javadoc

Copy contents of java/build/docs/javadoc to [[https://github.com/nlpie/mtap/tree/gh-pages/api/javadoc]].

# Go Gateway swaggers

Copy go/mtap/api/v1/ events.swagger.json and processing.swagger.json to [[https://github.com/nlpie/mtap/tree/gh-pages/api/swagger]].

# GitHub Release

Create the GitHub Releases entry summarizing changes and incompatibilities.

Change the name of the "Next Release" milestone to the released version and create a new "Next Release" milestone.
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
git tag -a -s v0.3.0 -m "Release Message"
git push origin v0.3.0
git push upstream v0.3.0
```

# Publishing Python to PyPI

```bash
python setup.py build_py sdist bdist_wheel
twine check dist/mtap-${VERSION:?}.tar.gz
twine upload dist/mtap-${VERSION:?}.tar.gz
twine check dist/mtap-${VERSION:?}-py3-none-any.whl
twine upload dist/mtap-${VERSION:?}-py3-none-any.whl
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
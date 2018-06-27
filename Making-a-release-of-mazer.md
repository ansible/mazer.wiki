## Overview

To release a new version of mazer, the steps are:

1. [Bump the version](#bump-the-version)
2. [Build python packages](#build-python-packages)
3. [Upload new packages to PyPI](#upload-to-pypi)


## Bump the version

Mazer uses 'bumpversion' to update the mazer version
and to create a git tag for the new version. 

### bumpversion
See https://github.com/peritus/bumpversion for
bumpversion documentation.

If current version is '0.1.0',
use 'bumpversion patch' or 'make dev/bumpversion-patch' to:

- Replace ansible_galaxy*/__init__.py __version__ value with '0.1.1'
- Replace setup.py 'version' value with '0.1.1'
- Replace setup.cfg 'version' value with '0.1.1'
- commit those changes with the message
  "Bump version: 0.1.0 → 0.1.1"
- git tag as 'v0.1.1'

## Build python packages

### Build a sdist

```
python setup.py sdist
```

### Build a wheel

```
python setup.py bdist_wheel --universal
```

## Upload to PyPI

### Using twine

Using version 0.1.0 as an example:

```
twine upload --username ansible "dist/mazer-0.1.0.tar.gz" "dist/mazer-0.1.0-py2.py3-none-any.whl"
```
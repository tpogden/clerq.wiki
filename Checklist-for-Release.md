## Before Release

- [ ] Update `IS_RELEASED` in setup.py to True.
- [ ] Make sure the CHANGELOG is up-to-date and correct.
- [ ] Update CHANGELOG [Unreleased] title to current release number and add date.
- [ ] Commit with `Bump to vX.Y.X`

## To Release

- [ ] Add tagged release in Github
- [ ] Run `python setup.py sdist --formats=gztar,zip`, attach `dist/MaxwellBloch-X.Y.Z.tar.gz` and `.zip` to release
- [ ] Add release to pip `python setup.py register sdist upload`

![PyPI](https://img.shields.io/pypi/v/maxwellbloch)

## After Release

- [ ] Setup a new conda env with the new package from pip. 
- [ ] In `notebooks-maxwellbloch`, merge `dev` into `master`
- [ ] Tag `notebooks-maxwellbloch` with `vX.Y.Z`
- [ ] Test all the notebooks in `notebooks-maxwellbloch` `master` branch.
- [ ] Update `setup.py` with next planned release number, then set IS_RELEASED to False
- [ ] Commit with message 'Start on (next version)'
How to do a release:

- git checkout master
- Check all PRs in github
- merge development branch into master - probably conflicts in dist/
- bump version in package.json & docs/conf.py
- add entry in docs/releasenotes.rst 
- add entry for the API version in docs/install.rst
- `npm install`, then `make build` (two commands; typed as one line, npm installs packages named `and`, `make` and `build`, which is how 4.0.3 was published with them)
- add dist/ and package-lock.json and package.json and docs and commit
- git tag, push, push tags
- make release in github
- npm publish
- readthedocs

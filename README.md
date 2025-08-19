# snyk-nodejs-lockfile-parser parsing issue minimal repro

This repository demonstrates an issue with parsing yarn lockfiles when using
resolutions that include specific version ranges.

To reproduce the issue:

1. Clone the repo
2. `yarn install`
3. `node src/index.js` (note that this command simply runs `src/index.js` with node)
4. Note the OutOfSync error.

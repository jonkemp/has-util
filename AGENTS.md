# Working on has-util

Edit the CommonJS entry point in `index.js` and add regression cases to `test.js`.

A scalar path checks one own property. An array checks each segment and an empty path returns false. Distinguish a missing key from an own key whose value is undefined. Include inherited properties and null intermediates in path tests.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. The suite uses Mocha.

Run `npm run build` separately to verify the Rollup UMD bundle in `umd/`. Make changes in the source and regenerate the bundle.

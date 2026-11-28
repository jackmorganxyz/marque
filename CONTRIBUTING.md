# Contributing

Marque is an MIT-licensed library for signing and verification. Keep changes focused on those two operations. Identity, trust policy, transport and storage integrations belong in applications or examples.

```sh
npm ci
npm run check
```

`npm run check` runs a clean TypeScript build, the tests for the core, the demo and key setup, the round-trip example, and the static page build. If Redis 7 or later is running, also run `REDIS_URL=redis://127.0.0.1:6379 npm run test:redis`. CI runs both checks and a package preview on Node 18, 22 and 24. If you change the signed bytes, validation or replay handling, add a regression test. Report vulnerabilities through [SECURITY.md](SECURITY.md).

The website instructions are in [site/README.md](site/README.md). The site build copies the canonical examples and the coding-agent brief into the page, so edit those sources, not the generated copies. Redis and esbuild are development dependencies only. The published core keeps two runtime dependencies and two runtime exports.

## Package and release

```sh
npm pack --dry-run
npm pack
```

The tarball contains the compiled ESM, the TypeScript declarations, the README, the security policy, the package metadata and the license. Guides, examples and tests stay in the repository. Before you release, install the tarball in a separate project with `npm install /absolute/path/to/jackmorgan-marque-2.0.0.tgz` and test it.

The package name is `@jackmorgan/marque`. `package.json` sets public access. To publish, you need an npm account with access to the `@jackmorgan` scope.

To release after you check the tarball:

1. Sign in with `npm login`. Confirm the account with `npm whoami`.
2. Confirm that the registry does not have this version yet and that all changes are committed.
3. Run `npm publish --access public`. The `prepublishOnly` hook runs `npm run check` again. Complete any two-factor prompt that npm shows.
4. Confirm the release on the registry. Make `npm install @jackmorgan/marque` the default install command in the README.

For details, read npm's [guide to publishing scoped public packages](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages/) and its [lifecycle scripts reference](https://docs.npmjs.com/cli/v11/using-npm/scripts/). Building and packing never publish. No workflow publishes automatically.

# Marque developer page

The developer page is a static guide and playground for the v2 core. It uses system fonts and no framework, and the demo makes no external requests. Signing and verification run in the browser with a temporary key.

Run these commands from the repository root:

```sh
npm run build:site
python3 -m http.server 8080 --directory site/dist
```

Open `http://localhost:8080`. If dependencies are not installed, run `npm ci` first. On Apple platforms the system font stack uses San Francisco.

## Edit the page

Edit `dist/index.html`, `dist/styles.css` and `dist/main.js` directly. The build uses esbuild to bundle `playground.js` and `demo.mjs` with the real `marque.ts`. It also copies the quickstart, the Redis recipe and the agent instructions into the page from `examples/` and `docs/agent.md`. Do not edit the generated marker blocks in the HTML or `dist/playground.js` by hand. Keep the other API examples and the release status in sync with the core README.

The build adds a content hash to each CSS and script URL, so returning visitors load the new files after an update.

## How the demo behaves

The demo creates a key in memory and keeps a nonce cache in the page. It never accepts a production private key. A reload clears both. The allowlist checkbox shows application trust as a separate step from verification. It does not add trust policy to Marque.

The playground opens with a signed example that is not verified yet, with its envelope visible. Signing and verifying are separate actions. A successful verification consumes the nonce and unlocks the replay example. An edit keeps the original signature until the user signs again. **Reset example** restores the sample inputs and signs a new envelope.

## Check before you publish

`npm run check` tests the demo logic and the control transitions against a minimal DOM fixture, and builds all assets. Before you publish, open the page in a browser and check these:

- The desktop and mobile layouts.
- The tampering, wrong-recipient and replay rejections.
- The trust checkbox.
- The copy buttons.

`.openai/hosting.json` identifies the private Sites preview. Any static host can serve the same `dist/` directory. The npm package leaves it out, because `package.json` lists only the files to publish.

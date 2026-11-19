## NPM

Packages are published to npm from GitHub Actions using [trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC). Every release is staged first and goes live only after a maintainer approves it.

| Package | Tag | Workflow |
|---|---|---|
| `@thorvg/webcanvas` | `webcanvas@x.y.z` | `release-wcanvas.yml` |
| `@thorvg/lottie-player` | `lottie-player@x.y.z` | `release-player.yml` |

1. Bump `version` in the package's `package.json` and merge it to `main`.
2. Push the tag from that commit.
   ```bash
   git tag webcanvas@x.y.z
   git push origin webcanvas@x.y.z
   ```
3. The workflow builds, tests and runs `npm stage publish`.
4. A maintainer reviews the staged version under **Staged Packages** on npmjs.com and approves it (2FA required).

**Verify**

```bash
npm view @thorvg/webcanvas version
```

```js
import ThorVG from '@thorvg/webcanvas';

const TVG = await ThorVG.init();
console.log('ThorVG ready', TVG);
```

**Publishing from a local machine**

```bash
# 1. Build
git checkout webcanvas@x.y.z
git submodule update --init --recursive

pnpm install --frozen-lockfile
cd packages/webcanvas
pnpm run build
pnpm lint && pnpm typecheck && pnpm test

# 2. Publish
npm login
npm pack --dry-run
npm publish --access public # npm asks 2FA code before publishing
```

## UNPKG

Mirrored from npm automatically.

**Verify**

```html
<script src="https://unpkg.com/@thorvg/webcanvas@x.y.z/dist/webcanvas.js"></script>
<script>
  ThorVG.init().then(() => console.log('ThorVG ready'));
</script>
```

By default the WASM binary is loaded from `https://unpkg.com/@thorvg/webcanvas@x.y.z/dist/thorvg.wasm` (this channel) for every CDN.

## jsDelivr

Mirrored from npm automatically.

**Verify**

```html
<script src="https://cdn.jsdelivr.net/npm/@thorvg/webcanvas@x.y.z/dist/webcanvas.js"></script>
<script>
  ThorVG.init().then(() => console.log('ThorVG ready'));
</script>
```

## esm.sh

Mirrored from npm automatically.

**Verify**

```html
<script type="module">
  import ThorVG from 'https://esm.sh/@thorvg/webcanvas@x.y.z';

  await ThorVG.init();
  console.log('ThorVG ready');
</script>
```

> [!NOTE]
> When verifying mirrored channels, please specify target version instead of `@x.y.z`.
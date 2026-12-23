# Digital Kafka website

Source for https://digitalkafka.art: Digital Kafka is a multimedia art project by Lauro Gripa combining music production, mixing and generative art with a Kafkaesque twist. Instagram: [@digitalkafka](https://www.instagram.com/digitalkafka/). The Instagram media pipeline lives in a separate private repo, `digitalkafka/media-pipeline`.

The site is one full-screen three.js scene: a scanned cyborg bust under moving red/white point lights, drifting particles, bloom and glitch post-processing, and a "WANTED / FOR SUBVERSION / REWARD $150.000 / DEAD OR ALIVE" text overlay that stays facing the camera.

## Stack

- Create React App (`react-scripts` 5), React 18, plain JavaScript (no TypeScript).
- `three`, `@react-three/fiber`, `@react-three/drei`, `@react-three/postprocessing`, `styled-components`.
- Node from `.nvmrc`.

## Layout

- `src/index.js`: entry point. Mounts `ThreeCanary` with the `cyborg` config. The `nodesDataFactory` demo data is left over from the ThreeCanary library and isn't rendered (`Points` isn't mounted).
- `src/lib/ThreeCanary.js`: the `<Canvas>` (camera, lights, text, model, particles, effects, controls).
- `src/lib/Components.js`: scene components (`Texts`, `Model`, `Lights`, `Particles`, `Points`, `CameraControls`).
- `src/lib/helpers.js`: `brandPalette` (ciano `#01ffff`, magenta `#e6007a`, red `#c62825`, white, black), `defaultConfig`, and random helpers.
- `src/lib/config/{Cyborg,Canary,Gil}Config.js`: per-scene settings (model URL, material, camera, lights, bloom, glitch). Only `cyborg` is in use.
- `public/assets/`: models and textures served at `/assets/...`.
- `dist/` and the `dist` script: build output from the old ThreeCanary npm package. The site doesn't use them.
- `images/`: README screenshot.

## Commands

- `npm start`: dev server.
- `npm run build`: production build into `build/`. CI runs it with `CI=true`, which turns ESLint warnings into build errors.
- `npm run lint` / `npm run lint:fix`: ESLint over `src`.
- There are no tests.

## Deploy

- Pushing to `main` runs `.github/workflows/deploy.yml`, which builds and runs `wrangler pages deploy` to the Cloudflare Pages project `digitalkafka`. It needs the repo secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
- Until the Cloudflare cutover is done, the live site is still served from the `gh-pages` branch by GitHub Pages (`npm run deploy`).
- Cloudflare Pages rejects any file over 25 MiB. Shrink models before committing them, e.g. `npx @gltf-transform/cli jpeg in.glb out.glb --formats png --quality 95`. Check the result with `gltf-transform inspect`. Don't rely on mesh quantization: it moves vertex positions into quantized space, and `Points` reads raw positions.

## Conventions

- Prettier: 2 spaces, single quotes, no semicolons, no trailing commas, 120 columns.
- Named exports. Keep scene parameters in the config objects, not hard-coded in components.
- Pick colors from `brandPalette` by key.
- `Model` changes the material named in `config.model.material` in place. A new model needs its material name in the config.
- Before reporting a scene change as done, check it in a real browser at desktop and mobile sizes (WebGL output can't be checked statically).

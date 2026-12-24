# Project NexusK

A modern Astro.js site with Tailwind CSS, React islands, and Cloudflare Workers deployment.

## Astro Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## Deploying to Cloudflare Workers

This project uses [`@astrojs/cloudflare`](https://docs.astro.build/en/guides/integrations-guide/cloudflare/) and the Cloudflare CLI (`cf`).

```bash
npm run build
npx cf deploy --prebuilt
```

Or in one step:

```bash
npm run deploy
```

`cloudflare.config.ts` holds the Worker configuration. Authenticate once with `npx cf auth login` before the first deploy.

## Developing Locally

| Prerequisites                                                                |
| :--------------------------------------------------------------------------- |
| [Node.js](https://nodejs.org/) v18.20.8+.                                    |
| (optional) [nvm](https://github.com/nvm-sh/nvm) for Node version management. |

1. Clone this repository, then run `npm install` in its root directory.

2. Authenticate the Cloudflare CLI so you can preview and deploy to Cloudflare:

```
npx cf auth login
```

3. Run the Astro.js development server:

```
npm run dev
```

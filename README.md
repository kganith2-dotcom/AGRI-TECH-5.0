# AGRI-TECH 5.0

AGRI-TECH 5.0 is a JavaScript project repository. At the moment, the repository contains the build configuration and dependency manifests, but it does not contain the application source directory (`src/`). That means there is not yet a working screen or feature set to describe, and the development server may not start until the app source is added.

This guide explains what is here, how to install the project dependencies, and what is needed to run it once the application files are available.

## Requirements

- Git
- Node.js 20.19+ or 22.12+
- npm (included with Node.js)
- A Base44 account and the Base44 CLI for Base44-backed local development and deployment

## Download and install

Clone the repository and install the exact dependency versions recorded in `package-lock.json`:

```bash
git clone https://github.com/kganith2-dotcom/AGRI-TECH-5.0.git
cd AGRI-TECH-5.0
npm ci
```

`npm ci` installs the project libraries from the lockfile. You do not need to download library files manually. The installed packages go into `node_modules/`, which is generated locally and should not be committed.

## Configuration

Copy the example environment file if you need to set the Base44 application ID:

```bash
cp .env.example .env.local
```

Replace the placeholder with the application ID for your own Base44 app. The `VITE_` prefix means this value can be included in browser-side code; do not put passwords, API keys, or other secrets in it. Keep secrets in the appropriate Base44 secret settings instead. `.env.local` is intended for local use and should not be committed.

If you are connecting this checkout to Base44, install the CLI by following the [Base44 CLI setup guide](https://docs.base44.com/developers/references/cli/get-started/overview.md), then run:

```bash
base44 login
base44 link
```

`base44 link` associates this local checkout with an app you have access to. Do not copy another person's app ID or credentials into your own deployment.

## Run and build

The package scripts are:

```bash
npm run dev      # start the Vite development server
npm run lint     # check JavaScript and JSX
npm run build    # create the production build
npm run preview  # preview a completed Vite build
```

The repository currently has no tracked `src/` directory, so these commands cannot serve a complete application until its route and application files are added. Once the source is present, start local development with `npm run dev`. For a Base44-connected workflow, use `base44 dev` if supported by your installed CLI version and app configuration.

To deploy through Base44 after the app has been implemented and configured:

```bash
npm run build
base44 deploy
```

You can also publish through the Base44 builder. Follow the platform's current deployment instructions if your CLI version uses different commands.

## Project files

- `package.json` — scripts and direct JavaScript dependencies.
- `package-lock.json` — exact dependency tree used by `npm ci`.
- `vite.config.js` — Vite, React, TanStack Start, Cloudflare, and Base44 build integration.
- `wrangler.jsonc` — Cloudflare Worker entry and compatibility settings.
- `tailwind.config.js`, `postcss.config.js` — styling/build configuration.
- `eslint.config.js` — lint configuration.
- `components.json` — shared UI component configuration.
- `src/` — application source is not present in the current repository snapshot; add it before expecting application pages to run.

The configured stack is JavaScript with React 19, TanStack Start/Router, Vite, and a Cloudflare Worker runtime. The dependency manifest also includes UI, mapping, charting, form, and other libraries; import a library in application code only when the feature needs it.

## Development notes

- Keep local environment files, build output, and `node_modules` out of commits. The `.gitignore` already excludes these generated/local files.
- Run `npm run lint` before submitting changes.
- Do not place server credentials in browser-exposed `VITE_` variables.
- Server functions and API routes must validate incoming data and enforce authorization on the server.
- For a clearer setup and contribution checklist, see [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

## License

No license is currently specified in this repository. Ask the project owner before reusing or redistributing the code.

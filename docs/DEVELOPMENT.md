# Development guide

This document is for anyone setting up or contributing to AGRI-TECH 5.0. It describes the repository as it exists today; update it when application structure or commands change.

## Current status

The current tracked files include the JavaScript toolchain and build configuration, but no `src/` application directory. As a result, there are no implemented pages, workflows, data models, or application features to document yet. Add the source files before treating the project as a runnable product.

## Set up a local checkout

1. Install Git and a compatible Node.js version (20.19+ or 22.12+).
2. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/kganith2-dotcom/AGRI-TECH-5.0.git
   cd AGRI-TECH-5.0
   ```

3. Install dependencies from the committed lockfile:

   ```bash
   npm ci
   ```

4. If the project needs a Base44 app connection, copy `.env.example` to `.env.local`, set your own app ID, install and sign in to the Base44 CLI, then link the checkout to an app you are authorized to use. The app ID is not a secret; API keys and credentials are.
5. After application source is added, run `npm run dev` to start the Vite development server.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm ci` | Install the locked dependency tree. |
| `npm run dev` | Start Vite for local development. |
| `npm run lint` | Check JavaScript/JSX with ESLint. |
| `npm run build` | Create the production build. |
| `npm run preview` | Preview a completed Vite build. |
| `base44 login` | Sign in to the Base44 CLI. |
| `base44 link` | Link this checkout to an authorized Base44 app. |
| `base44 deploy` | Deploy using the Base44 CLI after configuration. |

Base44 CLI commands may depend on the installed CLI version and project setup. Consult the [official CLI documentation](https://docs.base44.com/developers/references/cli/get-started/overview.md) if a command is unavailable.

## Application layout when source is added

The configured framework expects a TanStack Start application. A conventional layout would include:

- `src/routes/__root.jsx` for the HTML document and shared providers.
- `src/routes/*.jsx` for file-based pages.
- `src/routes/api/` for HTTP endpoints called by external systems.
- `src/lib/` for shared application logic and server-only modules.
- `src/components/` for reusable interface components.

These are framework conventions, not files that currently exist in this repository. Add only the directories and integrations the application actually uses.

## Configuration and secrets

- `.env.example` documents local, non-secret configuration names.
- `.env.local` is local-only and ignored by Git.
- Never put a secret in a variable prefixed with `VITE_`; those values can be exposed to the browser.
- Store server credentials using the hosting platform's secret management, and read them only in server-side code.
- Do not commit credentials, user data, build output, or `node_modules/`.

## Before sharing a change

1. Make sure the change matches the actual app behavior; avoid documenting features that have not been implemented.
2. Run `npm ci` after dependency changes and commit the updated `package-lock.json` together with `package.json`.
3. Run `npm run lint` and `npm run build` when the required source files and configuration are available.
4. Update this guide and the README when setup steps, scripts, dependencies, or application structure change.

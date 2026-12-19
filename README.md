# Artifact watcher

Artifact watcher is a SvelteKit and TypeScript frontend for reviewing repository reports. The workspace shows memory leaks, unit tests, coverage, benchmarks, and stress tests.

## Requirements

- Node.js 22.13+ within the 22.x release line, or Node.js 24.x, matching the engines required by the locked tooling.
- npm to install dependencies and run scripts.
- A POSIX-compatible shell if using `bootstrap.sh`.

## Setup and development

From the repository root, install the locked dependencies:

```sh
npm ci
```

Start the development server:

```sh
npm run dev
```

Open the local URL printed by Vite. To sign in with **Connect**, start the separate authentication backend on port 7777 and use an account it recognizes.

Alternatively, run the bootstrap script:

```sh
sh bootstrap.sh
```

The script runs `npm install` when the lockfile is missing, or `npm ci` when the lockfile exists and `node_modules` is absent. It then starts Vite with `--host 0.0.0.0`, making the server listen on all network interfaces. If both the lockfile and `node_modules` already exist, installation is skipped; run `npm ci` yourself when dependencies change.

## Authentication

**Connect** sends a JSON `POST` request to `http://localhost:7777/api/login`. The client maps the Login and Password fields to the following keys.

```json
{ "email": "user@example.com", "pwd": "example-password" }
```

Any 2xx response opens the workspace. A 401 or 403 shows an incorrect credentials message. If the browser cannot reach the server, check the backend address in [auth.ts](src/lib/api/auth.ts) and the backend's CORS settings. The request uses `credentials: "include"`, so the backend must allow credentialed requests from the exact frontend origin printed by Vite.

### Testing the local mock

The [SvelteKit mock route](src/routes/api/login/+server.ts) runs independently of **Connect**. To test it directly, use the Vite port shown in your terminal.

```sh
curl -i http://localhost:5173/api/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"neo","password":"white-rabbit"}'
```

The mock checks [fixture accounts](src/lib/server/fixtures/credentials.json) and returns 200 on success, 401 for incorrect credentials, or 400 for malformed requests. It creates no session. To use it from the UI, change the fetch target in [auth.ts](src/lib/api/auth.ts) to the relative path `/api/login` and serialize `{ username, password }`.

## Report data

[ConnectedPage.svelte](src/lib/components/ConnectedPage.svelte) imports HTML files from [reports/](reports/). Valgrind, Doctest, and LCOV reports live at the top level. Benchmark and stress test reports live in `reports/customs/`. The workspace marks stress testing as demo data.

To update a deployed report, replace the corresponding HTML file and rebuild the frontend. If the report layout changes, check the metric extraction in [report-summary.ts](src/lib/report-summary.ts).

## Available scripts

| Command                | Purpose                                                                             |
| ---------------------- | ----------------------------------------------------------------------------------- |
| `npm run dev`          | Start the Vite development server.                                                  |
| `npm run build`        | Create a production build.                                                          |
| `npm run preview`      | Preview a production build locally.                                                 |
| `npm run check`        | Generate SvelteKit metadata and run Svelte/TypeScript checks using `tsconfig.json`. |
| `npm run lint`         | Run ESLint across the repository.                                                   |
| `npm run lint:fix`     | Run ESLint and apply automatic fixes.                                               |
| `npm run format`       | Format files with Prettier.                                                         |
| `npm run format:check` | Check formatting without modifying files.                                           |
| `npm test`             | Run Vitest, using watch mode in an interactive development environment.             |
| `npm run test:run`     | Run Vitest once.                                                                    |
| `npm run docs`         | Generate API documentation with TypeDoc; see prerequisites below.                   |

## Build and preview

Build and preview the application:

```sh
npm run build
npm run preview
```

`preview` is for inspecting the build locally. SvelteKit uses `@sveltejs/adapter-auto`; deployment may require an adapter specific to your hosting platform.

## API documentation

`typedoc.json` configures documentation generation with:

- Entry point: `src/lib/index.ts`.
- TypeScript configuration: `tsconfig.json`.
- Output directory: `docs/`.
- Private, protected, and internal members excluded.

TypeDoc is not currently declared in `package.json`, and the entry point is missing. To enable documentation generation, create the entry point and install TypeDoc:

```sh
npm install --save-dev typedoc
npm run docs
```

## Repository layout

```text
.
├── bootstrap.sh       # Install dependencies if needed and start Vite
├── reports/           # HTML reports bundled with the frontend
├── src/
│   ├── css/           # Application and report styles
│   ├── lib/           # Components, API client, mock login, and report parsing
│   └── routes/        # Main page and mock login endpoint
├── LICENSE            # MIT license
├── package.json       # npm scripts and development dependencies
├── package-lock.json  # Locked dependency versions
├── README.md          # Project documentation
└── typedoc.json       # API documentation settings
```

Dependency declarations currently use `latest`; use `npm ci` to reproduce the versions recorded in the lockfile.

## License

[MIT](LICENSE), copyright © 2026 variton.

# monorepo-go-react

A React app and a Go API in one [Turborepo](https://turborepo.dev) workspace.

| Path       | What it is                   | Dev URL               |
| ---------- | ---------------------------- | --------------------- |
| `apps/app` | React, Vite, TanStack Router | http://localhost:3000 |
| `apps/api` | Go, Gin                      | http://localhost:8080 |

In development, Vite forwards `/api` requests from the React app to the Go API.

## Setup

You need Node.js, pnpm 11, and Go (the version in `apps/api/go.mod` or newer).

```bash
pnpm install
pnpm dev
```

`pnpm dev` starts both apps. Both reload when you change their code.

## Commands

| Command             | What it does                                 |
| ------------------- | -------------------------------------------- |
| `pnpm dev`          | Run both apps with live reload               |
| `pnpm build`        | Build `apps/app/dist` and `apps/api/bin/api` |
| `pnpm test`         | Run the Go tests                             |
| `pnpm lint`         | Run `oxlint` and `go vet`                    |
| `pnpm check-types`  | Type-check the React app                     |
| `pnpm format`       | Format everything except Go with `oxfmt`     |
| `pnpm format:check` | Check formatting without changing files      |

To run a command for one app, add a filter: `pnpm dev --filter=app`.

## Go dependencies

`apps/api/package.json` only lets Turborepo run the Go commands. Manage Go
dependencies with `go get` and `go mod tidy` inside `apps/api`.

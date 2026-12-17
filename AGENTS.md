# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Run these from the repo root. All but `install` and the `format` scripts go through Turborepo.

```bash
pnpm install
pnpm dev            # React on :3000, Go API on :8080, both with live reload
pnpm build          # apps/app/dist and apps/api/bin/api
pnpm test           # Go tests only; the React app has no test runner
pnpm lint           # oxlint for the React app, go vet for the API
pnpm check-types    # tsc, React app only
pnpm format         # oxfmt on the whole repo except Go; use gofmt for Go
pnpm format:check   # same, without writing
```

Limit a command to one package with `--filter=app` or `--filter=api`.

Run a single Go test from `apps/api`:

```bash
go test -run '^TestHealth$' ./...
```

## Architecture

This is a pnpm and Turborepo workspace with two packages: `apps/app` (React 19, Vite, TanStack Router, Tailwind 4) and `apps/api` (Go, Gin).

**How the two connect:** the Vite dev server proxies `/api` to `http://localhost:8080` (`apps/app/vite.config.ts`). Register Go routes under the `/api` group in `setupRouter()` and call them from React with relative `/api/...` URLs. The proxy exists only in development, and nothing in the repo serves the two together in production. The API listens on `PORT` if set, but the proxy target is fixed at 8080.

**Go inside a JS workspace:** `apps/api/package.json` exists only so Turborepo can run the `go` commands. Manage Go dependencies with `go get` and `go mod tidy` in `apps/api`, not pnpm. Air, the live reloader, is pinned as a `tool` in `go.mod` and run with `go tool air`. The Go module is named `gin-quickstart`, which is the prefix for internal imports.

**Turborepo environment variables:** tasks run in strict env mode, so a variable set in the shell may not reach a task unless it is declared. `apps/api/turbo.json` overrides the root `turbo.json` for this. When the API starts reading a new variable, add it there: `env` if it changes a cached task's result, `passThroughEnv` otherwise.

**React routing:** routes are files in `apps/app/src/routes`. The router plugin generates `src/routeTree.gen.ts` during `dev` and `build`; it is committed, so do not edit it by hand. `check-types` does not regenerate it, so after adding or renaming a route without `dev` running, run `pnpm --filter app generate-routes` first.

**Import aliases:** `#/*` and `@/*` both resolve to `apps/app/src/*`.

`apps/app/README.md` is the unmodified scaffold template. It describes TanStack Start features (server functions, `server` route handlers, `shellComponent`), but this app uses only TanStack Router and renders on the client. Backend code belongs in `apps/api`.

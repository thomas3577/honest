# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.4.0] - 2026-12-10

Stable release on Hono 5.

### Changed

- Requires Hono `^5.0.0` (stable) instead of `^5.0.0-rc.1`.
- **Breaking:** Hono 5.0.0 reverted `onError()` to a single `(err, c)` handler, so `errorHandler()` and the `ErrorHandler` type are back to `(err: Error, c: Context) => Response`. `app.onError(errorHandler())` keeps working unchanged.

## [0.4.0-rc.1] - 2026-10-17

Pre-release on Hono 5 (`5.0.0-rc.1`). The stable `latest` stays on `0.3.x` with Hono 4 until Hono 5 is stable.

### Changed

- **Breaking:** requires Hono `^5.0.0-rc.1` and, on Node.js, version 22.12 or later.
- **Breaking:** `errorHandler()` returns a Hono 5 `onError()` handler that reads the error from `c.error`. The `ErrorHandler` type is now `(c: Context) => Response`. `app.onError(errorHandler())` keeps working unchanged; direct calls like `errorHandler()(err, c)` do not.

### Upgrading to Hono 5

Changes in Hono itself that apps using Honest may need to handle (see the [Hono migration guide](https://hono.dev/docs/guides/migrating-to-v5)):

- `app.onError()` handlers take `(c, next)` instead of `(err, c)`; read the error from `c.error`. `onError()` and `notFound()` register middleware that runs in registration order, accepts an optional path, and is imported from sub-apps by `route()`. A controller that returns `undefined` now runs your app's `notFound()` middleware.
- Thrown non-`Error` values are wrapped in an `Error`; the original value is in `c.error.cause`.
- `c.json()` throws a `TypeError` for `undefined`, functions and symbols. A handler returning a function now responds with a 500 through `errorHandler()`.
- `c.req.json()` returns `Promise<unknown>`; `c.req.query()` and `c.req.queries()` without a key return values typed as possibly `undefined`.
- Wildcard matching is consistent across routers, so some `*` patterns match differently.
- Runtime adapters moved to their own packages (`hono/deno` → `@hono/deno`, `hono/bun` → `@hono/bun`, ...); `hono/cloudflare-pages` is removed. `hono/adapter` stays.
- Removed: `app.mount()` (use `hono/mount`), `app.fire()`, `c.req.routePath` and `c.req.matchedRoutes` (use `hono/route`), `getQueryStrings()`. `UnOfficalStatusCode` is renamed `UnofficialStatusCode`.
- Unchanged module paths: `hono/html`, `hono/cookie`, `hono/utils/cookie`, `hono/utils/html`, `hono/streaming`, `hono/secure-headers`, `hono/body-limit`.

## [0.3.0] - 2026-10-15

### Added

- `resolve(app, token)` returns a module singleton (class or `implementing` token) for use outside the module, e.g. in Hono middleware on the outer app. Works with `createTestApp()` and before `initModule()`.

## [0.2.0-alpha.1] - 2026-10-10

### Added

- Runs on Node.js (>= 22), Bun and Cloudflare Workers in addition to Deno; CI tests every runtime.
- `ip()` resolves the client address on Bun (`Bun.serve`), Node.js (`@hono/node-server`) and Workers (`cf-connecting-ip`), not only on Deno.

### Changed

- `Config()` reads `process.env` by default instead of `Deno.env.toObject()` (same values on Deno). Without a `process` global (Workers) it reads `{}`; pass the bindings as `source`.
- `Symbol.metadata` is polyfilled with `Symbol.for('Symbol.metadata')` where the runtime lacks it, so decorator metadata works outside Deno.
- Tests use `node:test` and `node:assert/strict` instead of `Deno.test` and `@std/assert`.
- Publishing moved to `.github/workflows/publish.yml`, which runs the full CI before `deno publish`.

## [0.1.4] - 2026-09-30

### Security

- `validatedBody()` reports malformed JSON with the fixed message `Invalid JSON body` instead of the parser error. The 0.1.3 fix missed V8's truncated format (`..."…"... is not valid JSON`), so parts of the body could still leak, and `Unexpected token 'x'` revealed the first character of an unquoted value.

### Changed

- README: schema libraries' default messages can contain the received value (e.g. Valibot's `… but received 424242`); set custom messages when validating secrets.

## [0.1.3] - 2026-09-29

### Security

- `errorHandler()` no longer echoes request data in `400` validation responses: each issue is reduced to `message` and a plain-key `path`. Previously, extra issue fields (e.g. Valibot's `input`, and path segments carrying `input`/`value`) were returned verbatim, which could expose the whole body, including secrets.
- `validatedBody()` strips the quoted body excerpt from the JSON parse error message (`Unexpected token 'x', "{…}" is not valid JSON` → `Unexpected token 'x'`).

## [0.1.2] - 2026-09-29

### Changed

- Requires Hono `^4.13.10` (was `^4.13.9`).

### Fixed

- `query(key)` now resolves an absent query parameter to `undefined` instead of `null`, matching `param(key)` and `headers(key)`. The `query()`/`param()` default types now include `undefined`. Code that checks a missing query value with `=== null` must switch to `=== undefined` (or `== null`).
- `body(key)` no longer throws (500) when the JSON body is `null`; it resolves to `undefined`.
- `req()` JSDoc no longer claims it supports a key.

## [0.1.1] - 2026-09-27

### Added

- JSDoc for all previously undocumented exported symbols. No API changes.

## [0.1.0] - 2026-09-27

First non-pre-release. Consolidates `0.1.0-alpha.1` (2026-08-22) through `0.1.0-alpha.3` (2026-09-13); no API changes since `alpha.2`.

Initial release: a decorator-driven application toolkit for [Hono](https://jsr.io/@hono/hono), ported from [oakest](https://github.com/thomas3577/oakest) (the same idea, built on Oak).

### Changed

- Requires Hono `^4.13.9` (was `^4.13.3` in `alpha.1`); `@needle-di/core` updated to `1.2.1`.

### Added

- Core decorator API: `@Controller`, `@Module`, `@Get`/`@Post`/`@Put`/`@Patch`/`@Delete`/`@All`, `@Injectable`.
- Explicit dependency injection via `inject(...)`, backed by `@needle-di/core`.
- Route argument resolvers: `req`, `ctx`, `res`, `next`, `query`, `param`, `body`, `headers`, `ip`, `custom`.
- Custom middleware decorators via `registerMiddlewareMethodDecorator`.
- `assignModule()` to compose a module tree into a `Hono` app.
- Schema validation resolvers `validatedBody`, `validatedQuery`, `validatedParam`, `validatedHeaders`, compatible with any [Standard Schema](https://standardschema.dev) implementation (Zod, Valibot, ArkType), with no added dependency.
- `HttpError` and `ValidationError` error types, and a ready-made `errorHandler()` for `app.onError()`.
- Proxy-aware `ip({ trustProxy: true })` option for reading `X-Forwarded-For` behind a trusted reverse proxy.
- `scoped()` resolver for request-scoped dependency injection, backed by a needle-di child container created once per request.
- OpenAPI documentation: `@ApiTags`, `@ApiOperation`, `@ApiResponse`, `@ApiExcludeEndpoint` decorators and `buildOpenApiDocument()`, which reads the module tree's existing decorator metadata (no controller/provider instantiation) into an OpenAPI 3.1 document. Request/response shapes backed by `validatedBody`/`validatedQuery`/`validatedParam`/`validatedHeaders` are included when a `schemaToJsonSchema` converter is supplied (e.g. Zod's `z.toJSONSchema`). Demo wires this up with [Scalar](https://github.com/scalar/scalar) at `/reference`.
- Module lifecycle hooks: implement `OnModuleInit`/`OnModuleDestroy` on a controller or provider, run via the new `initModule()`/`destroyModule()`, called explicitly around `assignModule()` (which stays synchronous). A provider is only eagerly built for this if it implements one of the hooks — providers that don't stay exactly as lazily-constructed as before.
- `Config(schema, source?)`: validates a config source (`Deno.env.toObject()` by default) against a Standard Schema synchronously at construction, exposing a typed `.value` with no cast needed at the call site (`class AppConfig extends Config(schema) {}`).
- `createTestApp()`, exported separately via `@dx/honest/testing`, builds an ad-hoc module and assigns it — removes the boilerplate of declaring a named module class per test.
- `healthCheck()`/`isModuleReady()`: a ready-made health/readiness route handler (and the underlying boolean check) reporting whether `initModule()` has completed and `destroyModule()` hasn't started — the shape orchestrators expect from a readiness probe.
- Guards: `@UseGuard(GuardClass)` gates a route, or (as a class decorator) every route on a controller, behind `GuardClass.canActivate(c)`. The guard is resolved through the request scope, so it can `inject()` module providers; denial throws a plain `HttpError(403)` unless the guard throws its own. Built on a new `registerMiddlewareClassDecorator()`, the class-level counterpart to the existing `registerMiddlewareMethodDecorator()`.
- `HonestContext` type export, an alias for Hono's `Context`, so handler and guard signatures can name honest's own type. _(alpha.2)_
- Route paths using Oak's `:name*`/`:name+` wildcard syntax now throw at decoration time with a hint to Hono's `:name{.*}`/`:name{.+}`, instead of silently being treated as a literal param name. _(alpha.2)_
- README: Hono submodule import setup (`hono/cors`, `hono/streaming`, `hono/deno`) and an Oak → Hono idiom lookup table. _(alpha.2)_
- Demo app (`demo/`) and full test suite covering the above.

### Fixed

_(found and fixed during the initial development of this version, before any external release)_

- Route and middleware metadata no longer leak between sibling subclasses of a shared base controller (both were mutating an array inherited via the class metadata prototype chain instead of cloning it).
- `query()`/`param()`/`body()`/`headers()` now throw immediately on non-string, non-nil data instead of silently discarding it; `custom()` preserves arbitrary payloads instead of running them through the same string-only normalization.
- Removed a dead middleware-metadata fallback branch and four unused `RouteParamTypes` enum members.
- `errorHandler()` no longer crashes on an `HttpError` with a no-body status (204/205/304) or an out-of-range status — `HttpError` now validates its status at construction instead.
- `validatedBody()` reports malformed JSON as a clean `ValidationError` (400) instead of letting a raw `SyntaxError` surface as a 500.
- `validatedQuery()` no longer silently collapses repeated query keys (`?ids=1&ids=2`) to their last value.
- The internal per-request scope context key uses a `Symbol` (matching every other internal metadata key in this codebase) instead of a plain string, to rule out collisions with a host app's own context variables.
- `buildOpenApiDocument()` no longer emits a duplicate, conflicting path parameter when a route combines a `:name` URL segment with `validatedParam()`.
- `buildOpenApiDocument()` correlates `@ApiOperation()`/`@ApiResponse()` to the exact method declaration instead of matching by name alone, so a subclass overriding a route under the same method name with a different path/HTTP method no longer gets the wrong route's documentation.
- `buildOpenApiDocument()` recognizes Hono's constrained path-param syntax (`:id{[0-9]+}`) instead of leaving the constraint in the generated OpenAPI path.
- `buildOpenApiDocument()`'s module-tree walk is now shared with `assignModule()` (`walkModuleTree()`) instead of a separate, duplicated traversal.
- The README's "swap an implementation by environment" example didn't actually work — it injected the concrete `UserService` class while the module's `providers` could list `MockUserService` instead, which needle-di can't resolve for that token (`No provider(s) found for UserService`). Fixed to use an explicit `implementing` token, which is what actually lets one provider stand in for another.
- `initModule()` ran lifecycle hooks on controllers before providers, so a controller injecting a lifecycle-implementing provider (e.g. a `DbConnection`) could run its own `onModuleInit()` before that provider had finished initializing. Providers now run first, and `destroyModule()`'s reverse order tears controllers down before providers.
- `Config()` no longer leaves an unhandled promise rejection behind when a schema validates asynchronously and that promise later rejects (it was already rejected as unsupported, but the dangling promise itself was never handled).
- The provider lifecycle-hook check in `assignModule()` now reuses the same `hasOnModuleInit`/`hasOnModuleDestroy` guards `initModule()`/`destroyModule()` use, instead of a second, separately-maintained check.
- `Controller()` read class-level middleware (used by `@UseGuard()` on a controller) from the wrong prototype — a class decorator applied _above_ `@Controller()` (the natural-looking order) receives `@Controller()`'s already-wrapped class as its target, which `@Controller()`'s own closure could never see, so the middleware was silently never applied regardless of decoration order. Fixed to read from the instance's actual, fully-decorated prototype at call time instead of the decoration-time closure.
- A controller-wide `@UseGuard()` was wired as a `route.use('*', ...)` wildcard, which also ran for requests that never matched any of the controller's own routes — an unmapped sub-path or an unhandled HTTP method (e.g. an OPTIONS preflight) got denied with a 403 instead of falling through to a 404. Fixed by attaching class-level middleware to each registered route instead of the whole sub-router.

[0.1.0]: https://github.com/thomas3577/honest/releases/tag/v0.1.0

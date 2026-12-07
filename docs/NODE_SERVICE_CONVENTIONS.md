# Node.js Service Conventions

**Shared engineering standard for Nicola's Node.js services**

This document defines the default architecture and implementation conventions for Node.js services across projects. Base Lab is the reference implementation; ORIVA and future services should follow the same principles unless a documented project constraint justifies a deviation.

The goal is consistency and maintainability, not abstraction for its own sake. Apply the structure proportionally: an HTTP API, a background worker and a CLI do not need identical entrypoints or artificial route layers.

## 1. Default stack

- Node.js with TypeScript.
- npm as the default package manager.
- ECMAScript modules (ESM).
- TypeScript strict mode.
- Zod for runtime validation at external boundaries and environment configuration.
- Pino for structured application logging.
- ESLint and Prettier for static analysis and formatting.
- Node's test runner or the test framework already established by the repository.

Use the Node.js version declared by the project and its Docker image. Keep the local, CI and container versions aligned.

## 2. Standard service layout

For an HTTP service, use this structure as the starting point:

```text
service/
├── src/
│   ├── app.ts
│   ├── server.ts
│   ├── config/
│   │   └── env.ts
│   ├── errors/
│   ├── lib/
│   │   └── logger.ts
│   ├── lifecycle/
│   │   └── shutdown.ts
│   ├── modules/
│   │   └── <feature>/
│   │       ├── <feature>.route.ts
│   │       ├── <feature>.controller.ts
│   │       ├── <feature>.service.ts
│   │       └── <feature>.schema.ts
│   ├── providers/
│   │   ├── provider.types.ts
│   │   ├── provider.registry.ts
│   │   └── <provider>/
│   │       ├── <provider>.provider.ts
│   │       └── <provider>.schema.ts
│   ├── routes/
│   │   └── health.route.ts
│   └── types/
├── test/
├── Dockerfile
├── package.json
└── tsconfig.json
```

Not every directory must exist in every service. Add a layer when it has a clear responsibility; do not create empty folders or wrapper files just to match the tree.

For a background worker or CLI, keep the same separation of configuration, application/use-case logic, infrastructure adapters and process lifecycle. Use appropriate entrypoints such as `worker.ts` or `cli.ts`; do not invent HTTP routes or controllers where there is no HTTP interface.

## 3. Application and process entrypoints

### `app.ts`

- Composes the application: middleware, routes, error handlers and dependencies.
- Exposes an application instance or a `createApp(dependencies)` factory.
- Must not bind a network port or start the process.
- Should be importable by tests without opening sockets or starting background work.

### `server.ts`

- Is the HTTP process entrypoint.
- Loads validated configuration and constructs runtime dependencies.
- Creates the application and binds the HTTP server.
- Registers lifecycle and graceful-shutdown handlers.
- Owns process startup; avoid putting business logic here.

This separation makes the application independently testable and keeps process concerns outside the HTTP composition.

For non-HTTP services, preserve the same principle: separate runtime composition from the executable process entrypoint.

## 4. Configuration and environment

Centralize environment access in `src/config/env.ts`.

- Validate environment variables with Zod at startup.
- Export a typed, parsed configuration object.
- Apply defaults deliberately and validate URLs, enums, ports, timeouts and numeric ranges.
- Normalize optional empty strings where appropriate.
- Read `process.env` only in the configuration module; application modules consume typed configuration.
- Load dotenv only where local development requires it. Production should receive environment variables from its runtime.

Example:

```ts
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z
    .enum(["development", "test", "production"])
    .default("development"),
  HOST: z.string().trim().min(1).default("127.0.0.1"),
  PORT: z.coerce.number().int().positive().default(3000),
  LOG_LEVEL: z
    .enum(["fatal", "error", "warn", "info", "debug", "trace", "silent"])
    .default("info"),
});

export const env = envSchema.parse(process.env);
```

Invalid configuration should fail fast before the service starts accepting work.

## 5. Logging

Use one shared Pino logger, normally exported from `src/lib/logger.ts`.

- Use structured fields rather than interpolated log strings.
- Include a request, job or correlation ID when available.
- Log lifecycle events, operation outcomes, latency and useful provider metadata.
- Redact credentials, tokens, cookies and other secrets.
- Do not log full prompts, personal data or request bodies by default.
- Avoid scattered `console.log` calls in application code.

Use log levels consistently: debug for diagnostics, info for normal lifecycle and completed operations, warn for recoverable or rejected operations, and error for failed operations.

## 6. Lifecycle and graceful shutdown

Centralize process lifecycle handling, normally in `src/lifecycle/shutdown.ts`.

- Handle `SIGTERM` and `SIGINT`.
- Make shutdown idempotent; repeated signals must not start competing shutdown sequences.
- Stop accepting new HTTP requests or background jobs.
- Drain or cancel in-flight work according to the service's contract.
- Close queues, database pools, provider clients and other owned resources.
- Apply a bounded shutdown deadline and set a non-zero exit status on failure.
- Keep cleanup order explicit and observable in logs.

Do not use abrupt process termination as the normal shutdown path. A service that owns no external resources may use a smaller lifecycle implementation.

## 7. Feature module boundaries

HTTP feature modules use the following responsibilities:

| File | Responsibility |
| --- | --- |
| `<feature>.route.ts` | Registers HTTP methods, paths and middleware; connects routes to controllers. |
| `<feature>.controller.ts` | Handles HTTP input/output, invokes validation and calls application services. |
| `<feature>.service.ts` | Implements the use case and business/application logic; should not depend on Hono's request context. |
| `<feature>.schema.ts` | Defines Zod schemas and inferred input/output types for the module's boundaries. |

Keep modules cohesive and keep their internal implementation private. Shared contracts belong in an explicit shared location, not in another feature's internals.

For workers, consumers and scheduled jobs, use equivalent boundaries such as consumer/handler, processor and service. Preserve the separation of transport, validation and use-case logic without forcing HTTP terminology onto non-HTTP workloads.

## 8. Provider and external integration adapters

When a service integrates with interchangeable model providers, APIs or external systems:

- Define a provider-neutral interface in `provider.types.ts`.
- Keep each provider's HTTP calls, authentication, payload mapping, response parsing and provider-specific errors inside its adapter directory.
- Validate untrusted provider responses with Zod where the response shape matters.
- Use `provider.registry.ts` (or a clearly named factory/registry) to construct and resolve implementations.
- Inject the interface into application services; do not let controllers or business logic instantiate concrete providers.
- Normalize provider results and errors at the adapter boundary.

Even when the first implementation has one provider, keep the contract and construction boundary if provider replacement is a realistic requirement. Do not build a generic plugin framework for integrations that are not actually interchangeable.

## 9. Errors and HTTP boundaries

- Use typed application errors with stable error codes where callers need to distinguish failure cases.
- Map application/provider errors to transport responses at the boundary (for HTTP, in the controller or centralized error handler).
- Return safe, stable error messages to clients.
- Keep stack traces and internal causes in protected server logs, not public responses.
- Do not silently convert unexpected failures into success-shaped responses.

## 10. TypeScript, ESM and import aliases

Enable TypeScript strict mode. Prefer additional safety options such as `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` when compatible with the codebase.

Use the `@/` alias for imports rooted at `src/`. With current TypeScript versions, configure `paths` without `baseUrl`:

```json
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "types": ["node"],
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

- Install `@types/node` as a development dependency for Node.js globals and APIs.
- Keep `types: ["node"]` in the service tsconfig when the project uses an explicit types list.
- For NodeNext ESM source imports, use the emitted `.js` extension (for example, `import { env } from "@/config/env.js"`).
- TypeScript `paths` is a compile-time mapping; Node.js does not resolve it automatically.
- When emitting plain JavaScript with `tsc`, use `tsc-alias` after compilation (or an explicitly selected runtime/bundler that supports the alias).
- Do not add `baseUrl` solely to enable `paths`; it is deprecated in TypeScript 6 and unnecessary for this mapping.

## 11. Validation and quality gates

Every Node.js service should expose consistent scripts where applicable:

```bash
npm test
npm run typecheck
npm run lint
npm run format:check
npm run build
```

- Test services and providers independently using fakes or local test servers.
- Test HTTP behavior through the application instance without starting a real listener where possible.
- Keep live integration/smoke tests distinct from deterministic automated tests.
- Run the same required checks locally and in CI.
- A successful typecheck/build does not replace a live integration test; report each validation level separately.

## 12. Health and readiness

Keep process liveness separate from dependency readiness.

- A liveness endpoint answers whether the process is running and able to respond.
- A readiness endpoint (or equivalent check) answers whether required dependencies are usable.
- Do not make a lightweight liveness check perform model inference, expensive database queries or other costly work.

## 13. Documentation and deviations

Each service should document its purpose, configuration, local development commands, endpoints or job interfaces, deployment assumptions, tests and known limitations.

When a service intentionally deviates from this standard, record the reason in its architecture or decision documentation. A deviation is acceptable when it simplifies the service or reflects a real runtime constraint; unexplained stylistic drift is not.

Update the service README and relevant architecture, decision, roadmap and handoff documents when implementation or project direction changes.

## 14. Reference implementation

Base Lab's `apps/llm-gateway` is the reference implementation for the HTTP-service pattern, including:

- `src/app.ts` and `src/server.ts` separation;
- Zod environment validation;
- Pino logging;
- explicit lifecycle handling;
- feature modules split into route/controller/service/schema;
- provider contracts and registry;
- `@/` imports with a TypeScript build alias step.

ORIVA's inference gateway adopts this pattern. The standard is intended to be reused by future Node.js services, not treated as an ORIVA-only architecture.

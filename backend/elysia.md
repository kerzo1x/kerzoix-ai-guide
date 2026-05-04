# ELYSIA_CORE_SPEC
- **Runtime**: Use `bun` exclusively. NEVER use `npm`, `yarn`, or `pnpm`.
- **Architecture**: Strictly follow `/src/modules/{domain}/` with `routes.ts`, `services/`, and `dto/`.
- **Validation**: Mandatory `t.Object` for all routes. Use `t.Numeric()` for URL params.
- **Errors**: All errors must flow through global `exception-handler.ts`. Use `ApplicationException` (4xx) or `CriticalException` (5xx).
- **Auth**: Use `@elysiajs/jwt` + Redis for sessions/blacklisting.
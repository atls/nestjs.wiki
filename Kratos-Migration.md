# Migrating from @atls/nestjs-kratos

[Issue #445](https://github.com/atls/nestjs/issues/445) tracks the deprecation
of the NestJS wrapper, not of Ory Kratos itself. Existing package versions
remain installable; this migration does not remove the workspace.

## Session verification

Replace KratosModule, Whoami and WhoamiPipe with an application-owned Nest
provider or guard that calls the official Ory SDK. Configure FrontendApi with
the Ory public endpoint, not the Admin API, and call
[FrontendApi.toSession](https://www.ory.com/docs/reference/openapi/to-session).

- For browser sessions, forward the incoming Cookie header; for native-client
  sessions, carry the session token in X-Session-Token
- A successful response supplies the Ory session and identity for the
  application's authorization decision
- An HTTP 401 from Ory means the request is unauthenticated. Do not treat
  timeouts, network errors or Ory 5xx responses as a missing session; surface
  them as upstream failures according to the application's error policy
- Preserve any additional status required by the application's flow. Do not
  collapse every SDK error into a null session

Verify at least one valid session, an invalid or expired session, and an
unavailable Ory endpoint. The latter must not silently log the user out.

## Browser flows and imports

- Keep login, registration and logout in the application and use
  [Ory's browser flows](https://www.ory.com/docs/kratos/self-service).
  Replace assumptions about the wrapper's redirect and completion routes
  with the application's configured callback and return URLs
- Import Ory types and clients from the SDK directly, rather than from the
  wrapper's re-exports
- Remove @atls/nestjs-kratos from the consumer's manifest after its imports
  and module registration have been replaced

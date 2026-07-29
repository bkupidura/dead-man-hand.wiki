# Authentication
By default **every** endpoint below requires authentication - a bearer token (`Authorization: Bearer <token>`) or a valid signed URL (`?e=...&s=...`). This also applies to `/ready`, `/healthz`, `/metrics` and `/debug` - if you scrape metrics or use health checks, list them in `auth.anonymous_scope` or provide bearer token for a tool checking those endpoints. See `Configuration` and `Security` pages for how to set up tokens and scopes.

# Global endpoints

## GET /ready
Endpoint which might be used for readiness probe.

## GET /healthz
Endpoint which might be used for livenesss probe.

## GET /metrics
Prometheus metrics endpoint.

## GET /debug
Go profiler endpoint. This endpoint is disabled by default. Add `debug: true` to config to enable.

# DMH component endpoints

## GET /alive
Human friendly page with an "I am alive" button. It should be used to confirm that you are still alive if you are human.

## GET/POST /api/alive
Endpoint used to update `LastSeen` in `DMH` and `Vault`. It should be used to confirm that you are still alive if you are marked as alive by other tools / systems (computers).

## POST /api/action/test
Endpoint used to test (run without saving) action.

## GET /api/action/store
Endpoint used to get all stored actions.

## POST /api/action/store
Endpoint used to create new action.

## GET /api/action/store/{actionUUID}
Endpoint used to get single action.

## DELETE /api/action/store/{actionUUID}
Endpoint used to delete action.

# Vault component endpoints

## GET /api/vault/alive/{clientUUID}
Endpoint used to update `LastSeen` in `Vault` (its automatically called when user visits `/api/alive` or `/alive` in `DMH`).

## GET/HEAD /api/vault/store/{clientUUID}/{secretUUID}
Endpoint used to get secret from `Vault`. `HEAD` can be used to check if a secret is available without fetching it.

## POST /api/vault/store/{clientUUID}/{secretUUID}
Endpoint used to create new secret.

## DELETE /api/vault/store/{clientUUID}/{secretUUID}
Endpoint used to delete secret.
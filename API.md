# Global endpoints

## GET /ready
Endpoint which might be used for readiness probe.

## GET /healthz
Endpoint which might be used for livenesss probe.

## GET /metrics
Prometheus metrics endpoint.

## GET /debug
Go profiler endpoint. This endpoint is disabled by default. Add `debug: true` to `DMH` config to enable.

# DMH component endpoints

## GET/POST /api/alive
Endpoint used to update `LastSeen` in `DMH` and `Vault`.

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
Endpoint used to update `LastSeen` in `Vault` (its automatically called when user visits `/api/alive` in `DMH`).

## GET /api/vault/store/{clientUUID}/{secretUUID}
Endpoint used to get secret from `Vault`.

## POST /api/vault/store/{clientUUID}/{secretUUID}
Endpoint used to create new secret.

## DELETE /api/vault/store/{clientUUID}/{secretUUID}
Endpoint used to delete secret.
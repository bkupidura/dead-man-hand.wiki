All config options can be provided as environment variables.

`DMH_REMOTE_VAULT__URL -> remote_vault.url`

`DMH_COMPONETS = "dmh," -> componets=["dmh"]`

Top-level `debug: true` enables the Go profiler under `/debug` (see `API` page). Disabled by default.

# Authentication config
The HTTP API (both `DMH` and `Vault` component) requires authentication by default - `auth` config is not optional unless you explicitly set `auth.enabled: false` (see `Security` page). Generate tokens/secrets with `dmh-cli crypt generate-bearer` / `generate-signed-secret` (see `CLI` page).

Two separate steps happen per request: authentication resolves *who* is asking (a bearer token, a signed URL, or nobody), then authorization checks whether that caller's `scope` (or `auth.anonymous_scope`, for nobody) covers the requested path.
```
auth:
  # paths (in scope notation, '/' -> ':') which skip authentication, eg. for
  # Prometheus scraping /metrics or health checks hitting /healthz, /ready
  anonymous_scope:
    - metrics
    - healthz
    - ready
  bearer:
    token:
      - name: my-token # any unique name, only used in logs
        hash: 6e529315274fd842da9323d9af0805bbef21bd90d2cb30b3cab8fab882d20067 # sha256 from dmh-cli crypt generate-bearer
        scope: # what this token can access, same notation as anonymous_scope
          - api
  signed_url:
    secret: "72abede41abd424d838f93a1508d7007278df6ab057d35e037bface291adae49" # from dmh-cli crypt generate-signed-secret, generate your own - pin this in production, see Security page
    ttl: 24 # hours a {sig_auth:<page>} link stays valid, default 24
```

## Scopes
A scope is a URL path with `/` replaced by `:`, eg. `/api/action/store/<uuid>` -> `api:action:store:<uuid>`.

A scope grants access to its exact path *and everything below it* - `api:action` covers `/api/action`, `/api/action/store`, `/api/action/store/<uuid>`, etc. It matches whole path segments only, so `api:action` does **not** cover `/api/actionx`. A token can list multiple `scope` entries; access is granted if *any* of them cover the requested path.

`auth.anonymous_scope` uses the exact same notation and mechanism, but grants that access to *anyone*, without any credential at all - anything listed there is effectively public. That's fine for `metrics`/`healthz`/`ready`, but think twice before adding `alive`/`api:alive` (see `Alive-probe` page) - it lets anyone reset your `LastSeen` indefinitely, silently preventing `DMH` from ever considering you dead.

A signed URL's scope is derived automatically from the exact page it was signed for - it is never broader than that one page. 

**Scopes are path-only** - a scope does not distinguish HTTP methods, so a token scoped for a path can `GET`, `POST` or `DELETE`.
# DMH config
```
components:
  - dmh
auth:
  anonymous_scope:
    - metrics
    - healthz
    - ready
  bearer:
    token:
      - name: my-token
        hash: 6e529315274fd842da9323d9af0805bbef21bd90d2cb30b3cab8fab882d20067
        scope:
          - api
  signed_url:
    secret: "72abede41abd424d838f93a1508d7007278df6ab057d35e037bface291adae49" # generate your own - pin this in production, see Security page
    ttl: 24
state:
  file: /data/state.json # where to save dmh data
# address to vault
remote_vault:
  client_uuid: random-uuid-dont-copy # generate new, random, UUID
  url: https://remote-vault-url
  # plaintext bearer token DMH sends as `Authorization: Bearer <token>` to Vault.
  # sha256(token) must match the "dmh-client" hash in Vault's own config below,
  # and that token's scope must cover api:vault:store:<client_uuid> / api:vault:alive:<client_uuid>
  token: "WMBWi_bziQ54jS9RnyrTjA-Z4cCwR4ri58W-bWmaZIA"
# how to treat `Action.ProcessAfter`, `Action.MinInterval` - supported values 'minute', 'hour'.
# `action.process_unit` should match between DMH and Vault.
action:
  process_unit: hour
# configuration for all execute plugins
execute:
  plugin:
    bulksms:
      routing_group: premium
      token:
        id: "auth-token-id"
        secret: "auth-token-secret"
    mail:
      username: "username"
      password: "password"
      server: smtp.server.com
      from: dmh@some-domain.com
      tls_policy: tls_mandatory
    exec:
      allowed_paths:
        - /opt/dmh-scripts/wipe-disk.sh
```

# Vault config
```
components:
  - vault
auth:
  bearer:
    token:
      # scope should match the client_uuid used by DMH's remote_vault.client_uuid
      # hash below is sha256 of DMH's remote_vault.token above (dmh-cli crypt generate-bearer)
      - name: dmh-client
        hash: 4214d2aeccdc4a751d891be59d856e7905e6d9c4903469cca6e30be972d82483
        scope:
          - api:vault:store:random-uuid-dont-copy
          - api:vault:alive:random-uuid-dont-copy
vault:
  # key used to encrypt vault data at-rest - `dmh-cli crypt generate-age-key` to generate new private key
  key: AGE-SECRET-KEY-PQ-1HEAAQLYVV72ZMQTD8XDQ3UHMAU5479HLA5SXCQZWRSYXVAHSETDSKQHAZN
  file: /data/vault.json # where to save vault data
# how to treat `Secret.ProcessAfter` - supported values 'minute', 'hour'.
# `action.process_unit` should match between DMH and Vault.
action:
  process_unit: hour
```

# DMH+Vault config (NOT RECOMMENDED)
Running DMH+Vault together is not recommended. This is not safe, as attacker gaining access to system gets access to both components.

**This defeats whole DMH security/privacy.** USE ONLY FOR TESTING.

```
components:
  - vault
  - dmh
auth:
  bearer:
    token:
      # hash is sha256 of the remote_vault.token below (dmh-cli crypt generate-bearer)
      - name: my-token
        hash: 6f105ca6fbe9d970e8de49beea358325c074ea1eab868871ccb0f1e4b55d8f1f
        scope:
          - api # covers both DMH and Vault endpoints
vault:
  # key used to encrypt vault data at-rest - `dmh-cli crypt generate-age-key` to generate new private key
  key: AGE-SECRET-KEY-PQ-1HEAAQLYVV72ZMQTD8XDQ3UHMAU5479HLA5SXCQZWRSYXVAHSETDSKQHAZN
  file: /data/vault.json # where to save vault data
state:
  file: /data/state.json # where to save dmh data
# address to vault
remote_vault:
  client_uuid: random-uuid-dont-copy # generate new, random, UUID
  url: http://127.0.0.1:8080
  # DMH talking to Vault in the same process still goes over HTTP - same
  # plaintext-token/hash relationship as the split DMH/Vault config above
  token: "7GrKLd-tEm2wzdR1PT9khaIBuEQduvG1hHRmr9Jivdo"
# how to treat `Action.ProcessAfter`, `Action.MinInterval`, `Secret.ProcessAfter` - supported values 'minute', 'hour'
action:
  process_unit: hour
# configuration for all execute plugins
execute:
  plugin:
    bulksms:
      routing_group: premium
      token:
        id: "auth-token-id"
        secret: "auth-token-secret"
    mail:
      username: "username"
      password: "password"
      server: smtp.server.com
      from: dmh@some-domain.com
      tls_policy: tls_mandatory
    exec:
      allowed_paths:
        - /opt/dmh-scripts/wipe-disk.sh
```
# Instalation
By default `dmh-cli` is installed in docker container.

If you need to install it manually:
- Clone `dead-man-hand` repo
- Run `make build` (inside `cmd` subdirectory you would find `dmh-cli` binary).

# Usage
## Global flags
`--server`/`-s` sets the `DMH` HTTP address (default `http://127.0.0.1:8080`). `--token`/`-t` sets the bearer token used to authenticate requests (can also be set with `DMH_TOKEN` env variable). Required unless the server has `auth.enabled: false`.
```
% dmh-cli --server https://dmh-domain --token <bearer-token> action ls
```

## alive subcommand
Update `DMH` and `Vault` `LastSeen` information
```
% dmh-cli alive update
```

## action subcommand
### add
Add new action to `DMH`, `data` parameter will be encrypted.
```
% dmh-cli action add --comment comment --kind bulksms --process-after 10 --data '{"message": "some secret message", "destination": ["+48123"]}'
Action added successfully
```
```
$ cat actions.yaml
- kind: dummy
  data: '{"message": "test nested"}'
  process_after: 1
  min_interval: 0
  comment: test with nestes json in yaml
- kind: dummy
  data:
    message: test nice yaml
  process_after: 2
  min_interval: 1
  comment: test with nice yaml
$ dmh-cli action add -f actions.yaml
Actions added successfully
```
### list / ls
List all stored actions from `DMH`.
```
% dmh-cli action ls | jq
[
  {
    "kind": "bulksms",
    "process_after": 10,
    "min_interval": 0,
    "comment": "comment",
    "data": "YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IG1sa2VtNzY4eDI1NTE5IC...",
    "uuid": "b9a95651-2cd6-4d73-9b95-eed96c151174",
    "processed": 0,
    "last_run": "0001-01-01T00:00:00Z"",
    "encryption": {
      "kind": "mlkem768x25519",
      "vault_url": "http://127.0.0.1:8080/api/vault/store/random-uuid-dont-copy/b9a95651-2cd6-4d73-9b95-eed96c151174"
    }
  }
]
```
### delete
Delete action from `DMH`
```
 % dmh-cli action delete --uuid b9a95651-2cd6-4d73-9b95-eed96c151174
Action deleted successfully
```
### test
Perform action test.

**THIS IS RECOMENDATED BEFORE USING `action add`, TO CONFIRM THAT PROVIDED `data` is valid.**
```
% dmh-cli action test --kind dummy --data '{"message": "test"}'
Action tested successfully
```
**WARNING: with `--file`, ALL actions from the file are executed immediately - only use this on actions you actually want to run right now.**
```
$ cat actions.yaml
- kind: dummy
  data: '{"message": "test nested"}'
  process_after: 1
  min_interval: 0
  comment: test with nestes json in yaml
- kind: dummy
  data:
    message: test nice yaml
  process_after: 2
  min_interval: 1
  comment: test with nice yaml
$ dmh-cli action test -f actions.yaml
Actions tested successfully
```

## crypt subcommand
Key/token generation helpers - none of these talk to the `DMH` server, they just print material you paste into your config.
### generate-bearer
Generate a new bearer token. Put `sha256` under `auth.bearer.token[].hash` in `DMH` config, and use the plaintext token as `--token`/`DMH_TOKEN` for `dmh-cli` or as `Authorization: Bearer <token>` header.
```
% dmh-cli crypt generate-bearer
BearerToken: <plaintext-token>
SHA256: <hex-encoded-sha256-of-token>
```
### generate-signed-secret
Generate a new signed URL secret for `auth.signed_url.secret`.
```
% dmh-cli crypt generate-signed-secret
SignedURLSecret: <secret>
```
### generate-age-key
Generate a new post-quantum (ML-KEM-768 + X25519) [age](https://github.com/FiloSottile/age) private key for `vault.key`.
```
% dmh-cli crypt generate-age-key
PrivateKey: AGE-SECRET-KEY-PQ-1...
```
## vault subcommand
Maintenance of `vault.file`. Runs directly on the file, `vault` must be stopped, otherwise it will overwrite the modified file.

### rotate-key
Re-encrypt all secrets in `vault.file` with a new key. Keys can be passed with `DMH_VAULT_OLD_KEY`/`DMH_VAULT_NEW_KEY` env variables instead of flags.
```
% dmh-cli vault rotate-key --file vault.json --old-key AGE-SECRET-KEY-PQ-1... --new-key AGE-SECRET-KEY-PQ-1...
Vault key rotated successfully, set vault.key in config to the new key
```
### purge-secret
Purge secrets from `vault.file`, even when they are not released yet (`vault` API allows to delete only released secrets). Secret UUID is the same as action UUID (`dmh-cli action list`), client UUID is `remote_vault.client_uuid` from `DMH` config. `--uuid` can be repeated, nothing is purged when any of the secrets is missing. Vault key is not needed, secrets are not decrypted.
```
% dmh-cli vault purge-secret --file vault.json --client-uuid <client-uuid> --uuid <secret-uuid> --uuid <secret-uuid>
Vault secrets purged successfully
```
Secrets of actions already deleted from `DMH` are not listed by `dmh-cli action list`, compare secrets stored in `vault.file` with actions stored in `DMH`:
```
% jq -r '.["<client-uuid>"].secrets | keys[]' vault.json
% dmh-cli action ls | jq -r '.[].uuid'
```

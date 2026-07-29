`Vault` is very simple encrypted data store.

It is responsible for:
- Storing encrypted private keys

To ensure private keys can be fetched only when user is considered dead, `Vault` have own `LastSeen` information and its not depending on `DMH` `LastSeen`.

`Vault` can be also hosted as [AWS Lambda](https://github.com/bkupidura/dead-man-hand/blob/main/examples/aws-lambda-vault/Readme.md).

Vault will `release` secret when user was `LastSeen` `ProcessAfter` number of `action.process_after` (default hours) ago. Each action have unique secret, each secret can have different `ProcessAfter`.

Only `released` secrets can be fetched/deleted.

`Vault`'s HTTP endpoints require authentication like `DMH`'s (see `Security` and `Configuration` pages) - give the token `remote_vault.token` in `DMH` config a scope matching `remote_vault.client_uuid` (eg. `api:vault:store:<client_uuid>`, `api:vault:alive:<client_uuid>`).
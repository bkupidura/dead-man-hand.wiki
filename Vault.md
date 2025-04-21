`Vault` is very simple encrypted data store.

It is responsible for:
- Storing encrypted private keys

To ensure private keys can be fetched only when user is considered dead, `Vault` have own `LastSeen` information and its not depending on `DMH` `LastSeen`.

`Vault` can be also hosted as [AWS Lambda](https://github.com/bkupidura/dead-man-hand/blob/main/examples/aws-lambda-vault/Readme.md).

Vault will `release` secret when user was `LastSeen` `ProcessAfter` number of `action.process_after` (default hours) ago. Each action have unique secret, each secret can have different `ProcessAfter`.

Only `released` secrets can be fetched/deleted.

## API
```
/api/vault/alive/{clientUUID} - updates `Vault` `LastSeen` for a client (`DMH` instance)
/api/vault/store/{clientUUID}/{secretUUID} - create, get, delete vault secret
```
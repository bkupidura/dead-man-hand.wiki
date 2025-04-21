`DMH` is main component of `dead-man-hand` which implements whole logic.

It is responsible for:
- Storing encrypted actions
- Uploading private encryption keys to Vault
- Get private encryption keys from Vault
- Delete private encryption keys from Vault (when action was executed)
- Executing actions
- Updating Vault information when user was last seen

`DMH` will try to execute action when user was `LastSeen` `ProcessAfter` number of `action.process_after` (default hours) ago. Each action can heave different `ProcessAfter`.

Till `Vault` will not `release` private key, **action will not be executed, as its stored in encrypted form!**

## API
```
/api/alive - updates `DMH` and `Vault` `LastSeen`
/api/action/test - perform action test
/api/action/store - create, list action(s)
/api/action/store/{actionUUID} - get, delete action
```
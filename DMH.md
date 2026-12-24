`DMH` is main component of `dead-man-hand` which implements whole logic.

It is responsible for:
- Storing encrypted actions (each action is encrypted with unique post-quantum ML-KEM-768 + X25519 age key)
- Uploading private encryption keys to Vault
- Get private encryption keys from Vault
- Delete private encryption keys from Vault (when action was executed)
- Executing actions
- Updating Vault information when user was last seen

`DMH` will try to execute action when user was `LastSeen` `ProcessAfter` number of `action.process_after` (default hours) ago. Each action can heave different `ProcessAfter`.

Till `Vault` will not `release` private key, **action will not be executed, as its stored in encrypted form!**
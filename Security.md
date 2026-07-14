# Run DMH and Vault on different servers / locations
Deploy the `DMH` component and `vault` component on separate machines - ideally in different datacenters or use separate service providers (ex. self-host for `dmh` and `AWS` for `vault`). Never enable both components in a single instance for production.

**WHY**: Decryption requires both: `DMH` holds the encrypted action, `vault` holds the encryption key. This split is the core of the design - a single compromised system reveals nothing usable. If both live on the same host (or the same admin/provider controls both), that split collapses and anyone with access can decrypt everything before you are dead.

# Use TLS for every connection (strongly recommended)
Terminate HTTPS/TLS in front of both `DMH` and `vault`. Make sure remote_vault.url uses https://. **Never run production traffic over plain http://.**

**WHY**: When DMH stores an action it sends the age private key (encryption key) to `vault`, and when it decrypts an action it fetches that key back. Over HTTP these keys are visible in plain text in the network.

# Restrict network access to DMH
Put DMH behind authentication (reverse proxy with auth, VPN, mTLS, or allowlist) and expose it only to yourself.

**WHY**: `DMH` exposing all API endpoints without authentication - its your responsibility to make them secure.

# Understand recurring actions (`min_interval` > 0) keep keys alive
Actions with `min_interval > 0` run repeatedly and their key is never deleted from `vault`. Use min_interval: 0 unless you specifically need job to be executed forever.

**WHY**: With `min_interval: 0`, `DMH` deletes the key from the Vault right after the action runs. With `min_interval > 0` the action runs forever and its key must stay in the Vault indefinitely.

# Keep `process_unit` aligned between `DMH` and `vault`
Use the same process_unit on `DMH` and `vault`.

**WHY**: Release timing is computed independently on each side from configured `process_unit`. `DMH` decides when to attempt decryption, `vault` decides when to release the key. If the two deployments disagree on whether `process_after` counts hours vs. minutes the switch can fire too early or too late.
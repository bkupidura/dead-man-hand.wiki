All config options can be provided as environment variables.

`DMH_REMOTE_VAULT__URL -> remote_vault.url`

`DMH_COMPONETS = "dmh," -> componets=["dmh"]`

# DMH config
```
components:
  - dmh
state:
  file: /data/state.json # where to save dmh data
# address to vault
remote_vault:
  client_uuid: random-uuid-dont-copy # generate new, random, UUID
  url: https://remote-vault-url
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
```

# Vault config
```
components:
  - vault
vault:
  # key used to encrypt vault data at-rest - `age-keygen` to generate new private key
  key: AGE-SECRET-KEY-1DM8K50X86KHCPQ3PPZ52PVLJLMGDCGMA0WMGD406SGLJ2JAN7R4S2GLM6W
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
vault:
  # key used to encrypt vault data at-rest - `age-keygen` to generate new private key
  key: AGE-SECRET-KEY-1DM8K50X86KHCPQ3PPZ52PVLJLMGDCGMA0WMGD406SGLJ2JAN7R4S2GLM6W
  file: /data/vault.json # where to save vault data
state:
  file: /data/state.json # where to save dmh data
# address to vault
remote_vault:
  client_uuid: random-uuid-dont-copy # generate new, random, UUID
  url: http://127.0.0.1:8080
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
```
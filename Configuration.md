```
# running vault and dmh together is not recomendated, please use this only for tests.
components:
  - vault
  - dmh
vault:
  # key used to encrypt vault data at-rest - `age-keygen` to generate new private key
  key: AGE-SECRET-KEY-1DM8K50X86KHCPQ3PPZ52PVLJLMGDCGMA0WMGD406SGLJ2JAN7R4S2GLM6W
  file: vault.json # where to save vault data
state:
  file: state.json # where to save dmh data
# each alive probe can use any of execute plugins
alive:
  - process_after: 23 # execute this probe after 23 hours from `LastSeen`
    min_interval: 12 # dont execute this probe more offten than every 12 hours
    kind: mail
    data:
      message: Are you still alive? Please confirm by clicking https://dmh-domain:8080/api/alive
      subject: Still ok?
      destinaton:
        - owner@domain.com
  - process_after: 36 # execute this probe after 36 hours from `LastSeen`
    min_interval: 24 # dont execute this probe more offten than every 24 hours
    kind: bulksms
    data:
      message: Are you ok? Please click https://dmh-domain:8080/api/alive
      destination:
        - +48123456678
        - +48987654321
# address to vault
remote_vault:
  client_uuid: random-uuid-dont-copy # generate new, random, UUID
  url: http://127.0.0.1:8080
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
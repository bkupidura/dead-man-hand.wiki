# dummy
Dummy plugin can be used for tests. It will just log user message during execution.

## Payload
```
{
  "message": "some message"
}
```

## CLI
`dmh-cli action add --kind dummy --process-after 10 --data '{"message": "some messsage"}'`

# json_post
Json_post plugin will send `HTTP` `POST` request with `application/json` content-type. It can be used to interact with external systems (remove data, post some blog article, etc).

## Payload
```
{
  "url": "https://some-address.com",
  "headers": {
    "header1": "value1",
    "header2": "value2"
  },
  "data": {
    "action": "delete-isos",
    "token": "very-secret-token",
    "timeout": 3600
  },
  "success_code": [
    200
  ]
}
```

## CLI
`dmh-cli action add --kind json_post --process-after 10 --data '{"url": "https://some-address.com", "headers": {"header1": "value1", "header2": "value2"}, "data": {"action": "delete-isos", "token": "very-secret-token", "timeout": 3600}, "success_code": [200]}'`

# mail
Mail plugin will send mail over `SMTP` protocol.

## Config
```
execute:
  plugin:
    mail:
      username: "username"
      password: "password"
      server: "smtp.server.com"
      from: "from@address.com"
      tls_policy: tls_mandatory
```

## Payload
```
{
  "message": "some message",
  "destination": [
    "address@one.com",
    "address2@two.com"
  ],
  "subject": "mail subject"
}
```

## CLI
`dmh-cli action add --kind mail --process-after 10 --data '{"message": "some message", "destination": ["address@one.com", "address2@two.com"], "subject": "mail subject"}'`

# bulksms
BulkSMS plugin will send SMS with [bulksms](https://bulksms.com) HTTP API.

## Config
```
execute:
  plugin:
    bulksms:
      routing_group: standard
      token:
        id: "bulksms-auth-token-id"
        secret: "bulksms-auth-token-secret"
```

## Payload
```
{
  "message": "some message",
  "destination": [
    "+4812345",
    "+1123456"
  ]
}
```

## CLI
`dmh-cli action add --kind bulksms --process-after 10 --data '{"message": "some message", "destination": ["+4812345", "+1123456"]}'`

# exec
Exec plugin runs a local binary/script directly via `os/exec`, with **no shell involved** - no pipes, redirects, or shell metacharacter interpretation. `allowed_paths`/`denied_paths` restrict which paths can run - see `Security` page, leaving both unset allows any path. The official image is Alpine-based (includes `/bin/sh` and busybox tools) - if your script needs something beyond that, build your own image `FROM ghcr.io/bkupidura/dead-man-hand:latest` and install it there.

## Config
```
execute:
  plugin:
    exec:
      allowed_paths:
        - "/opt/dmh-scripts/wipe-disk.sh" # wipes only the disk passed via --disk
      denied_paths:
        - "/opt/dmh-scripts/wipe-everything.sh" # wipes the whole host, kept out even though it lives next to the allowed script
      max_timeout: 300
      deny_inherit_env: true
```
An entry is either an exact path, or a directory prefix ending in `/`. `max_timeout` (seconds) caps the per-action `timeout` below, defaults to 300 if unset. `deny_inherit_env: true` rejects actions with `inherit_env: true` and `deny_env: true` rejects actions which set `env` - see `Security` page.

## Payload
```
{
  "path": "/opt/dmh-scripts/wipe-disk.sh",
  "args": ["--disk", "/dev/sdb", "--confirm"],
  "env": {"WIPE_METHOD": "shred"},
  "inherit_env": false,
  "timeout": 30,
  "exit_code": [0],
  "output_regex": "^disk wiped$"
}
```
`path` must be an absolute path. The process starts with only the variables listed in `env`. With `inherit_env: true` it also gets all of DMH's own environment variables, including secrets passed to DMH as `DMH_*` variables (ex. `DMH_REMOTE_VAULT__TOKEN`). Admin can forbid `inherit_env: true` with `execute.plugin.exec.deny_inherit_env: true` and `env` with `execute.plugin.exec.deny_env: true`. `timeout` (seconds) is capped at `execute.plugin.exec.max_timeout` (see Config, defaults to 300).

## CLI
`dmh-cli action add --kind exec --process-after 10 --data '{"path": "/opt/dmh-scripts/wipe-disk.sh", "args": ["--disk", "/dev/sdb", "--confirm"], "timeout": 30, "exit_code": [0]}'`
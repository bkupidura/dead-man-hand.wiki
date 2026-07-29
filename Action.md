Action is *something* which will be executed after your are dead.

If action have `min_interval` set to value bigger than `0`, action will be executed *MULTIPLE* times (possibly forever).

`{..., "process_after": 10, "min_interval": 0}` - action will be executed *ONCE* after 10 hours from last seen.

`{..., "process_after": 10, "min_interval": 6}` - action will be executed first time after 10 hours from last seen, and then every 6 hours.

**WARNING: Be aware that actions with `min_interval` > 0, never removes private key from `Vault`.**

## Payload
```
{
  "kind": "bulksms",
  "process_after": 10,
  "min_interval": 0,
  "commment": "comment",
  "data": "{\"message\": \"some message\", \"destination\": [\"+481234567\"]}"
}
```

## Signed links in `data`
Any `data` field can contain `{sig_auth:<page>}` placeholders, eg. `{sig_auth:alive}`. When the action runs, `DMH` replaces the placeholder with a time-limited signed URL for `<page>`, so a mail/sms message can include a pre-authenticated link without exposing a permanent bearer token. See `Alive-probe` and `Configuration` wiki page for more details.
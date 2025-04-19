`DMH` and `Vault` needs to be informed that you are still there to be able to execute action when you would be dead.

Easiest way to achive that is to visit `http://dmh-domain/api/alive`.

`/api/alive` will update both `DMH` and `Vault` `LastSeen` information.

## Reminders
If you need automated way to send you information that you need to confirm that you are still alive, just use regular `actions`:

```
{
  "kind": "mail",
  "process_after": 24,
  "min_interval": 20,
  "data": "{\"message\": \"Are you still alive? Please visit https://dmh-domain/api/alive\", \"subject\": \"Are you good?\", \"destination\":[\"email@address.com\"]"
}
```

This will send mail after 24 hours of abstence, and then will repeat this action every 20 hours.

You can build "layers" of reminders:
```
{
  "kind": "mail",
  "process_after": 24,
  "min_interval": 30,
  "data": "..."
}
{
  "kind": "bulksms",
  "process_after": 72,
  "min_interval": 72,
  "data": "..."
}
{
  "kind": "bulksms",
  "process_after": 168,
  "min_interval": 168,
  "data": "..."
}
```
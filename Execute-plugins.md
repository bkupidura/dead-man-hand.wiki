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
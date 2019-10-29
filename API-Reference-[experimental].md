# User Endpoints

## /channel/list
### Get all channels.

Response:
* success:
```json
{
  "channels": [
    {
      "uuid": "<uuid of the channel [string, uuid]>",
      "name": "<name of the channel [string]>"
    }
  ]
}
```

## /channel/members
### Get all members in a channel.

Required parameters:
- `channel`: uuid of the channel \[*string*, *uuid*]

Response:
* success:
```json
{
  "users": [
    {
      "uuid": "<uuid of the user [string, uuid]>",
      "name": "<name of the user [string]>"
    }
  ]
}
```
* the channel does not exist:
```json
{
  "error": "channel_not_found"
}
```

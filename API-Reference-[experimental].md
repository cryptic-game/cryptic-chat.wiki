# User Endpoints

## /channel/list
### Get all channels.

No parameters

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

## /channel/join
### Join into a channel.

Required parameters:
- `channel`: uuid of the channel \[*string*, *uuid*]

Response:
* success:
```json
{
  "success": true
}
```
* the channel does not exist:
```json
{
  "error": "channel_not_found"
}
```
* the user does not exist:
```json
{
  "error": "user_not_found"
}
```

## /channel/leave
### Leave from a channel.

Required parameters:
- `channel`: uuid of the channel \[*string*, *uuid*]

Response:
* success:
```json
{
  "success": true
}
```
* the user is not in the channel:
```json
{
  "success": "false"
}
```
* the channel does not exist:
```json
{
  "error": "channel_not_found"
}
```
* the user does not exist:
```json
{
  "error": "user_not_found"
}
```

## /message/send
### Send a message.

Required parameters:
- `channel`: uuid of the channel \[*string*, *uuid*]
- `message`: content of the message \[*string*]

Response:
* success:
```json
{
  "success": true
}
```
* the channel does not exist:
```json
{
  "error": "channel_not_found"
}
```

## /message/whisper
### Whisper a message.

Required parameters:
- `channel`: uuid of the channel \[*string*, *uuid*]
- `message`: content of the message \[*string*]
- `target`: uuid of the target user \[*string*, *uuid*]

Response:
* success:
```json
{
  "success": true
}
```
* the channel does not exist:
```json
{
  "error": "channel_not_found"
}
```
* the user does not exist:
```json
{
  "error": "user_not_found"
}
```
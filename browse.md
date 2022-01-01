# /youtube/v1/browse
## Requests
This is the endpoint which provides data for the guide menus.

The body format is:

```json
{
  "context": {
    "client": {
      "clientName": "WEB",
      "clientVersion": "2.20211129.09.00"
    }
  },
  "browseId": "{ID}",
  "params": "{PARAM}"
}

```

The secondary format is:

```json
{
  "context": {
    "client": {
      "clientName": "WEB",
      "clientVersion": "2.20211129.09.00"
    }
  },
  "continuation": "{CONT}",
  "params": "{PARAM}"
}
```

The only param I know is `wgYCCAA=` which is to show unavailable videos in playlists (or other lists, not sure)

Continuation and params are protobuf objects coded in base64. I don't know much about the params inside of these, but you can decode them like any other protobuf object. Continuation has a second protobuf object in base64 inside of the first one for params.


browseId can be a video ID, channel ID, playlist ID, or a custom pre-defined string.

These custom strings include:
 - FEwhat_to_watch
 - FEexplore
 - FEsubscriptions
 - FElibrary
 - FEhistory
 - VLWL
 - FEdownloads
 - FEstorefront
 - SPunlimited
 - SPaccount_overview
 - SPreport_history
 - FEguide_builder

(and I'm sure there are more.)

browseId's are commonly returned in other routes in order to reference videos, channels, or menu interactions(?).

To get the browseId for a channel's uploaded playlist, change the first 'UC' to 'UU', and then add 'VL' in front of that.

## Responses
TBD
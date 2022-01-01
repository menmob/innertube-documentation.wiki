# Examples Of Objects
Show unavailable videos on `browse`: `wgYCCAA=`

Continuation token for playlists on `browse`: `4qmFsgJNEhpWTFVVQ3YxUGQyNG9QRXJ3NVM3ekpXbHRuURoUQ0FGNkJsQlVPa05IVWNJR0FnZ0GaAhhVVUN2MVBkMjRvUEVydzVTN3pKV2x0blE%3D`

# Cyberchef

[Here is a link to a cyberchef recipe to decode innertube protobuf objects.](https://gchq.github.io/CyberChef/#recipe=Fork('%5C%5Cn','%5C%5Cn',false)Find_/_Replace(%7B'option':'Simple%20string','string':'%253D'%7D,'%3D',true,false,true,false)From_Base64('A-Za-z0-9%2B/%3D',true)Fork('%5C%5Cn','%5C%5Cn',false)Protobuf_Decode('%5Cn',false,false)JSON_Beautify('%20%20%20%20',false)&input=NHFtRnNnSk5FaHBXVEZWVlEzWXhVR1F5Tkc5UVJYSjNOVk0zZWtwWGJIUnVVUm9VUTBGR05rSnNRbFZQYTA1SVZXTkpSMEZuWjBHYUFoaFZWVU4yTVZCa01qUnZVRVZ5ZHpWVE4zcEtWMngwYmxFJTNE)

# Oddities
## Character Replacements
Innertube will replace certain parts of the base64 encoding with different characters.
### Playlist Continuation
In the main continuation token, the base64 character `=` (which is padding in base64) will be replaced with the URL encoding of `=`, which is `%3D`. Note that this is _not_ a token used in a URL as far as I know.

In the params protobuf object, which is stored at index 3 in the main continuation token (and is coded in base64 initially), the `=` is replaced the same way, and `/` is replaced with `_`. I assume this is again due to URL encoding. 

The page protobuf object, which is stored at index 15 of the params object (and again it is initially coded in base64), is a bit odd. It has `PT:` added to the beginning of the base64 encoded object. You can safely remove this to be able to decode the page object. Once it is coded, Innertube removes the `=` character entirely (does NOT replace it), and replaces `+` and `/` with `_`.

# Examples of Decoded Objects
## Playlist Continuation Token

### Continuation Object
`4qmFsgJNEhpWTFVVQ3YxUGQyNG9QRXJ3NVM3ekpXbHRuURoUQ0FGNkJsQlVPa05IVWNJR0FnZ0GaAhhVVUN2MVBkMjRvUEVydzVTN3pKV2x0blE=`
```json
{
    "80226972": {
        "2": "VLUUCv1Pd24oPErw5S7zJWltnQ",
        "3": "CAF6BlBUOkNHUcIGAggA",
        "35": "UUCv1Pd24oPErw5S7zJWltnQ"
    }
}
```

### Param Object
`CAF6BlBUOkNHUcIGAggA`
```json
{
    "1": 1,
    "15": "PT:CGQ",
    "104": {
        "1": 0
    }
}
```

### Page Object
`CGQ`
```json
{
    "1": 100
}
```
### Full Thing
!!This is not how it is encoded, it is just an idea of how data is formatted in the token!!

Also note: The page number in this is the *last* number of the video you will get in the playlist. If you set 100, you will get videos 1-100, not 100-200 like you would expect generally.

Assuming PageNumber is a multiple of 100, PageOffsetNumber is PageNumber % 100.

```json 
{
  "UnknownRandomNumber": {
    "browseId": "VLUUCv1Pd24oPErw5S7zJWltnQ",
    "3": {
      "PageOffsetNumber": 1,
      "PageConfig": {
        "PageNumber": 100
      },
      "UnknownSetting": {
        "1": 0
      }
    },
    "playlistId": "UUCv1Pd24oPErw5S7zJWltnQ"
  }
}

```
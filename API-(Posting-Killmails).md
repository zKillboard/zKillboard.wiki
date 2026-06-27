## Posting Killmails

### Methods
#### POST /post/
Send a POST request to `https://zkillboard.com/post/` with `killmailurl` being a valid ESI killmail

`https://esi.evetech.net/latest/killmails/ID/HASH/`

Parameters:

| Name | Required | Description |
| --- | --- | --- |
| `killmailurl` | Yes | Valid ESI killmail URL. |
| `delay` | No | Optional delay before the killmail is published. Valid values are `0` ASAP, `1` 1 hour, `2` 3 hours, `3` 8 hours, `4` 24 hours, and `5` 72 hours. Missing or invalid values default to `0`. |

```python
response = requests.post(
    https://zkillboard.com/post/,
    data={
        'killmailurl': f"https://esi.evetech.net/latest/killmails/{killmail_id}/{killmail_hash}/",
        'delay': 1,
    },
    headers={'User-Agent': https://example.com/ Maintainer: Bob <bob@example.com>, 'Content-Type': 'application/json', 'Accept-Encoding': 'gzip'}
)
```

See https://github.com/zKillboard/zKillboard/blob/master/view/postmail.php

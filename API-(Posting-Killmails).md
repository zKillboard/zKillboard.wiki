> [!IMPORTANT]
> This page is retained for historical reference. See the [current zKillboard API documentation](https://zkillboard.com/api/docs/).

## Posting Killmails

### Methods
#### POST /post/
Send a POST request to `https://zkillboard.com/post/`.

Parameters:

| Name | Required | Description |
| --- | --- | --- |
| `killmailurl` | Yes | Valid ESI killmail URL, such as `https://esi.evetech.net/killmails/{killID}/{hash}/`. |
| `delay` | No | Optional form field for delayed publishing. Valid values are `0` ASAP, `1` 1 hour, `2` 3 hours, `3` 8 hours, `4` 24 hours, and `5` 72 hours. Missing or invalid values default to `0`. |

```python
response = requests.post(
    "https://zkillboard.com/post/",
    data={
        'killmailurl': f"https://esi.evetech.net/killmails/{killmail_id}/{killmail_hash}/",
        'delay': 1,
    },
    headers={
        'User-Agent': 'https://example.com/ Maintainer: Bob <bob@example.com>',
        'Accept-Encoding': 'gzip',
    }
)
```

Responses:

| HTTP status | Description |
| --- | --- |
| `302` | The killmail is already available or was processed immediately. The `Location` header points to `/kill/{killID}/`. |
| `200` | The post page is rendered with a status message. Delayed submissions return a success message such as `Killmail accepted and queued with delay 1.` Validation or processing errors are shown on the page. |

See https://github.com/zKillboard/zKillboard/blob/master/view/postmail.php

#### POST /api/killmail/add/{killID}/{hash}/[{delay}/]
Send a POST request to `https://zkillboard.com/api/killmail/add/{killID}/{hash}/` or `https://zkillboard.com/api/killmail/add/{killID}/{hash}/{delay}/`.

Parameters:

| Name | Required | Description |
| --- | --- | --- |
| `killID` | Yes | Killmail ID from ESI. |
| `hash` | Yes | 40-character killmail hash from ESI. |
| `delay` | No | Optional URL segment for delayed publishing. Valid values are `0` ASAP, `1` 1 hour, `2` 3 hours, `3` 8 hours, `4` 24 hours, and `5` 72 hours. Missing or invalid values default to `0`. |

```python
response = requests.post(
    f"https://zkillboard.com/api/killmail/add/{killmail_id}/{killmail_hash}/1/",
    headers={
        'User-Agent': 'https://example.com/ Maintainer: Bob <bob@example.com>',
        'Accept-Encoding': 'gzip',
    }
)
```

Responses:

| HTTP status | Body | Description |
| --- | --- | --- |
| `200` | `{"status":"success","new":true\|false,"delayed":true\|false,"delay":0-5,"url":"https://zkillboard.com/kill/{killID}/"}` | The killmail was accepted, already existed, or was processed successfully. |
| `401` | `{"error":"you cannot be trusted"}` | The poster has exceeded the invalid post trust limit. |
| `408` | `{"error":"timeout"}` | zKillboard accepted the request but timed out waiting for immediate processing. |
| `422` | `{"status":"error","error":"..."}` | The request was malformed, the ID/hash was invalid, or ESI is unavailable. |

When `delay` is greater than `0`, the API returns immediately after queuing the killmail and sets `delayed` to `true`.

See https://github.com/zKillboard/zKillboard/blob/master/view/api/killmail-add.php

## Posting Killmails

### Methods
#### POST /post/
Send a POST request to `https://zkillboard.com/post/` with `killmailurl` being a valid ESI killmail

`https://esi.evetech.net/latest/killmails/ID/HASH/`

```python
response = requests.post(
    https://zkillboard.com/post/,
    data={'killmailurl': f"https://esi.evetech.net/latest/killmails/{killmail_id}/{killmail_hash}/"},
    headers={'User-Agent': https://example.com/ Maintainer: Bob <bob@example.com>, 'Content-Type': 'application/json', 'Accept-Encoding': 'gzip'}
)
```

See https://github.com/zKillboard/zKillboard/blob/master/view/postmail.php
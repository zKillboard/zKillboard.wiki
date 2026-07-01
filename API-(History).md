## Killmails/Hashes
An API endpoint is provided as a dump feature for providing access to the history of all killmails contained within zkillboard.  This only contains the killmail_id and hash.

    https://r2z2.zkillboard.com/history/20160816.json

format: https://r2z2.zkillboard.com/history/:date.json with :date in YYYYMMDD format

The endpoint will provide the killmail_id and hash for all killmails that zkillboard knows about on the provided date.

### 2019

I've created this endpoint to keep track of kills per day:

https://r2z2.zkillboard.com/history/totals.json

## Full Killmail

Similar to above, the full killmail raw dump for each day can be found at:

    https://r2z2.zkillboard.com/history/raw/20160816.json

---

> [!NOTE]
> In Jan, 2026 the location of the history dumps has been relocated to a Cloudflare R2.  The older endpoints (https://zkillboard.com/api/history/XXXXXX.json) will redirect to the new location.
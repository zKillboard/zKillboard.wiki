> [!IMPORTANT]
> This page is retained for historical reference. See the [current zKillboard API documentation](https://zkillboard.com/api/docs/).

## Killmails/Hashes

An API endpoint is provided as a dump feature for accessing the history of all killmails contained within zKillboard. This endpoint only includes the `killmail_id` and hash.

    https://r2z2.zkillboard.com/history/20160816.json

Format:

    https://r2z2.zkillboard.com/history/:date.json

The `:date` value must be in `YYYYMMDD` format.

The endpoint provides the `killmail_id` and hash for all killmails that zKillboard knows about for the provided date.

## Full Killmail

Similar to the above, the full raw killmail dump for each day can be found at:

    https://r2z2.zkillboard.com/history/raw/20160816.json

## Totals

To assist in downloading only what you need, when you need it, without having to check every file, a `totals.json` file is also provided. This file includes a count of killmails for each day.

    https://r2z2.zkillboard.com/history/totals.json

---

> [!NOTE]
> In January 2026, the location of the history dumps was relocated to Cloudflare R2. The older endpoints, such as `https://zkillboard.com/api/history/XXXXXX.json`, will redirect to the new location.

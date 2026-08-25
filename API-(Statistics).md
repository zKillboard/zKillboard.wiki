> [!IMPORTANT]
> This page is retained for historical reference. See the [current zKillboard API documentation](https://zkillboard.com/api/docs/).

zKillboard provides a statistics API that allows access to all the stats that zKillboard holds on entities. Including number of kills, ranks, ship classes, monthly counts, etc. If you can see it on zKillboard, you can see it with this API. 

[An API is also provided for fetching killmails.](https://github.com/zKillboard/zKillboard/wiki/API-(Killmails))

### Usage

Formatting for the API works like so:

https://zkillboard.com/api/stats/entityType/entityID/

This redirects to the default kills sorted endpoint:

https://zkillboard.com/api/stats/entityType/entityID/kills/

Top lists can also be sorted by ISK value:

https://zkillboard.com/api/stats/entityType/entityID/isk/

Example:

https://zkillboard.com/api/stats/corporationID/98330748/kills/

https://zkillboard.com/api/stats/corporationID/98330748/isk/

The sort option affects the topLists section only. Valid sort options are `kills` and `isk`; other values are invalid.

Valid entityID's are based on the ID's provided by CCP.

Valid entityTypes are:
* characterID
* corporationID
* allianceID
* factionID
* shipTypeID
* groupID
* solarSystemID
* regionID

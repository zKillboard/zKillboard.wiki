## ** ATTENTION **
Are you looking to get all the killmails as they happen? Check out Websocket or RedisQ.

If you're looking to fetch the entire killmail history in bulk, the zkillboard data is available at [EVE Ref Data](https://data.everef.net/killmails/).

# **NOTICE**

Because of rampant, extensive, and long term abuse, all filters have been disabled with the exception of the very base filter. I'm sorry for this, but the cat and mouse game must come to a stop. I am looking at alternatives, but for the time being, this will be the state of the API.

### Accepted examples

    https://zkillboard.com/api/characterID/1633218082/
    https://zkillboard.com/api/corporationID/98207592/
    https://zkillboard.com/api/allianceID/1354830081/

Entity type followed by ID will be accepted. See Fetch modifiers section for a full list.

### Not Accepted examples and will be redirected to the base filter.

    https://zkillboard.com/api/characterID/1633218082/kills/
    https://zkillboard.com/api/characterID/1633218082/solo/
    https://zkillboard.com/api/characterID/1633218082/year/2015/

# ALL FILTERS BELOW ARE DEPRECATED AS OF 2021-10-14

##

zKillboard provides an API that allows access to fetch all killmails held within the database using various filters.



[An API is also provided for fetching statistics.](https://github.com/zKillboard/zKillboard/wiki/API-(Statistics))

### Rules
* Do not hammer the server with API requests. Be polite.
* If you must do several requests in a row, please space them out as much as possible.
* Please send 'Accept-Encoding: gzip' as header, to help save bandwidth.
* Please send 'User-Agent: **\<something>**' as a header. Replace **\<something>** with your name, email, website etc. Example: User-Agent: https://example.com/ Maintainer: Bob <bob@example.com>

### Advice
* Be reasonable with your requests.  Most entities don't have new kills every single hour, keep this in mind while programming your utility.
* When developing a tool, try caching the requests locally.

### Extra Info (Read before you start fetching)
* All IDs used with the API are CCP IDs
* The API will deliver a maximum of 200 killmails per request.
* ~startTime and endTime is datetime timestamps, in the format 'YmdHi'.. Example '2012-11-25 19:00' is written as '201211251900'. These must end in 00.~ (deprecated due to abuse)
* ~If you use startTime the orderDirection will be ascending.~ (deprecated)
* '/w-space/' and '/solo/' can be combined with '/kills/' and '/losses/'
* To get combined '/kills/' and '/losses/', don't pass either '/kills/' or '/losses/'
* ~Up to 10 entity IDs (characters, alliances, etc. but not killmails) can be fetched at the same time, by separating them with a , (Comma) and they must be in sequential order~ (removed due to abuse)
* pastSeconds returns only kills that have happened in the past x seconds.
* pastSeconds can maximum go up to 7 days (604800 seconds)
* iskValue will returns killmails that have a value equal to or greater than the value passed
* Remember to finish with a / (Forward slash), requests without this will silently fail.
* All modifiers can be combined in any order
* If you do not pass /killID/ then you must pass at least two of the following modifiers. ''/w-space/'', '/solo/' or any of the '/xID/' ones. (characterID, allianceID, factionID etc.)
* JSONP is available
* The API has CORS set.
* The modifier zkbOnly returns a very limited amount of data, including the killID, hash, points, and value of the kill. Everything else can be fetched using the killID + hash in your code.

### Defaults
* Default sort is desc (latest to oldest). Ascending used to be allowed, but some folks abused this to get around the cache.
* Default page is 1
* Default format is JSON

### URL Info
* ''#'' is a number
* ''YmdHi'' is a timestamp in the following format: ''201201012300'' (2012-01-01 23:33)
* ''Y'' is a year in the following format: ''2012''
* ''m'' is a month in the following format: ''01''

### Page / Time / Limit modifiers
* ~~/limit/#/~~ *Now disallowed because of abuse*
* /page/#/
* ~/startTime/YmdHi/ (must end in 00)~ (deprecated due to abuse)
* ~/endTime/YmdHi/ (must end in 00)~ (deprecated due to abuse)
* /year/Y/ (requires month as well or will be ignored)
* /month/m/
* /pastSeconds/s/
* /killID/#/

### Fetch Type modifiers
* /kills/
* /losses/
* /w-space/
* /solo/
* /finalblow-only/
* /awox/ Boolean, pass 0 or 1
* /npc/ Boolean, pass 0 or 1

### Order modifiers
* ~~/orderDirection/asc/ (Oldest to latest)~~ (deprecated)
* ~~/orderDirection/desc/ (Latest to oldest)~~ (deprecated)

### Fetch modifiers
* /characterID/#/
* /corporationID/#/
* /allianceID/#/
* /factionID/#/
* /shipTypeID/#/
* /groupID/#/
* /solarSystemID/#/
* /regionID/#/
* /warID/#/
* /iskValue/#/

### Information modifiers
* /no-items/
* /no-attackers/
* /zkbOnly/ (This is now applied to all requests as for 2018-10-02)

### Examples
* https://zkillboard.com/api/kills/w-space/
* https://zkillboard.com/api/losses/solo/
* https://zkillboard.com/api/kills/characterID/268946627/
* https://zkillboard.com/api/kills/characterID/268946627,1633218082/
* https://zkillboard.com/api/solo/kills/characterID/268946627/
* https://zkillboard.com/api/w-space/corporationID/98076299/
* https://zkillboard.com/api/w-space/corporationID/98076299/page/2/
* https://zkillboard.com/api/kills/regionID/10000002/

### Deprecated

* /xml/ is no longer supported. All results are returned in json format
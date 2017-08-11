## ** ATTENTION **
Are you looking to get all the killmails as they happen? Check out [RedisQ](https://github.com/zKillboard/RedisQ) rather than relying on the API.

##

zKillboard provides an API that allows access to fetch all killmails held within the database using various filters.



[An API is also provided for fetching statistics.](https://github.com/zKillboard/zKillboard/wiki/API-(Statistics))

### Rules
* Do not hammer the server with API requests. Be polite.
* If you must do several requests in a row, place space them out as much as possible.
* Please send 'Accept-Encoding: gzip' as header, to help save bandwidth.
* Please send 'User-Agent: **\<something>**' as a header. Replace **\<something>** with your name, email, website etc. Example: User-Agent: https://zkillboard.com/ Maintainer: Bob <bob@example.com>

### Advice
* If you are hitting the API limit, perhaps you should condense your requests.  E.G., instead of requesting one character at a time, request multiple characters.
* Be reasonable with your requests.  Most entities don't have new kills every single hour, keep this in mind while programming your utility.
* When developing a tool, try caching the requests locally.

### Extra Info (Read before you start fetching)
* There are no rate limitations when accessing zkillboard's API, but do be polite.
* All IDs used with the API are CCP IDs
* The API will deliver a maximum of 200 killmails per request.
* If the '/limit/' modifier is used, then '/page/' is unavailable.
* startTime and endTime is datetime timestamps, in the format 'YmdHi'.. Example '2012-11-25 19:00' is written as '201211251900'. These must end in 00.
* If you use startTime the orderDirection will be ascending.
* '/w-space/' and '/solo/' can be combined with '/kills/' and '/losses/'
* To get combined '/kills/' and '/losses/', don't pass either '/kills/' or '/losses/'
* Up to 10 IDs can be fetched at the same time, by seperating them with a , (Comma)
* pastSeconds returns only kills that have happened in the past x seconds.
* pastSeconds can maximum go up to 7 days (604800 seconds)
* iskValue will returns killmails that have a value equal to or greater than the value passed
* Default return is JSON, XML is available with '/xml/' parameter.
* Remember to finish with a / (Forward slash)
* All modifiers can be combined in any order
* If you do not pass /killID/ then you must pass at least two of the following modifiers. ''/w-space/'', '/solo/' or any of the '/xID/' ones. (characterID, allianceID, factionID etc.)
* JSONP is available
* The API has CORS set.
* Page requests over 10 are only allowed for characterID, corporationID and allianceID
* The modifier zkbOnly returns a very limited amount of data, including the killID, hash, points, and value of the kill. Everything else can be fetched using the killID + hash in your code.

### Defaults
* Default sort is desc (latest to oldest)
* Default page is 1
* Default format is JSON

### URL Info
* ''#'' is a number
* ''YmdHi'' is a timestamp in the following format: ''201201012300'' (2012-01-01 23:33)
* ''Y'' is a year in the following format: ''2012''
* ''m'' is a month in the following format: ''01''

### Page / Time / Limit modifiers
* /limit/#/
* /page/#/
* /startTime/YmdHi/ (must end in 00)
* /endTime/YmdHi/ (must end in 00)
* /year/Y/
* /month/m/
* /beforeKillID/#/
* /afterKillID/#/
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
* /orderDirection/asc/ (Oldest to latest)
* /orderDirection/desc/ (Latest to oldest)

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
* /zkbOnly/

### Format modifiers
* /xml/

### Examples
* https://zkillboard.com/api/kills/w-space/
* https://zkillboard.com/api/kills/w-space/xml/
* https://zkillboard.com/api/losses/solo/
* https://zkillboard.com/api/losses/solo/xml/
* https://zkillboard.com/api/kills/characterID/268946627/
* https://zkillboard.com/api/kills/characterID/268946627,1633218082/
* https://zkillboard.com/api/kills/characterID/268946627/xml/
* https://zkillboard.com/api/solo/kills/characterID/268946627/
* https://zkillboard.com/api/w-space/corporationID/98076299/
* https://zkillboard.com/api/w-space/corporationID/98076299/page/2/
* https://zkillboard.com/api/kills/shipID/644,638/orderDirection/asc/
* https://zkillboard.com/api/kills/regionID/10000002/
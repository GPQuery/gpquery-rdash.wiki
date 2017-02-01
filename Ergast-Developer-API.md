> The [Ergast Developer API](http://ergast.com/mrd/) is an experimental web service which provides a historical record of motor racing data for non-commercial purposes. Please read the terms and conditions of use. The API provides data for the Formula One series, from the beginning of the world championships in 1950.

External Links:
 - [API Documentation](http://ergast.com/mrd/)
 - [Manual Query Form](http://ergast.com/mrd/query/)
 - [Terms & Conditions](http://ergast.com/mrd/terms/)
 - [FAQ](http://ergast.com/mrd/faq/)

## Queries

To query the API, send a `GET` request to a URL using the form:
```
http://ergast.com/api/:series/:season/:round/...
```
where:
 - `series` - `f1` (or `fe` for Formula E)
 - `season` - a 4-digit integer (or `current`)
 - `round` - a 1–2-digit integer (or `last` or `next`)

## Qualifiers

Additional parameters, or qualifiers, may be included in any order to further filter results; the last qualifier determines the result type.

Qualifiers are URI `key`: `value` pairs, and described in more detail below.

### General Qualifiers

Unless otherwise stated, queries can include any combination of the following qualifiers:
 - `/circuits/:circuitId` - a `circuitRef` string
 - `/constructors/:constructorId` - a `constructorRef` string
 - `/drivers/:driverId` - a `driverRef` string
 - `/grid/:position` - a 1–2-digit integer
 - `/results/:position` - a 1–2-digit integer
 - `/fastest/:rank` - a 1–2-digit integer
 - `/status/:statusId` - a 1–2-digit integer

For example, the following returns all race results for Alonso at Renault:
```
http://ergast.com/api/drivers/alonso/constructors/renault/results.json
```

### Standings Qualifiers

Season, Driver, Constructor, and Standings queries can additionally include the following qualifiers, with certain restrictions:
 - `/constructorStandings/:position` - a 1–2-digit integer
 - `/driverStandings/:position` - a 1–2-digit integer

For example, the following returns all drivers championship winners:
```
http://ergast.com/api/f1/driverStandings/1.json
```

## Response Paging
The following parameters are appended to the end of the URL.
 - `limit` - controls the number of results returned (default `30`, maximum `1000`)
 - `offset` - controls the offset into the result set (default `0`)

For example, the following returns a set of 10 drivers offset by 20:
```
http://ergast.com/api/f1/drivers.json?limit=10&offset=20
```

## Rate Limiting

Polling to the API must be limited as described below:
 - No more than __4__ times per __second__
 - No more than __200__ times per __hour__
   - About 3.3333 times per minute
   - About 0.0556 times per second
   - About 1 poll every 18 seconds

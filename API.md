# API documentation

This page lists all available API endpoints provided by ratp-api.
All API routes are only available with the method `GET`.

## `/api/lines`

Get a list of all lines recorded in the database.

#### Response
```
[
    {
        "code": "1", 
        "id": 1, 
        "name": "La Defense / Chateau de Vincennes"
    }, 
    {
        "code": "2", 
        "id": 7, 
        "name": "Porte Dauphine / Nation"
    },
    …
]
```

## `/api/lines/:line`

Get details for a line from Navitia.

#### Parameters
- `line` − a line code name (example: 14)

---

## `/api/directions/line-:line`

Get a list of directions on a given line.

#### Parameters
- `line` − a line code name (example: 14)

#### Response
```GET /api/directions/line-1```
```
[
    {
        "id": 1, 
        "name": "La Defense (Grande Arche)", 
        "normalisedName": "la_defense_grande_arche"
    }, 
    {
        "id": 2, 
        "name": "Chateau de Vincennes", 
        "normalisedName": "chateau_de_vincennes"
    }
]
```

## `/api/routes/line-:line`

Get a list of routes on a given line from Navitia.

#### Parameters
- `line` − a line code name (example: 14)

---

## `/api/stations`

Get a list of all stations recorded in the database.

#### Response
```
[
    {
        "id": 1, 
        "name": "Saint-Paul (Le Marais)", 
        "normalisedName": "saint_paul_le_marais"
    }, 
    …
]
```

## `/api/stations/line-:line`

Get a list of all stations on a line recorded in the database.

#### Parameters
- `line` − a line code name (example: 14)

#### Response
`GET /api/stations/line-1`
```
[
    {
        "id": 12, 
        "name": "La Defense (Grande Arche)", 
        "normalisedName": "la_defense_grande_arche"
    }, 
    {
        "id": 14, 
        "name": "Esplanade de la Defense", 
        "normalisedName": "esplanade_de_la_defense"
    }, 
    …
]
```

## `/api/stations/line-:line/:direction`

Get a list of all stations on a line from Navitia.

#### Parameters
- `line` − a line code name (example: 14)
- `direction` − a direction name

---

## `/api/issues`
## `/api/issues/all`

Get a list of all issues from the remote API. `/api/issues` is an alias for `/api/issues/all`.

#### Response
`GET /api/issues`
```
[
    {
        "description": "<value>", 
        "incidentId": 123, 
        "lines": [
            {
                "codeStif": null, 
                "consequence": null, 
                "groupOfLinesName": "Métro", 
                "id": 1, 
                "incidentSeverity": "medium", 
                "message": "xxx", 
                "name": "<value>", 
                "shortMessage": "<value>", 
                "stopPoints": [
                    123
                ], 
                "stopPointsName": [
                    "Station Name"
                ]
            }
        ]
    },
    …
]
```

## `/api/issues/metro`

Get a list of all issues concerning [Paris's metro network](https://fr.wikipedia.org/wiki/M%C3%A9tro_de_Paris).

#### Response
Same format as the `/api/issues` route.

## `/api/issues/line-:line`

Get a list of all issues concerning a given line.

#### Parameters
- `line` − a line code name (example: 14)

#### Response
`GET /api/issues/line-1`

Same format as the `/api/issues` route.

---

## `/api/next-stops/line-:line/:direction/:station`

Get a list of next stop times on a given line, on a given direction and at a given station.

The application will perform a sanity check on values returned by the remote API.
If there are any issues, the request will fail and a 500 error will be returned.

#### Parameters
- `line` − a line code name (example: 14)
- `direction` − a direction name, separated by hyphens or underscores (example: saint-lazare or saint_lazare)
- `station` − a station name, separated by hyphens or underscores (example: gare-d-austerlitz or gare_d_austerlitz)

#### Response
`GET /api/next-stops/line-14/saint-lazare/olympiades`

(to get next trains' stop times on line 14 at station _Olympiades_ towards station _Saint-Lazare_)

```
[
    {
        "destination": "Saint-Lazare", 
        "message": "2 mins", 
        "nextStopTime": "2015-09-23T20:20:00+02:00", 
        "rawMessage": "1 mn", 
        "waitingTime": 120
    }, 
    {
        "destination": "Saint-Lazare", 
        "message": "4 mins", 
        "nextStopTime": "2015-09-23T20:22:00+02:00", 
        "rawMessage": "4 mn", 
        "waitingTime": 240
    }, 
    {
        "destination": "Saint-Lazare", 
        "message": "7 mins", 
        "nextStopTime": "2015-09-23T20:25:00+02:00", 
        "rawMessage": "7 mn", 
        "waitingTime": 420
    }
]
```

## `/api/theoretical-next-stops/line-:line/:direction/:station`

Get a list of next *theoretical* stop times on a given line, on a given direction and at a given station from Navitia (which uses GTFS data from the RATP and/or STIF).

#### Parameters
- `line` − a line code name (example: 14)
- `direction` − a direction name, separated by hyphens or underscores (example: saint-lazare or saint_lazare)
- `station` − a station name, separated by hyphens or underscores (example: gare-d-austerlitz or gare_d_austerlitz)

#### Response
`GET /api/next-theoretical-stops/line-14/olympiades/olympiades`

(to get next trains' stop times on line 14 at station _Olympiades_ towards station _Olympiades_)

```
[
    {
        "destination": "Olympiades",
        "nextStopTime": "2015-11-30T18:06:00+01:00",
        "vehicleJourney": "vehicle_journey:OIF100110014:14:42363"
    },
    {
        "destination": "Olympiades",
        "nextStopTime": "2015-11-30T18:08:00+01:00",
        "vehicleJourney": "vehicle_journey:OIF100110014:14:42948"
    },
    …
]
```
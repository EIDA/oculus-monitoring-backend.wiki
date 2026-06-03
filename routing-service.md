# Scenario
## Routing central information
Node : `GEOFON`, `ODC`

Type:  `HTTP agent`

Key: `routing.central_station`

Type of information: `text`

URL: `https://www.orfeus-eu.org/eidaws/routing/1/query`

Query fields:
| name        | value
| ------------| ------------------
| service     | station
| network     | {$ONLINECHECK_NET}

Headers:
| name        | value
| ------------| ------------------
| Accept      | application/json
| Content-Type| application/json
| User-Agent  | oculus-monitor

Required status codes: `200`

Retrive mode: `body`

Update interval: `2h`

Timeout: `15s`

History: `31d`

Tags:
| name        | value
| ------------| --------
| format      | xml
| routing     | central


## Routing central global config
Node : `GEOFON`, `ODC`

Type: `HTTP agent`

Key: `routing.central`

Type of information: `text`

URL: `https://www.orfeus-eu.org/eidaws/routing/1/globalconfig`

Query fields:
| name        | value
| ------------| ------
| format      | fdsn

Headers:
| name        | value
| ------------| ------------------
| Accept      | application/json
| Content-Type| application/json
| User-Agent  | oculus-monitor

Required status codes: `200`

Retrive mode: `body`

Update interval: `1d`

Timeout: `30s`

History: `31d`

Preprocessing:
| name        | parameters
| ------------| ------------------
| JSONPath    | $.datacenters[?(@.name=='{$NODE}')].name
Custom on fail: `ERROR`
Type of information: `Text`

Tags:
| name        | value
| ------------| --------
| format      | json
| routing     | central


## Routing central count datasets
Node: `GEOFON`, `ODC`

Type: `HTTP agent`

Key: `routing.central_datasets`

Type of information: `text`

URL: `https://www.orfeus-eu.org/eidaws/routing/1/globalconfig`

Query fields:
| name        | value
| ------------| ------
| format      | fdsn

Headers:
| name        | value
| ------------| ------------------
| Accept      | application/json
| Content-Type| application/json
| User-Agent  | oculus-monitor

Required status codes: `200`

Retrive mode: `body`

Update interval: `1d`

timeout: `1m`

History: `31d`

Preprocessing:
| name        | parameters
| ------------| ------------------
| JSONPath    | $.datacenters[?(@.name == '{$NODE}')].repositories[?(@.name == 'archive')].datasets.first().length()
Custom on fail: `0`
Type of information: `Text`

Tags:
| name        | value
| ------------| --------
| format      | json
| routing     | central
| datasets    |

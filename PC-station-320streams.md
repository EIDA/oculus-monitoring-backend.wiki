# Scenario
External programe, deploy in kubernetes at EPOS-France datacenter, run every day at 3pm UTC+2.

URL: `https://{$ENDPOINT}/fdsnws/station/1/query`
Exemple: `https://https://seisdata.epos-france.fr/fdsnws/station/1/query`

Query fields:
| name        | value
| ------------| --------------------
| channel     | {$PERFCHECK_STATION_320STREAMS_CHA}
| station     | {$PERFCHECK_STATION_320STREAMS_STA}
| location    | {$PERFCHECK_STATION_320STREAMS_LOC}
| network     | {$PERFCHECK_STATION_320STREAMS_NET}
| starttime   | {$PERFCHECK_STATION_320STREAMS_START}
| endtime     | {$PERFCHECK_STATION_320STREAMS_END}


## Transfer Rate
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `station.320streams.transfer_rate`

Type of information: `Numeric (unsigned)`

Units: `bytes/s`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 320streams
| webservice  | station
| perfcheck


## Status Code
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `station.320streams.status_code`

Type of information: `Text`

History: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 320streams
| webservice  | station
| perfcheck


## Response Time Ms
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `station.320streams.response_time_ms`

Type of information: `Numeric (float)`

Units: `ms`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 320streams
| webservice  | station
| perfcheck


## Content Size Bytes
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `station.320streams.content_size_bytes`

Type of information: `Numeric (unsigned)`

Units: `B`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 320streams
| webservice  | station
| perfcheck
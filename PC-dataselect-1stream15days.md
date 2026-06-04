# Scenario
External programe, deploy in kubernetes at EPOS-France datacenter, run every day at 3pm UTC+2.

URL: `https://{$ENDPOINT}/fdsnws/dataselect/1/query`
Exemple: `https://https://seisdata.epos-france.fr/fdsnws/dataselect/1/query`

Query fields:
| name        | value
| ------------| --------------------
| channel     | {$PERFCHECK_DATASELECT_1STREAM15DAYS_CHA}
| station     | {$PERFCHECK_DATASELECT_1STREAM15DAYS_STA}
| location    | {$PERFCHECK_DATASELECT_1STREAM15DAYS_LOC}
| network     | {$PERFCHECK_DATASELECT_1STREAM15DAYS_NET}
| starttime   | {$PERFCHECK_DATASELECT_1STREAM15DAYS_START}
| endtime     | {$PERFCHECK_DATASELECT_1STREAM15DAYS_END}


## Transfer Rate
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `dataselect.1stream15days.transfer_rate`

Type of information: `Numeric (unsigned)`

Units: `bytes/s`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 1stream15days
| webservice  | dataselect
| perfcheck


## Status Code
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `dataselect.1stream15days.status_code`

Type of information: `Text`

History: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 1stream15days
| webservice  | dataselect
| perfcheck


## Response Time Ms
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `dataselect.1stream15days.response_time_ms`

Type of information: `Numeric (float)`

Units: `ms`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 1stream15days
| webservice  | dataselect
| perfcheck


## Content Size Bytes
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `dataselect.1stream15days.content_size_bytes`

Type of information: `Numeric (unsigned)`

Units: `B`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 1stream15days
| webservice  | dataselect
| perfcheck
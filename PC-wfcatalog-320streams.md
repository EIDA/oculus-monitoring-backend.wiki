# Scenario
External programe, deploy in kubernetes at EPOS-France datacenter, run every day at 3pm UTC+2.

URL: `https://{$ENDPOINT}/eidaws/wfcatalog/1/query`
Exemple: `https://https://seisdata.epos-france.fr/eidaws/wfcatalog/1/query`

Query fields:
| name        | value
| ------------| --------------------
| channel     | {$PERFCHECK_WFCATALOG_320STREAMS_CHA}
| wfcatalog   | {$PERFCHECK_WFCATALOG_320STREAMS_STA}
| location    | {$PERFCHECK_WFCATALOG_320STREAMS_LOC}
| network     | {$PERFCHECK_WFCATALOG_320STREAMS_NET}
| starttime   | {$PERFCHECK_WFCATALOG_320STREAMS_START}
| endtime     | {$PERFCHECK_WFCATALOG_320STREAMS_END}


## Transfer Rate
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `wfcatalog.320streams.transfer_rate`

Type of information: `Numeric (unsigned)`

Units: `bytes/s`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 320streams
| webservice  | wfcatalog
| perfcheck


## Status Code
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `wfcatalog.320streams.status_code`

Type of information: `Text`

History: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 320streams
| webservice  | wfcatalog
| perfcheck


## Response Time Ms
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `wfcatalog.320streams.response_time_ms`

Type of information: `Numeric (float)`

Units: `ms`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 320streams
| webservice  | wfcatalog
| perfcheck


## Content Size Bytes
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `wfcatalog.320streams.content_size_bytes`

Type of information: `Numeric (unsigned)`

Units: `B`

History: `365d`

Trends: `365d`

Tags:
| name        | value
| ------------| --------
| scenario    | 320streams
| webservice  | wfcatalog
| perfcheck
## Scenario
Update interval: 1m

## 9 streams (Step 1)
URL: ```https://{$ENDPOINT}/fdsnws/station/1/query``

Query fields:
| name        | value                     
| ------------| --------------------
| channel     | {$PERFCHECK_STATION_9STREAMS_CHA}
| station     | {$PERFCHECK_STATION_9STREAMS_STA}
| location    | {$PERFCHECK_STATION_9STREAMS_LOC}
| network     | {$PERFCHECK_STATION_9STREAMS_NET}
| starttime   | {$PERFCHECK_STATION_9STREAMS_START}
| endtime     | {$PERFCHECK_STATION_9STREAMS_END}

Retrieve mode: ```Body```

Timeout: ```15s```

Required status codes: ```200```

## 54 streams (Step 2)
URL: ```https://{$ENDPOINT}/fdsnws/station/1/query```

Query fields:
| name        | value                     
| ------------| --------------------
| channel     | {$PERFCHECK_STATION_54STREAMS_CHA}
| station     | {$PERFCHECK_STATION_54STREAMS_STA}
| location    | {$PERFCHECK_STATION_54STREAMS_LOC}
| network     | {$PERFCHECK_STATION_54STREAMS_NET}
| starttime   | {$PERFCHECK_STATION_54STREAMS_START}
| endtime     | {$PERFCHECK_STATION_54STREAMS_END}

Retrieve mode: ```Body```

Timeout: ```15s```

Required status codes: ```200```

## 320 streams (Step 3)
URL: ```https://{$ENDPOINT}/fdsnws/station/1/query```

Query fields:
| name        | value                     
| ------------| --------------------
| channel     | {$PERFCHECK_STATION_320STREAMS_CHA}
| station     | {$PERFCHECK_STATION_320STREAMS_STA}
| location    | {$PERFCHECK_STATION_320STREAMS_LOC}
| network     | {$PERFCHECK_STATION_320STREAMS_NET}
| starttime   | {$PERFCHECK_STATION_320STREAMS_START}
| endtime     | {$PERFCHECK_STATION_320STREAMS_END}

Retrieve mode: ```Body```

Timeout: ```15s```

Required status codes: ```200```

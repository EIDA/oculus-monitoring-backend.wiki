## Scenario
Update interval: 1m

## 9 streams (Step 1)
URL: ```https://{$ENDPOINT}/eidaws/wfcatalog/1/query```

Query fields:


Retrieve mode: ```Body```

Timeout: ```15s```

Required status codes: ```200```

## 54 streams (Step 2)
URL: ```https://{$ENDPOINT}/eidaws/wfcatalog/1/query```

Query fields:
| name        | value                     
| ------------| --------------------
| channel     | {$PERFCHECK_WFCATALOG_54STREAMS_CHA}
| station     | {$PERFCHECK_WFCATALOG_54STREAMS_STA}
| location    | {$PERFCHECK_WFCATALOG_54STREAMS_LOC}
| network     | {$PERFCHECK_WFCATALOG_54STREAMS_NET}
| starttime   | {$PERFCHECK_WFCATALOG_54STREAMS_START}
| endtime     | {$PERFCHECK_WFCATALOG_54STREAMS_END}

Retrieve mode: ```Body```

Timeout: ```15s```

Required status codes: ```200```

## 320 streams (Step 3)
URL: ```https://{$ENDPOINT}/eidaws/wfcatalog/1/query```

Query fields:
| name        | value                     
| ------------| --------------------
| channel     | {$PERFCHECK_WFCATALOG_320STREAMS_CHA}
| station     | {$PERFCHECK_WFCATALOG_320STREAMS_STA}
| location    | {$PERFCHECK_WFCATALOG_320STREAMS_LOC}
| network     | {$PERFCHECK_WFCATALOG_320STREAMS_NET}
| starttime   | {$PERFCHECK_WFCATALOG_320STREAMS_START}
| endtime     | {$PERFCHECK_WFCATALOG_320STREAMS_END}

Retrieve mode: ```Body```

Timeout: ```15s```

Required status codes: ```200```

## 1 stream 20 days (Step 4)
URL: ```https://{$ENDPOINT}/eidaws/wfcatalog/1/query``

Query fields:
| name        | value                     
| ------------| --------------------
| channel     | {$PERFCHECK_WFCATALOG_1STREAM20DAYS_CHA}
| station     | {$PERFCHECK_WFCATALOG_1STREAM20DAYS_STA}
| location    | {$PERFCHECK_WFCATALOG_1STREAM20DAYS_LOC}
| network     | {$PERFCHECK_WFCATALOG_1STREAM20DAYS_NET}
| starttime   | {$PERFCHECK_WFCATALOG_1STREAM20DAYS_START}
| endtime     | {$PERFCHECK_WFCATALOG_1STREAM20DAYS_END}

Retrieve mode: ```Body```

Timeout: ```15s```

Required status codes: ```200```
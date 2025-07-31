## Scenario
Update interval: 5m

## accessible (Step 1)
URL: ```https://{$ENDPOINT}/eidaws/seedpsd/1/```

Retrieve mode: ```Headers```

Timeout: ```15s```

Required status codes: ```200```

## short request (Step 2)
URL: ```https://{$ENDPOINT}/eidaws/seedpsd/1/```

Query fields:
| name    | value                     
| ------- | --------------------
| net     | {$ONLINECHECK_NET}
| sta     | {$ONLINECHECK_STA}
| loc     | {$ONLINECHECK_LOC}
| cha     | {$ONLINECHECK_CHA}
| start   | {$ONLINECHECK_START}
| end     | {$ONLINECHECK_END}

Retrieve mode: ```Headers```

Timeout: ```15s```

Required status codes: ```200```
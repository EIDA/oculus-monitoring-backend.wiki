## Scenario
## accessible (Step 1)

Update interval: 15m

URL: ```https://{$ENDPOINT}/fdsnws/availability/1/```

Retrieve mode: ```Headers```

Timeout: ```15s```

Required status codes: ```200```

## short request (Step 2)
URL: ```https://{$ENDPOINT}/fdsnws/availability/1/```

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

## application.wald (Step 3)
URL: ```https://{$ENDPOINT}/fdsnws/dataselect/1/application.wadl```

Retrieve mode: ```Body```

Timeout: ```15s```

Required string: ```<application```

Required status codes: ```200```
